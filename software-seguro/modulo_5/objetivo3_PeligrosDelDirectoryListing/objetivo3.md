# Directory Listing

## Qué pasa cuando está activo

Cuando el navegador pide una ruta que es un directorio (por ejemplo `https://sitio.com/uploads/`), el servidor web busca primero un archivo de índice dentro de esa carpeta: `index.html`, `index.php`, o lo que esté configurado en `DirectoryIndex` (Apache) o `index` (Nginx). Si lo encuentra, devuelve ese archivo y listo.

El problema aparece cuando **no hay archivo de índice** y además el listado de directorios está habilitado (`Options +Indexes` en Apache o `autoindex on;` en Nginx). En ese caso, en lugar de devolver un 403 o un 404, el servidor genera solo una página HTML con todos los archivos y subcarpetas que hay ahí, con su nombre, tamaño y fecha de modificación, y cada uno con un link para descargarlo. Es la típica página que dice **"Index of /uploads"**.

O sea, el atacante no tiene que adivinar nombres de archivo: el propio servidor le muestra el contenido de la carpeta. Y si hay subcarpetas, puede ir navegando por toda la estructura.

## Qué archivos sensibles podrían quedar expuestos

- **Backups:** `backup.zip`, `db_2024.sql`, `sitio.tar.gz`, `index.php.bak`, `config.php.old`. Los `.bak` son peligrosos porque el servidor no los interpreta como PHP y los devuelve como texto, con el código fuente completo.
- **Archivos de configuración:** `.env`, `config.php`, `wp-config.php`, `settings.py`, con credenciales de base de datos, API keys o secretos de JWT.
- **Dumps de bases de datos** (`.sql`) con datos de usuarios.
- **Logs** (`error.log`, `access.log`) con rutas internas, IPs, a veces tokens o datos de sesión.
- **Archivos subidos por usuarios** en `/uploads/`: documentos, facturas, DNIs escaneados.
- **Carpetas de control de versiones** como `.git/`, que permiten reconstruir todo el repositorio, incluyendo el historial.
- Scripts de prueba o de administración olvidados (`test.php`, `phpinfo.php`, `admin_old/`).

Aunque no haya nada crítico, el listado igual le da al atacante un mapa de la aplicación y de las tecnologías que usa, cosa que facilita el resto del ataque.

## Cómo se mitiga

1. **Deshabilitar el listado a nivel de servidor:**
   - Apache: `Options -Indexes` en la configuración del VirtualHost o en el `.htaccess`.
   - Nginx: `autoindex off;` (que igual es el valor por defecto, el tema es no activarlo).
   - IIS: desactivar "Directory Browsing".
2. **Poner un `index.html` vacío** en las carpetas como medida extra, aunque no reemplaza lo anterior.
3. **No dejar archivos sensibles dentro del document root:** backups, `.env`, dumps y logs tienen que estar fuera de la carpeta pública.
4. **Bloquear el acceso a archivos ocultos y extensiones peligrosas** (`.git`, `.env`, `.bak`, `.sql`) con reglas en el servidor.
5. Revisar periódicamente con un escaneo (por ejemplo con `ffuf` o `gobuster`) que no haya rutas expuestas.
