# CiberNova Solutions — Infraestructura Corporativa (Fase 1)

Repositorio oficial de documentación técnica, arquitectura y evidencias de despliegue correspondiente a la **Fase 1 (1.er Trimestre)** del Proyecto Intermodular de **CFGS Administración de Sistemas Informáticos en Red (ASIX)** — **Grupo 04 (`asixab04`)**.

## Estructura del Repositorio

```text
CiberNova-Solutions-Fase1/
├── README.md                         # Índice general, inventario de red y resumen ejecutivo
├── docs/
│   ├── 01-planificacion-y-hitos.md   # Calendario de trabajo, hitos y reparto de tareas
│   ├── 02-arquitectura-e-infraestructura.md # Diseño de red, Proxmox VE ZFS y dimensionamiento
│   ├── 03-directorio-activo-dns-dhcp.md     # AD DS (cibernova.local), DNS integrado, DHCP y GPO
│   ├── 04-almacenamiento-dfs.md      # Servidores de archivos FS01/FS02, DFS-N, DFS-R, ABE y cuotas
│   ├── 05-servidores-web-bbdd.md     # Nodos Linux web-db01 y web-db02 (Nginx, MariaDB, UFW)
│   └── 06-backups-y-contingencia.md  # Estrategia de copias vzdump (.vma.zst) y recuperación ante fallos
└── evidencias/                       # Capturas de validación técnica organizadas por nodo
    ├── Backups.png                   # Copias de seguridad vzdump en nodo Proxmox asixab04
    ├── DC01/                         # AD DS, OUs, usuarios, grupos, DNS, DHCP, red y repadmin
    ├── DC02/                         # Réplica AD DS, DNS, resolución web y repadmin
    ├── FS01/                         # Estructura C:\Empresa, DFS-N, DFS-R y red
    ├── FS02/                         # Réplica DFS-N y configuración de red
    ├── WEB-DB01/                     # Estado Nginx, MariaDB, DNS y red
    └── WEB-DB02/                     # Configuración de red y resolución de nombres
```

## Inventario de Infraestructura (`cibernova.local`)

El entorno se despliega sobre un hipervisor **Proxmox VE (`asixab04`)** respaldado por almacenamiento **ZFS RAID 10** en el segmento de red corporativo **`192.168.200.0/22`** (puerta de enlace `192.168.200.254`).

| VM ID | Hostname | Sistema Operativo | Dirección IPv4 | Rol Principal |
| :--- | :--- | :--- | :--- | :--- |
| **100** | `dc01` | Windows Server 2022 | `192.168.202.65/22` | Controlador de Dominio Principal (AD DS, DNS, DHCP) |
| **102** | `dc02` | Windows Server 2022 | `192.168.202.66/22` | Controlador de Dominio Secundario / Réplica (AD DS, DNS) |
| **103** | `fs01` | Windows Server 2022 | `192.168.202.67/22` | Servidor de Archivos Principal (SMB, DFS-N, DFS-R, FSRM) |
| **104** | `fs02` | Windows Server 2022 | `192.168.202.68/22` | Servidor de Archivos Secundario / Réplica (SMB, DFS-N, DFS-R) |
| **105** | `web-db01` | Ubuntu Server 24.04 LTS | `192.168.202.71/22` | Servidor Web y Base de Datos Principal (Nginx, MariaDB, UFW) |
| **106** | `web-db02` | Ubuntu Server 24.04 LTS | `192.168.202.72/22` | Servidor Web y Base de Datos Secundario (Nginx, MariaDB, UFW) |

## Equipo de Trabajo — Grupo 04 (`asixab04`)

* **Biel López Calvino**
* **Aniol Guitart**
