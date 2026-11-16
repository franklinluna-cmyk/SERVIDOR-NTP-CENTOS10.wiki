# Arquitectura, topología y matriz de servicios

## 1. Objetivo
Organizar la documentación operativa de las prácticas realizadas en CentOS Stream 10 para levantar y asegurar los servicios de red: SSH, NTP, FTP y HTTP.

## 2. Topología lógica

```mermaid
flowchart LR
    A[Windows<br>MobaXterm y navegador] --- B[VirtualBox<br>Máquina virtual]
    B --- C[CentOS Stream<br>10]
    C --> D[SSH<br>TCP 22]
    C --> E[Chrony / NTP<br>UDP 123]
    C --> F[VSFTPD<br>TCP 21]
    C --> G[Apache HTTPD<br>TCP 80]