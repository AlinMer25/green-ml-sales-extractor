# 02 — Spec del modelo

Define qué hace el motor, cómo se configura, qué recibe y qué produce.
Las reglas de negocio están en [01-inventario-de-reglas.md](01-inventario-de-reglas.md);
acá se citan por su código (N1, O3, etc.).

## 1. Qué es

Un programa en Python que, en cada corrida:

1. lee las ventas de una o más cuentas de Mercado Libre (API oficial, OAuth 2.0 con PKCE);
2. concilia cada producto vendido con el catálogo interno del usuario (N5 a N8);
3. escribe una fila por producto vendido en un archivo de destino, sin duplicar (N2) y sin pisar lo que el usuario editó a mano (N16);
4. deja un diagnóstico de la corrida (N21, N22).

No calcula márgenes ni impuestos: entrega datos crudos y conciliados para que
cada negocio haga sus cálculos.

## 2. Arquitectura: motor + adaptadores

El motor no sabe de dónde vienen los datos ni adónde van. Cada pieza externa
es un **adaptador** intercambiable desde la configuración:

| Pieza | Por defecto | Alternativas |
|---|---|---|
| Origen de las ventas | API de Mercado Libre | Fixtures JSON (tests y demo, sin internet) |
| Credenciales | `.env` + `secrets/llaves.json` (local) | Secret Manager (en `deploy/`) |
| Destino | Excel local (`.xlsx`) | Google Sheets |
| Catálogo interno | Excel o CSV del usuario | Una hoja de Google Sheets |

Flujo de una corrida:

```
config.yaml ──► Diagnóstico ─────────────────────────────────────────────┐
                    │                                                    │
   catálogo ──► Conciliación ◄── Origen (API ML / fixtures) ◄── Llaves  │
                    │                                                    │
                    ▼                                                    ▼
             Destino (Excel / Sheets): Ventas · Equivalencias · Registro · Diagnóstico
```

## 3. Estructura del repositorio

```
green-ml-sales-extractor/
├── config.example.yaml        # plantilla de configuración (la real va en config.yaml, ignorado)
├── .env.example               # plantilla de credenciales (la real va en .env, ignorado)
├── src/extractor/
│   ├── config.py              # lee y valida config.yaml
│   ├── autorizar.py           # OAuth con PKCE: obtiene la primera llave de cada cuenta
│   ├── ml.py                  # cliente de la API de ML (renovación de llave, órdenes, envíos…)
│   ├── conciliacion.py        # N4 a N8: SKU, equivalencias, control título contra SKU
│   ├── envios.py              # N9 a N11
│   ├── ventas.py              # N3, N12 a N15: arma cada fila
│   ├── registro.py            # N17
│   ├── diagnostico.py         # N21, N22
│   ├── destinos/
│   │   ├── excel.py
│   │   └── sheets.py
│   ├── origenes/
│   │   ├── api.py
│   │   └── fixtures.py
│   └── __main__.py            # línea de comandos (sección 7)
├── tests/
│   ├── fixtures/              # respuestas de ML sintéticas (JSON)
│   └── test_*.py
├── deploy/                    # O7: Google Cloud (Dockerfile, deploy.sh, programar.sh, alertas.sh)
├── data/private/              # salidas y catálogo reales (ignorado)
└── docs/
```

## 4. Configuración (`config.example.yaml`)

```yaml
zona_horaria: America/Argentina/Buenos_Aires   # N19
fecha_inicio: 2026-11-01                       # N1: nunca trae ventas anteriores
dias_ventana: 31                               # N1: cuántos días hacia atrás revisa cada corrida

cuentas:                                       # una entrada por cuenta de ML
  - alias: Cuenta A                            # el nombre que aparece en la columna "cuenta"
    llave: cuenta_a                            # clave dentro de secrets/llaves.json

origen:
  tipo: api                                    # api | fixtures
  carpeta_fixtures: tests/fixtures             # solo si tipo = fixtures

catalogo:
  ruta: data/private/catalogo.xlsx
  hoja: Costos
  columna_sku: SKU
  columna_nombre: Articulo
  columna_canal: Canal                         # opcional (O1); vacío = sin clasificación

destino:
  tipo: excel                                  # excel | sheets
  ruta: data/private/ventas_ml.xlsx            # si tipo = excel
  id_planilla: ""                              # si tipo = sheets (nunca commitear el real)

reglas:
  reparto_envio: filas                         # N11: filas | unidades | precio
  patron_nro_cliente: "FACTURADO\\D{0,5}(\\d+)" # N14: expresión regular sobre las notas
  palabras_vacias_extra: []                    # N6: palabras que no cuentan al comparar títulos

opciones:
  nombre_cliente: false                        # O6: dato personal, apagado por defecto
  clasificar_canal: true                       # O1
  marcador_corte: false                        # O2
  observaciones: false                         # O3
```

