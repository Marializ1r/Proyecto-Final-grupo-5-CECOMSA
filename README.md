<div align="center">

# 🏢 Proyecto Final — CECOMSA
### Cinco sedes interconectadas · PNETLab

![Plataforma](https://img.shields.io/badge/Plataforma-PNETLab-1F3A5F?style=for-the-badge)
![Sedes](https://img.shields.io/badge/Sedes-5-2E75B6?style=for-the-badge)
![Red privada](https://img.shields.io/badge/Red%20privada-172.16.0.0%2F16-1F3A5F?style=for-the-badge)
![Red pública](https://img.shields.io/badge/Red%20p%C3%BAblica-134.0.0.0%2F27-2E75B6?style=for-the-badge)
![Enrutamiento](https://img.shields.io/badge/OSPF-Multi%C3%A1rea-1F3A5F?style=for-the-badge)
![VPN](https://img.shields.io/badge/GRE%2FIPsec-Activo-2E75B6?style=for-the-badge)

**Grupo MARTES-3-MARIALIZ**

[![Topología de red](imagenes/topologia-pnetlab.jpeg)](imagenes/topologia-pnetlab.jpeg)

</div>

---

## 📥 Descarga de la topología

> Aquí puedes descargar el archivo de la topología del proyecto para abrirlo directamente en tu servidor PNETLab.

**🔗 Enlace de descarga:**

```text
[Pega aquí el enlace de descarga de la topología]
```

[![Descargar topología](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20Descargar%20topolog%C3%ADa-ENLACE_AQU%C3%8D-2E75B6?style=for-the-badge)](PEGA_AQUI_EL_ENLACE)

Enlace visible: [https://PEGA-AQUI-EL-ENLACE](https://PEGA-AQUI-EL-ENLACE)

| Dato | Detalle |
| ---- | ------- |
| **Formato del archivo** | `.unl` (laboratorio de PNETLab: `Proyecto_Final__EMPRESA_3.unl`). Si se entrega comprimido, `.zip` |
| **Contenido** | 54 nodos · 6 routers · 22 switches · 7 servidores · 19 VPCS |
| **Plataforma** | PNETLab (servidor propio o en la nube) |
| **Imágenes de router** | IOL L3: `i86bi_linux-adventerprisek9…` |
| **Imágenes de switch** | IOL L2: `i86bi_linux_l2-adventerprisek9…` (usada también por los switches de distribución DSW) |
| **Servidores** | Docker: `kalinet/desktop` (6 servidores) y `kalinet/pc` (SERVER-NFS) |
| **VPCS** | Incluidos en PNETLab, sin imagen adicional |

> **⚠️ Requisitos para abrirlo:** importar el `.unl` en PNETLab (*Import → Labs*), tener instaladas las imágenes IOL y Docker indicadas, y contar con recursos suficientes para 54 nodos. Los nodos no traen configuración guardada: se aplican los scripts de la carpeta [`configuraciones/`](configuraciones/).

---

## 📑 Índice

1. [📖 Introducción](#-introducción)
2. [⚙️ Aspectos generales](#️-aspectos-generales)
3. [📍 Información específica de las sedes](#-información-específica-de-las-sedes)
   - [Sede Principal — Santo Domingo (HQ)](#sede-principal--santo-domingo-hq)
   - [Sede Santiago (STI)](#sede-santiago-sti)
   - [Sede La Romana (ROM)](#sede-la-romana-rom)
   - [Sede Puerto Plata (POP)](#sede-puerto-plata-pop)
   - [Sede Barahona (BAR)](#sede-barahona-bar)
4. [📊 Tablas de direccionamiento](#-tablas-de-direccionamiento)
   - [Direccionamiento público (WAN)](#direccionamiento-público-wan)
   - [Túneles GRE/IPsec](#túneles-greipsec)
   - [Enlaces internos HQ y Santiago](#enlaces-internos-hq-y-santiago)
   - [Direccionamiento privado por sede](#direccionamiento-privado-por-sede)
5. [🖥️ Servidores y servicios](#️-servidores-y-servicios)
6. [🔐 Seguridad](#-seguridad)
7. [🧪 Pruebas y evidencias](#-pruebas-y-evidencias)
8. [💰 Cotización](#-cotización)
9. [📂 Estructura del repositorio](#-estructura-del-repositorio)
10. [👥 Equipo y roles](#-equipo-y-roles)

---

## 📖 Introducción

**CECOMSA** es una organización con cinco sedes interconectadas: la sede principal en **Santo Domingo (HQ)** y las sucursales de **Santiago (STI)**, **La Romana (ROM)**, **Puerto Plata (POP)** y **Barahona (BAR)**.

El grupo diseñó e implementó la red en el emulador **PNETLab**: direccionamiento con VLSM considerando un crecimiento del 40 %, enrutamiento OSPF multiárea, túneles GRE/IPsec entre sedes, redundancia de capa 2 y capa 3, servicios de red en un centro de datos virtualizado y políticas de seguridad en todos los dispositivos.

> **Nota de comunicación entre sedes:** todo el tráfico entre sucursales pasa por HQ (Santiago → HQ → La Romana; Puerto Plata → HQ → Barahona).

---

## ⚙️ Aspectos generales

- **Direccionamiento privado:** `172.16.0.0/16`, con crecimiento previsto del **40 %**.
- **Direccionamiento público simulado:** `134.0.0.0/27`.
- **Enrutamiento OSPF multiárea:** HQ y túneles en el área 0; Santiago área 1; La Romana área 2; Puerto Plata área 3; Barahona área 4. No se ejecuta OSPF empresarial en el ISP.
- **Túneles GRE/IPsec** entre HQ y cada sucursal.
- **NAT estático** para el servidor web: `134.0.0.3` ↔ `172.16.25.12`.
- **Redundancia:** EtherChannel (LACP), Rapid PVST+ y HSRP en HQ y Santiago.
- **Seguridad:** SSHv2, AAA/RADIUS, ACL, Port Security, DHCP Snooping y DAI.
- **Servicios:** DHCP, DNS, web, correo, RADIUS, NFS, NTP, Syslog, SNMP y TFTP; QoS para la voz del call center.

**Equipamiento de la topología**

| Tipo | Cantidad | Nodos |
| ---- | :------: | ----- |
| Routers IOL (L3) | 6 | `R-ISP`, `R-HQ`, `R-STI`, `R-ROM`, `R-POP`, `R-BAR` |
| Switches de distribución L3 | 4 | `DSW1-HQ`, `DSW2-HQ`, `DSW1-STI`, `DSW2-STI` |
| Switches de acceso | 18 | HQ: SW1–SW8 · STI: ASW1–ASW4 · ROM, POP y BAR: SW1 y SW2 de cada una |
| Servidores (Docker) | 7 | DNS, DHCP, WEB, CORREO, RADIUS, NFS, OPERACIONES |
| PC virtuales (VPCS) | 19 | HQ 6 · STI 4 · ROM 3 · POP 3 · BAR 3 |

---

## 📍 Información específica de las sedes

### Sede Principal — Santo Domingo (HQ)

Concentra la mayor demanda corporativa, el centro de datos y la salida al ISP. Cuenta con **6 VLAN de usuarios**, VLAN de servidores y VLAN de gestión.

- **CALL CENTER** (VLAN 10) · **VOZ** (VLAN 15) · **VENTAS** (VLAN 20)
- **ADMINISTRACIÓN** (VLAN 30) · **GERENCIA / RR. HH.** (VLAN 40) · **TI** (VLAN 50)
- **SERVIDORES** (VLAN 60) · **GESTIÓN** (VLAN 99)

*Redundancia de capa 2 (EtherChannel y Rapid PVST+) y capa 3 (HSRP entre `DSW1-HQ` y `DSW2-HQ`). El gateway de cada VLAN es una IP virtual HSRP.*

### Sede Santiago (STI)

Segunda sede en tamaño; cuenta con call center, voz y ventas. VLAN 10, 15, 20, 30, 40 y 99, con HSRP entre `DSW1-STI` y `DSW2-STI`.

### Sede La Romana (ROM)

Sucursal con VLAN 10 (oficina general), 20 (ventas), 30 (TI) y 99 (gestión). El gateway está en el router `R-ROM`.

### Sede Puerto Plata (POP)

Sucursal con VLAN 10 (oficina general), 20 (ventas), 30 (TI) y 99 (gestión). El gateway está en el router `R-POP`.

### Sede Barahona (BAR)

Sucursal con VLAN 10 (oficina general), 20 (ventas), 30 (TI) y 99 (gestión). El gateway está en el router `R-BAR`.

---

## 📊 Tablas de direccionamiento

### Direccionamiento público (WAN)

| Descripción | Red | IP del ISP | IP del router |
| ----------- | --- | ---------- | ------------- |
| HQ ↔ ISP | `134.0.0.0/29` | `134.0.0.1` | `134.0.0.2` |
| Santiago ↔ ISP | `134.0.0.8/30` | `134.0.0.9` | `134.0.0.10` |
| La Romana ↔ ISP | `134.0.0.12/30` | `134.0.0.13` | `134.0.0.14` |
| Puerto Plata ↔ ISP | `134.0.0.16/30` | `134.0.0.17` | `134.0.0.18` |
| Barahona ↔ ISP | `134.0.0.20/30` | `134.0.0.21` | `134.0.0.22` |
| NAT estático — Web | `134.0.0.3` ↔ `172.16.25.12` | — | — |

- **Loopback del ISP:** `8.8.8.8`

### Túneles GRE/IPsec

| Túnel | Red |
| ----- | --- |
| HQ – Santiago | `172.16.255.0/30` |
| HQ – La Romana | `172.16.255.4/30` |
| HQ – Puerto Plata | `172.16.255.8/30` |
| HQ – Barahona | `172.16.255.12/30` |

### Enlaces internos HQ y Santiago

| Enlace | Red |
| ------ | --- |
| `R-HQ` – `DSW1-HQ` | `172.16.254.0/30` |
| `R-HQ` – `DSW2-HQ` | `172.16.254.4/30` |
| `R-STI` – `DSW1-STI` | `172.16.254.8/30` |
| `R-STI` – `DSW2-STI` | `172.16.254.12/30` |

### Direccionamiento privado por sede

**Santo Domingo (HQ)**

| VLAN | Uso | Hosts +40 % | Subred | Máscara | Gateway | Broadcast |
| :--: | --- | :---------: | ------ | ------- | ------- | --------- |
| 10 | Call center | 1260 | `172.16.0.0/21` | `255.255.248.0` | `172.16.0.1` | `172.16.7.255` |
| 15 | Voz | 1260 | `172.16.8.0/21` | `255.255.248.0` | `172.16.8.1` | `172.16.15.255` |
| 20 | Ventas | 700 | `172.16.16.0/22` | `255.255.252.0` | `172.16.16.1` | `172.16.19.255` |
| 30 | Administración | 420 | `172.16.20.0/23` | `255.255.254.0` | `172.16.20.1` | `172.16.21.255` |
| 40 | Gerencia / RR. HH. | 280 | `172.16.22.0/23` | `255.255.254.0` | `172.16.22.1` | `172.16.23.255` |
| 50 | TI | 140 | `172.16.24.0/24` | `255.255.255.0` | `172.16.24.1` | `172.16.24.255` |
| 60 | Servidores | 9 | `172.16.25.0/27` | `255.255.255.224` | `172.16.25.1` | `172.16.25.31` |
| 99 | Gestión | Reserva | `172.16.25.64/26` | `255.255.255.192` | `172.16.25.65` | `172.16.25.127` |

**Santiago (STI)**

| VLAN | Uso | Hosts +40 % | Subred | Máscara | Gateway | Broadcast |
| :--: | --- | :---------: | ------ | ------- | ------- | --------- |
| 10 | Call center | 700 | `172.16.32.0/22` | `255.255.252.0` | `172.16.32.1` | `172.16.35.255` |
| 15 | Voz | 700 | `172.16.36.0/22` | `255.255.252.0` | `172.16.36.1` | `172.16.39.255` |
| 20 | Ventas | 560 | `172.16.40.0/22` | `255.255.252.0` | `172.16.40.1` | `172.16.43.255` |
| 30 | Administración | 280 | `172.16.44.0/23` | `255.255.254.0` | `172.16.44.1` | `172.16.45.255` |
| 40 | TI | 140 | `172.16.46.0/24` | `255.255.255.0` | `172.16.46.1` | `172.16.46.255` |
| 99 | Gestión | Reserva | `172.16.47.0/27` | `255.255.255.224` | `172.16.47.1` | `172.16.47.31` |

**La Romana (ROM)**

| VLAN | Uso | Hosts +40 % | Subred | Máscara | Gateway | Broadcast |
| :--: | --- | :---------: | ------ | ------- | ------- | --------- |
| 10 | Oficina general | 168 | `172.16.48.0/24` | `255.255.255.0` | `172.16.48.1` | `172.16.48.255` |
| 20 | Ventas | 84 | `172.16.49.0/25` | `255.255.255.128` | `172.16.49.1` | `172.16.49.127` |
| 30 | TI | 28 | `172.16.49.128/27` | `255.255.255.224` | `172.16.49.129` | `172.16.49.159` |
| 99 | Gestión | Reserva | `172.16.49.160/28` | `255.255.255.240` | `172.16.49.161` | `172.16.49.175` |

**Puerto Plata (POP)**

| VLAN | Uso | Hosts +40 % | Subred | Máscara | Gateway | Broadcast |
| :--: | --- | :---------: | ------ | ------- | ------- | --------- |
| 10 | Oficina general | 168 | `172.16.50.0/24` | `255.255.255.0` | `172.16.50.1` | `172.16.50.255` |
| 20 | Ventas | 84 | `172.16.51.0/25` | `255.255.255.128` | `172.16.51.1` | `172.16.51.127` |
| 30 | TI | 28 | `172.16.51.128/27` | `255.255.255.224` | `172.16.51.129` | `172.16.51.159` |
| 99 | Gestión | Reserva | `172.16.51.160/28` | `255.255.255.240` | `172.16.51.161` | `172.16.51.175` |

**Barahona (BAR)**

| VLAN | Uso | Hosts +40 % | Subred | Máscara | Gateway | Broadcast |
| :--: | --- | :---------: | ------ | ------- | ------- | --------- |
| 10 | Oficina general | 168 | `172.16.52.0/24` | `255.255.255.0` | `172.16.52.1` | `172.16.52.255` |
| 20 | Ventas | 84 | `172.16.53.0/25` | `255.255.255.128` | `172.16.53.1` | `172.16.53.127` |
| 30 | TI | 28 | `172.16.53.128/27` | `255.255.255.224` | `172.16.53.129` | `172.16.53.159` |
| 99 | Gestión | Reserva | `172.16.53.160/28` | `255.255.255.240` | `172.16.53.161` | `172.16.53.175` |

---

## 🖥️ Servidores y servicios

Los servidores están en la **VLAN 60 de HQ** (`172.16.25.0/27`). Dominio: `pnetlab.local`. HSRP: VIP `.1`, `DSW1-HQ` `.2`, `DSW2-HQ` `.3`.

| Servidor | IP | Servicio |
| -------- | -- | -------- |
| SERVER-DHCP | `172.16.25.10` | DHCP |
| SERVER-DNS | `172.16.25.11` | DNS (bind9) |
| SERVER-WEB | `172.16.25.12` | Web (nginx) |
| SERVER-CORREO | `172.16.25.13` | Correo (postfix + dovecot) |
| SERVER-RADIUS | `172.16.25.14` | RADIUS (freeradius) |
| SERVER-OPERACIONES | `172.16.25.15` | NTP, Syslog, SNMP, TFTP |
| SERVER-NFS | `172.16.25.16` | NFS (nfs-kernel-server) |

> **Nota:** la lámina del VLSM original ubica DNS en `.10`, DHCP en `.11` y NFS/RADIUS juntos en `.14`. Esta tabla sigue el documento de servicios y el laboratorio (7 servidores).

Más detalle en [`docs/servicios-y-operaciones.pdf`](docs/servicios-y-operaciones.pdf).

---

## 🔐 Seguridad

- Matriz de 15 amenazas y políticas de cuentas, SSHv2, AAA/RADIUS, VLAN y capa 2.
- Control de acceso por ACL entre VLAN y hacia los servidores.
- Port Security, DHCP Snooping, Dynamic ARP Inspection, VLAN nativa dedicada (VLAN 99).
- 25 pruebas de acceso permitido y denegado.

Documento completo: [`docs/seguridad-red-pnetlab.pdf`](docs/seguridad-red-pnetlab.pdf).

---

## 🧪 Pruebas y evidencias

- Plan de pruebas de aceptación de 100 pruebas (75 generales y 25 de acceso permitido/denegado).
- Script de respaldo en Python (`backup_config.py`) y procedimiento de respaldo de configuraciones.
- Bitácora de incidentes y soluciones.
- Capturas organizadas en [`imagenes/`](imagenes/).

Documento completo: [`docs/documentacion-integrante6.pdf`](docs/documentacion-integrante6.pdf).

---

## 💰 Cotización

| Concepto | Monto (USD) |
| -------- | ----------: |
| Equipos y material | $119,219.29 |
| Servicios (cableado, soporte e instalación) | $19,671.54 |
| **Total sin impuestos** | **$138,890.83** |
| **Total con ITBIS 18 %** | **$163,891.18** |

> Precios de referencia consultados el 4 de diciembre de 2026 en CDW, SHI y Dell. No es una oferta formal: validar con un proveedor local.

Detalle: [`docs/cotizacion-presupuesto.pdf`](docs/cotizacion-presupuesto.pdf).

---

## 📂 Estructura del repositorio

```text
CECOMSA-Proyecto-Final/
├── README.md
├── HQ-Santo-Domingo.md
├── Santiago.md
├── La-Romana.md
├── Puerto-Plata.md
├── Barahona.md
├── ISP.md
├── configuraciones/
│   └── configuraciones-finales.pdf
├── docs/
│   ├── servicios-y-operaciones.pdf
│   ├── seguridad-red-pnetlab.pdf
│   ├── documentacion-integrante6.pdf
│   └── cotizacion-presupuesto.pdf
├── imagenes/
│   ├── topologia-pnetlab.jpeg
│   ├── topologia-logica.jpeg
│   ├── vlsm.jpeg
│   └── roles/
└── topologia/
    └── LEEME.md
```

---

## 👥 Equipo y roles

| Rol | Responsabilidades principales |
| --- | ----------------------------- |
| **Arquitecto de red y conmutación** | VLSM, VLAN, troncales 802.1Q, EtherChannel LACP, Rapid PVST+, HSRP |
| **Ingeniero de enrutamiento y WAN** | Interfaces WAN, router ISP, OSPF multiárea, NAT/PAT, túneles GRE/IPsec |
| **Ingeniero de seguridad** | Políticas, SSHv2, AAA/RADIUS, ACL, Port Security, DHCP Snooping, DAI |
| **Ingeniero de servicios y operaciones** | DHCP, DNS, web, correo, NFS, RADIUS, NTP, Syslog, SNMP, QoS |
| **Ingeniero de automatización, documentación y pruebas** | Script de respaldo, plan de pruebas, bitácora, evidencias y cotización |

<div align="center">

**Grupo MARTES-3-MARIALIZ** · CECOMSA · Diciembre 2026

</div>
