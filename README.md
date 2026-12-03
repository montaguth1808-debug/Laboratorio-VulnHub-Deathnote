# Laboratorio VulnHub - Deathnote: 1

## Objetivo

Configurar un laboratorio de ciberseguridad utilizando VirtualBox, Kali Linux y una máquina vulnerable de VulnHub, trabajando en una red aislada.

## 1. VirtualBox

Se utilizó Oracle VirtualBox para administrar las máquinas virtuales del laboratorio.

## 2. Kali Linux

Se configuró Kali Linux 2026.3 como máquina de trabajo para realizar las pruebas de conectividad.

## 3. Máquina objetivo

Se descargó e importó Deathnote: 1 desde la plataforma VulnHub.

Enlace: https://www.vulnhub.com/entry/deathnote-1,739/

## 4. Red aislada

Se configuraron ambas máquinas utilizando el adaptador Host-Only de VirtualBox.

Direcciones IP identificadas durante la prueba:

- Kali Linux: 192.168.56.105
- Deathnote: 192.168.56.104

Se utilizó el comando `arp-scan` para comprobar la presencia de ambas máquinas en la red.

## 5. Instantáneas

Se crearon las siguientes instantáneas:

- Deathnote - Estado inicial
- Kali - Estado inicial

Estas permiten recuperar el estado guardado de las máquinas si ocurre algún problema durante el laboratorio.

## Evidencias

Las capturas de instalación, configuración de red, conectividad e instantáneas están disponibles en la carpeta [evidencias](evidencias/).

video: https://youtu.be/HeU8lZM2aq8
## Conclusión

Se completó la configuración del laboratorio con Kali Linux y Deathnote en una red aislada. Se verificó la conectividad y se crearon instantáneas de las máquinas virtuales.
