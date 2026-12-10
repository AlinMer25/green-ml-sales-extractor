# 01 — Inventario de reglas

Fuente: la implementación original en producción (v1.10.1), escrita para una
planilla interna. Este documento lista cada regla de negocio que tiene, decide
en qué capa queda en la versión pública y por qué.

## Decisiones de base (F1)

| Decisión | Elegido | Por qué |
|---|---|---|
| Idioma del repo | Español | Coherente con el dominio (canal, equivalencias, conciliación) y con mi otro repo. |
| Destino por defecto | Excel local (`.xlsx`) | Cualquiera lo corre sin cuenta de Google. Sheets queda como destino opcional. |
| Qué escribe el motor | Datos crudos de ML + conciliación | Los márgenes, el IVA y los impuestos dependen de cada negocio: los calcula la planilla de cada usuario. |

## El problema central

Las publicaciones de Mercado Libre y el catálogo interno nombran lo mismo de
forma distinta: los títulos no coinciden con los nombres internos, que son los
que sirven para operar, y no todas las publicaciones tienen SKU (o lo tienen
mal cargado). Por eso no alcanza con un cruce directo. El motor resuelve esa
**conciliación de catálogo** y marca lo que no puede resolver solo.

## Capas

- **N — Núcleo**: lógica genérica, siempre activa, testeada sin internet.
- **O — Opcional**: se activa desde la configuración (sobre todo funciones del destino Sheets).
- **X — Fuera**: propio de la planilla original; no entra al repo público.

## Núcleo (N)

| # | Regla | Detalle |
|---|---|---|
| N1 | Ventana de fechas | Desde = la más reciente entre `fecha_inicio` y "hoy menos `dias_ventana`". Configurable. |
| N2 | Idempotencia | Cada fila se identifica por (número de venta, ID de publicación). Correr dos veces no duplica. |
| N3 | Número de venta | `pack_id` si la orden es parte de un carrito; si no, el ID de la orden. El ID interno se usa solo para consultar la API. |
| N4 | Normalización de SKU | Mayúsculas, sin espacios, sin ".0" final y, si es numérico, sin ceros a la izquierda. |
| N5 | Conciliación de producto | Orden: 1) tabla de equivalencias (lo cargado a mano manda siempre); 2) SKU de ML contra el catálogo; 3) si no se resuelve: "Revisar". |
| N6 | Control título contra SKU | Un SKU de ML se acepta solo si el título comparte al menos una palabra clave con el nombre del catálogo. Si no, alerta (caso real: una heladera con el SKU de una masilla). |
| N7 | SKU repetidos en el catálogo | Se elige el nombre que mejor coincide con el título. |
| N8 | Mantenimiento de equivalencias | Cada publicación nueva se agrega a la tabla; las de distintas cuentas del mismo producto comparten fila. |
| N9 | Método de envío | Por `logistic_type`: `self_service` = Flex, `fulfillment` = Full, resto = Mercado Envíos, sin envío = acordar con el comprador. |
| N10 | Montos de envío | Flex: bonificación de ML en "pago por envío" y costo real vacío (lo conoce solo el vendedor). Mercado Envíos y Full: cargo de ML en "costo de envío". |
| N11 | Reparto del envío en carritos | Un envío compartido se reparte entre sus filas; la suma da exacta. Modo configurable: `filas` (actual), `unidades` o `precio`. |
| N12 | Comisión | `sale_fee / unit_price × 100`, redondeada a 2 decimales. |
| N13 | Estado de la venta | Prioridad: cancelada → reclamo o devolución → subestado del envío → estado del envío → estado de la orden. |
| N14 | Número de cliente | Se busca en las notas de la venta con un patrón configurable (en el original, "FACTURADO <número>"). |
| N15 | Variación | Atributos de la variante vendida ("Color: Negro · Voltaje: 220V"). |
| N16 | Qué se actualiza en ventas ya cargadas | Estado, número de cliente (si estaba vacío) y producto (si cambió la equivalencia). Nada más: lo editado a mano se respeta. |
| N17 | Registro de ventas cargadas | Permite borrar filas del destino sin que vuelvan. Se poda solo (ventana + margen). Se escribe primero y se borra después lo que sobra (mejora sobre el original). |
| N18 | Rotación de llaves | ML invalida la llave anterior en cada uso: la nueva se guarda antes de hacer cualquier otra cosa. |
| N19 | Zona horaria | Las fechas de ML se convierten a la zona configurada (por defecto, Argentina). |
| N20 | Escritura segura | IDs de 16 dígitos como texto; textos que empiezan con `= + - @` se escapan. |
| N21 | Autodiagnóstico | Cada parte de la corrida termina en OK, aviso o falla, con la causa explicada. Si algo falla, código de salida 1. |
| N22 | Control final | Toda venta que devolvió ML está en el destino o en el registro. Ninguna perdida. |
| N23 | Modo de prueba | `--dry-run`: calcula todo y no escribe nada (mejora sobre el original). |

## Opcional (O)

| # | Regla | Cuándo tiene sentido |
|---|---|---|
| O1 | Clasificación por canal | Si el usuario tiene una tabla de canales (en el original: Canal Verde, Stock Verde, Modelo Stock). |
| O2 | Marcador de corte | Destinos que se editan a mano: borde en la última fila de cada corrida. |
| O3 | Cambios resaltados + tabla de observaciones | Destino Sheets: qué cambió entre corridas (por ejemplo, Pendiente → Cancelado). |
| O4 | Celda "Última corrida" | Destino Sheets: resultado del autodiagnóstico a la vista. |
| O5 | Relectura antes de escribir | Destinos que pueden editarse mientras corre el programa (Sheets). |
| O6 | Nombre del cliente | Apagado por defecto: es un dato personal. |
| O7 | Despliegue en Google Cloud | Cloud Run, Scheduler, Secret Manager y aviso por mail, en `deploy/`. |

## Fuera del repo (X)

| # | Regla | Por qué queda afuera |
|---|---|---|
| X1 | Fórmulas de la planilla original (IVA, IIBB, márgenes, 44 columnas) | Lógica fiscal de un negocio puntual; contradice "solo datos crudos". |
| X2 | Estado de pase contra la hoja anual | Depende de cómo un usuario pasa ventas a otra hoja. |
| X3 | Migraciones únicas y reparación de fórmulas | Correcciones de la historia de esa planilla, no del modelo. |
| X4 | Columnas del ERP y reglas fijas ("Sin financiación") | Datos internos de facturación. |

## Lecciones del original que se convierten en tests

Cada contratiempo resuelto en producción se vuelve un caso de prueba:

1. SKU mal cargado en ML (heladera con SKU de masilla) → queda en "Revisar" con alerta.
2. SKU con ceros adelante → se reconoce igual.
3. Nombres con espacios dobles → no rompen la conciliación.
4. ID de 16 dígitos → se conserva exacto.
5. Título que empieza con "=" → no se interpreta como fórmula.
6. Carrito con dos productos → el envío se reparte y la suma da exacta.
7. Venta borrada a mano → no vuelve a cargarse.
8. Llave revocada en una cuenta → la otra se procesa igual.
9. Fecha UTC de madrugada → cae en el día correcto de Argentina.