# 02. Arquitectura e Infraestructura Base

## 1. Plataforma de Virtualización
La infraestructura de **CiberNova Solutions** se aloja en el nodo **Proxmox VE `asixab04`**, configurado con arreglos **ZFS RAID 10** para proporcionar tolerancia a fallos de disco y alto rendimiento de lectura/escritura simultánea para controladores de dominio, servidores de archivos y motores de bases de datos.

## 2. Topología de Red y Direccionamiento IPv4
* **Bloque de red asignado:** `192.168.200.0/22` (máscara `255.255.252.0`, rango utilizable `192.168.200.1` – `192.168.203.254`).
* **Puerta de enlace predeterminada (Gateway):** `192.168.200.254`.
* **Servidores DNS internos:** `192.168.202.65` (`dc01`) y `192.168.202.66` (`dc02`).
* **Rango de distribución DHCP:** `192.168.202.72` – `192.168.202.78` (protegido mediante lista blanca de direcciones MAC).

## 3. Inventario Detallado de Máquinas Virtuales

| VM ID | Nombre | FQDN | IPv4 Estática | Gateway | DNS Primario / Secundario | Servicios Activos |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `100` | `dc01` | `dc01.cibernova.local` | `192.168.202.65/22` | `192.168.200.254` | `192.168.202.65`, `192.168.202.66` | AD DS (GC), DNS, DHCP |
| `102` | `dc02` | `dc02.cibernova.local` | `192.168.202.66/22` | `192.168.200.254` | `192.168.202.65`, `127.0.0.1` | AD DS (GC), DNS |
| `103` | `fs01` | `fs01.cibernova.local` | `192.168.202.67/22` | `192.168.200.254` | `192.168.202.65`, `192.168.202.66` | SMB, DFS-N, DFS-R, FSRM |
| `104` | `fs02` | `fs02.cibernova.local` | `192.168.202.68/22` | `192.168.200.254` | `192.168.202.65`, `192.168.202.66` | SMB, DFS-N, DFS-R, FSRM |
| `105` | `web-db01` | `web-db01.cibernova.local` | `192.168.202.71/22` | `192.168.200.254` | `192.168.202.65`, `192.168.202.66` | Nginx, MariaDB 10.11, SSH, UFW |
| `106` | `web-db02` | `web-db02.cibernova.local` | `192.168.202.72/22` | `192.168.200.254` | `192.168.202.65`, `192.168.202.66` | Nginx, MariaDB 10.11, SSH, UFW |

## 4. Diagrama Lógico de Infraestructura

```text
                       [ Gateway Corporativo: 192.168.200.254 ]
                                          |
                        Subred Corporativa 192.168.200.0/22
      +-------------------+---------------+---------------+-------------------+
      |                   |                               |                   |
+-----------+       +-----------+                   +-----------+       +-----------+
|   dc01    | <---> |   dc02    |                   |   fs01    | <---> |   fs02    |
| .202.65   | AD/DNS| .202.66   |                   | .202.67   | DFS-R | .202.68   |
| AD/DNS/DHCP       | AD/DNS    |                   | SMB/DFS-N |       | SMB/DFS-N |
+-----------+       +-----------+                   +-----------+       +-----------+
                                                          |
                                              \cibernova.local\empresa
      +-------------------+
      |                   |
+-----------+       +-----------+
| web-db01  |       | web-db02  |
| .202.71   |       | .202.72   |
|Nginx/Maria|       |Nginx/Maria|
+-----------+       +-----------+
```