Credenciales (`.env.example`):

```
ML_CLIENT_ID=
ML_CLIENT_SECRET=
ML_REDIRECT_URI=https://github.com/tu-usuario
```

## 5. Entradas del usuario

| Entrada | Obligatoria | Columnas mínimas |
|---|---|---|
| Catálogo interno | Sí | SKU, nombre interno; canal opcional |
| Equivalencias | No (la crea el motor) | Ver sección 6.2 |

## 6. Salida (destino)

### 6.1 Hoja "Ventas" — una fila por producto vendido

| Columna | Tipo | Origen | Regla |
|---|---|---|---|
| fecha | fecha | ML (`date_created`, en zona local) | N19 |
| cuenta | texto | config (`alias`) | |
| nro_venta | texto | `pack_id` o ID de la orden | N3 |
| id_orden | texto | ML | N3 |
| id_publicacion | texto | ML | N2 |
| titulo_ml | texto | ML | |
| sku_ml | texto | ML (`seller_sku` o `seller_custom_field`) | |
| variacion | texto | ML | N15 |
| cantidad | número | ML | |
| precio_unitario | número | ML | |
| comision_pct | número | `sale_fee / unit_price × 100` | N12 |
| metodo_envio | texto | ML (`logistic_type`) | N9 |
| pago_envio | número | ML (bonificación) | N10, N11 |
| costo_envio | número | ML (cargo al vendedor) | N10, N11 |
| estado | texto | ML (orden, envío, reclamos) | N13 |
| nro_cliente | texto | notas de la venta | N14 |
| cliente | texto | ML (solo si `opciones.nombre_cliente`) | O6 |
| producto | texto | conciliación: nombre interno o, si no se resolvió, título de ML | N5 |
| sku_interno | texto | conciliación | N5 |
| conciliacion | texto | `Verificado` o `Revisar` | N5, N6 |
| canal | texto | catálogo o tabla de canales (si `clasificar_canal`) | O1 |
| notas | texto | **manual**: el motor nunca la escribe | N16 |

Clave de cada fila: (`nro_venta`, `id_publicacion`).
Se actualizan solo `estado`, `nro_cliente` (si estaba vacío), `producto`,
`sku_interno` y `conciliacion` (N16).

### 6.2 Hoja "Equivalencias" — el diccionario publicación → producto interno

| Columna | Quién la completa |
|---|---|
| id_publicacion | motor |
| cuenta | motor |
| titulo_ml | motor (sin espacios de más) |
| producto | motor si el SKU se verifica; si no, el usuario a mano |
| sku_interno | motor si el SKU se verifica; si no, el usuario a mano |
| alerta | motor: SKU sospechoso (N6); se borra sola al resolverse |

Diferencia con el original: una fila por publicación (y no una fila por
producto con una columna por cuenta). Así sirve igual para 1 cuenta o para 10.

### 6.3 Hoja "Registro" (oculta) — N17

`nro_venta`, `id_publicacion`, `fecha`, `ultimo_estado`.

### 6.4 Hoja "Diagnóstico" — N21

Una fila por parte de la corrida: fecha y hora, parte, resultado (OK / aviso / falla), detalle.

## 7. Línea de comandos

```bash
python -m extractor autorizar --cuenta cuenta_a   # una vez por cuenta: OAuth con PKCE
python -m extractor correr                        # corrida normal
python -m extractor correr --dry-run              # N23: calcula todo, no escribe
python -m extractor correr --origen fixtures      # demo sin internet ni cuentas
```

## 8. Criterios de aceptación de la versión 1

1. `python -m extractor correr --origen fixtures` funciona en una PC limpia, sin credenciales.
2. Correr dos veces seguidas no cambia el Excel (idempotencia).
3. Los 9 casos de "Lecciones del original" (inventario) pasan como tests de pytest.
4. Ningún archivo del repo contiene datos reales (política de datos).
5. Con credenciales reales, una cuenta autorizada trae sus ventas al Excel.

## 9. Fuera de la versión 1

O2 a O5 (funciones de la planilla en vivo) y O7 (Google Cloud) quedan para
después de la versión 1: el núcleo primero.