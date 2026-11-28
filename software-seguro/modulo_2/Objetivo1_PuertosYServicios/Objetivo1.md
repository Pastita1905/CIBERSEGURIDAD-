# Puertos fundamentales y sus servicios por defecto

| Puerto | Protocolo | Servicio | Descripción breve |
|---|---|---|---|
| **20** | TCP | **FTP (datos)** | Canal por donde viajan los archivos en una sesión FTP en modo activo. |
| **21** | TCP | **FTP (control)** | Canal de comandos de FTP: login, listar directorios, pedir archivos. Todo va **sin cifrar**, credenciales incluidas. |
| **22** | TCP | **SSH** | Acceso remoto cifrado a una terminal. También lo usan SFTP y SCP para transferir archivos de forma segura. |
| **23** | TCP | **Telnet** | Acceso remoto a una terminal, pero en **texto plano**. Está obsoleto porque cualquiera que capture el tráfico ve usuario y contraseña. |
| **25** | TCP | **SMTP** | Envío de correo electrónico entre servidores de correo. |
| **53** | UDP/TCP | **DNS** | Traduce nombres de dominio a direcciones IP. Las consultas normales van por UDP. TCP se usa para respuestas grandes y transferencias de zona. |
| **80** | TCP | **HTTP** | Tráfico web sin cifrar. |
| **110** | TCP | **POP3** | Descarga correo desde el servidor al cliente, que normalmente lo borra del servidor después. Sin cifrar por defecto; la versión segura es POP3S, en el puerto 995. |
| **443** | TCP | **HTTPS** | Tráfico web cifrado con TLS. Hoy es el estándar para cualquier sitio. |
| **3306** | TCP | **MySQL / MariaDB** | Conexiones al servidor de base de datos. No debería estar expuesto a Internet. |
