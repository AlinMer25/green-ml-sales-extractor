# Política de datos

Este repositorio es público. Nunca se commitea:

- Credenciales: client secret, access/refresh tokens, claves de cuentas de servicio.
- Identificadores de entornos reales: ID de planillas, ID de proyectos de nube,
  cuentas de facturación, mails, user_id de cuentas de Mercado Libre.
- Datos de ventas reales: ID de órdenes y publicaciones, nombres o apodos
  de compradores, montos de operaciones reales.

Cómo se trabaja:

- La configuración real vive en `.env` / `config.local.yaml` (ignorados).
  El repo incluye solo plantillas `*.example`.
- Los fixtures de prueba son sintéticos.
- Antes de cada commit: `git status` y `git diff --staged` para revisar qué entra.