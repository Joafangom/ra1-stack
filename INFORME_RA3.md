# INFORME_RA3  Administración del gestor de contenidos (Práctica 5)

## 1. Entorno y arquitectura
- **Stack:** Docker Compose con servicios de WordPress, Nginx, base de datos y WP-CLI.
- **Estado del entorno:** WordPress verificado en la versión **7.1.5** y entorno ejecutándose con **PHP 8.4**.
- **Auditoría y análisis:** **WP-CLI** para administración y comprobaciones, **Simple History** para registro de eventos de WordPress, y **`scripts/informe-accesos.sh`** + **GoAccess** para el análisis de `logs/access.log`.

## 2. Mantenimiento, actualizaciones y verificación
- Se realizaron copias de seguridad y actualización de plugins mediante WP-CLI.
- Se verificó la integridad del núcleo de WordPress (7.1.5) y el funcionamiento de los formularios y registros (Contact Form 7 / Flamingo).
- Se corrigieron finales de línea (`CRLF` a `LF`) y rutas de montaje de volúmenes en Windows/PowerShell para ejecutar el script de informes y GoAccess sin errores.

## 3. Análisis de tráfico web (`logs/access.log` y GoAccess)
- **Resumen del script (`scripts/informe-accesos.sh`):**
  - **Peticiones totales:** 1653
  - **Direcciones IP distintas:** 1
  - **Códigos de respuesta principales:** `200` (1466), `304` (115), `302` (23), `404` (18), `301` (14), `499` (8), `400` (5), `403` (1), `201` (1), `150` (1) y `"-"` (1).
  - **URL más solicitadas:** `/wp-admin/admin-ajax.php` (366), consultas a `/wp-json/wp/v2/...` (autosaves, comentarios, páginas, ajustes, etc.) y `/` (18).
  - **Intentos de acceso (`POST /wp-login.php`):** 6 peticiones desde `172.18.0.1`.
- **Informe HTML con GoAccess:** generado en `informes/accesos_20261202-1838.html` (489.1 KiB de log, 77.19 MiB transferidos, 483 URLs solicitadas y 0 peticiones fallidas).

## 4. Contraste entre Simple History y el log de Nginx
- **Log de Nginx (`access.log`):** registra a nivel de servidor web cada petición HTTP (IP origen, método, ruta, código de estado, bytes y user-agent), lo que permite detectar picos de tráfico, rutas inexistentes (`404`) o peticiones repetidas a `/wp-login.php`, pero no identifica por sí solo la cuenta de usuario de WordPress ni el detalle interno de la acción.
- **Simple History:** aporta contexto de aplicación dentro de WordPress (**Escritorio  Historial**), mostrando eventos de **Inicios de sesión** y **Plugins** (activaciones, actualizaciones o cambios realizados en el gestor de contenidos), complementando la trazabilidad técnica del servidor.

## 5. Conclusiones
El mantenimiento y la monitorización combinada (logs de Nginx + GoAccess + Simple History + WP-CLI) permiten verificar el estado del CMS tras actualizar, detectar anomalías o intentos de acceso al panel y documentar los cambios con trazabilidad en Git.
