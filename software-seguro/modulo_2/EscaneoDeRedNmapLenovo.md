# Objetivo 2: Escaneo de Red con Nmap

## 1. Objetivo autorizado

| Campo | Valor |
|---|---|
| Plataforma | Bugcrowd |
| Programa | Lenovo Responsible Disclosure |
| URL del programa | https://bugcrowd.com/engagements/lenovoresponsibledisclosure |
| Scope del programa | `*.lenovo.com` |
| Activo escaneado | `www.lenovo.com` (incluido en `*.lenovo.com`) |
| Fecha del escaneo | 2026-11-29 |

### Reglas respetadas

Las reglas del programa permiten explícitamente el uso de herramientas automatizadas, siempre que no superen un límite de velocidad:

> Cap all automated tools, scanners, and custom scripts to 5 requests per second.

Para cumplirlo se tomaron estas medidas:

- Se escaneó `www.lenovo.com`, que está dentro del scope `*.lenovo.com`.
- Se limitó el envío a **5 paquetes por segundo** (`--max-rate 5`), que es el máximo que permite el programa

## 2. Comando ejecutado

```bash
nmap -Pn -sV -T3 --top-ports 100 --max-rate 5 -oN resultado_nmap.txt www.lenovo.com
```

| Opción | Qué hace |
|---|---|
| `-Pn` | No hace ping previo y trata el host como activo, porque muchos sitios bloquean ICMP |
| `-sV` | Detecta el servicio y la versión en cada puerto abierto |
| `-T3` | Velocidad normal, no agresiva |
| `--top-ports 100` | Escanea los 100 puertos TCP más comunes |
| `--max-rate 5` | Envía como máximo 5 paquetes por segundo, según las reglas del programa |
| `-oN` | Guarda la salida en un archivo de texto |

## 3. Captura de pantalla

Resutlado de nmap captura

![Escaneo Nmap sobre www.lenovo.com](resultado_nmap_screen.png)

## 4. Resultados obtenidos

```
Nmap scan report for www.lenovo.com (2.18.57.23)
Host is up (0.013s latency).
rDNS record for 2.18.57.23: a2-18-57-23.deploy.static.akamaitechnologies.com
Not shown: 98 filtered tcp ports (no-response)
PORT    STATE SERVICE  VERSION
80/tcp  open  http     AkamaiGHost (Akamai's HTTP Acceleration/Mirror service)
443/tcp open  ssl/http AkamaiGHost (Akamai's HTTP Acceleration/Mirror service)

Nmap done: 1 IP address (1 host up) scanned in 56.08 seconds
```

| Puerto | Estado | Servicio | Versión |
|---|---|---|---|
| 80/tcp | open | http | AkamaiGHost (Akamai's HTTP Acceleration/Mirror service) |
| 443/tcp | open | ssl/http (HTTPS) | AkamaiGHost (Akamai's HTTP Acceleration/Mirror service) |
| Otros 98 | filtered | — | Sin respuesta |

