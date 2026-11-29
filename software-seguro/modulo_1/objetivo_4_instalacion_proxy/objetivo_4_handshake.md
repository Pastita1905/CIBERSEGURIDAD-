# Proxy vs VPN
<img width="924" height="300" alt="imagen" src="https://github.com/user-attachments/assets/96d6d4f9-1bd3-4d5a-830a-73de41fc99e2" />


## ¿Qué es un proxy?

Un proxy es un intermediario que se pone entre mi navegador y el servidor al que quiero llegar. En vez de que el navegador hable directo con el sitio, le manda la petición al proxy, y el proxy es el que la reenvía al servidor. Después la respuesta vuelve por el mismo camino.

En el caso de Burp Suite, el proxy corre en mi propia máquina (127.0.0.1:8080) y lo que me permite es frenar cada petición HTTP en el medio, verla completa (cabeceras, cookies, parámetros, body) y modificarla antes de dejarla pasar. Para el que hace pentesting es la herramienta base, porque todo lo que la interfaz web "no me deja hacer" lo puedo hacer tocando la petición directamente.

Hay que aclarar que un proxy trabaja a nivel de aplicación: solo maneja el tráfico de los programas que configuro para que lo usen (en este caso el navegador) y normalmente solo un protocolo, HTTP/HTTPS. Para poder ver el tráfico HTTPS en claro tuve que instalar el certificado CA de Burp en el navegador, porque Burp termina la conexión TLS él mismo y abre otra nueva hacia el servidor.

## ¿Y una VPN?

Una VPN (Red Privada Virtual) arma un túnel cifrado entre mi dispositivo y un servidor VPN, y por ese túnel pasa **todo** el tráfico del sistema, no solo el del navegador. Funciona más abajo, a nivel de red (capa 3), así que cualquier aplicación (navegador, juegos, cliente de correo, lo que sea) termina saliendo por ahí.

## Diferencias principales

| | Proxy (ej. Burp) | VPN |
|---|---|---|
| Nivel en el que trabaja | Aplicación (HTTP/HTTPS) | Red, todo el tráfico del equipo |
| Qué abarca | Solo las apps configuradas | Todo el sistema |
| Cifrado | No necesariamente cifra nada | El túnel siempre va cifrado |
| Para qué se usa | Inspeccionar y modificar peticiones, cachear, filtrar | Privacidad, acceso a redes internas, ocultar la IP |

La idea que me quedó es que los dos "se meten en el medio", pero con objetivos distintos. La VPN busca **proteger y esconder** el tráfico mientras viaja. Un proxy de intercepción como Burp busca justamente lo contrario: **dejarme ver y manipular** ese tráfico. Por eso para los laboratorios uso un proxy y no una VPN, ya que con una VPN el tráfico sigue siendo una caja negra para mí.
