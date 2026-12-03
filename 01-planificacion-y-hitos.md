# 01. Planificación, Calendario de Trabajo e Hitos (Fase 1)

## 1. Enfoque Metodológico del Trimestre
De acuerdo con las directrices del Proyecto Intermodular de 2.º de CFGS ASIX, el proyecto global se divide en tres fases trimestrales abordadas íntegramente por el equipo de trabajo. Durante esta **Fase 1 (1.er Trimestre)** se ha establecido el núcleo de la infraestructura corporativa de **CiberNova Solutions**, garantizando redundancia de servicios críticos, gestión centralizada de identidades, almacenamiento distribuido y copias de seguridad verificadas.

## 2. Calendario de Ejecución e Hitos

| Semana | Fechas (2026) | Hito / Fase de Trabajo | Entregables y Validaciones |
| :--- | :--- | :--- | :--- |
| **S1–S2** | 14 Sep – 27 Sep | **Hito 1: Análisis y Planificación Inicial** | Definición del escenario corporativo (sedes Barcelona, Madrid y Valencia, 10 departamentos), plan de direccionamiento IP (`192.168.200.0/22`) y cronograma inicial entregado al profesorado. |
| **S3–S4** | 28 Sep – 11 Oct | **Hito 2: Despliegue de Virtualización Base** | Configuración del nodo Proxmox VE (`asixab04`) con almacenamiento ZFS RAID 10 y aprovisionamiento de las 6 máquinas virtuales base (`VMID 100` a `106`). |
| **S5–S7** | 12 Oct – 01 Nov | **Hito 3: Identidad, Red y Directorio Activo** | Promoción de `dc01` y `dc02` al dominio `cibernova.local`, creación de Unidades Organizativas, cuentas de usuario/servicio, grupos Domain Local/transversales, DNS integrado y ámbito DHCP con filtrado MAC. |
| **S8–S9** | 02 Nov – 15 Nov | **Hito 4: Almacenamiento Corporativo DFS** | Despliegue de `fs01` y `fs02`, configuración del espacio de nombres `\\cibernova.local\empresa`, grupo de replicación DFS-R (`Grupo asixab04`), permisos NTFS/SMB con ABE y cuotas. |
| **S10–S11** | 16 Nov – 29 Nov | **Hito 5: Servicios Web y Bases de Datos** | Instalación y bastionado de `web-db01` y `web-db02` con Nginx, MariaDB 10.11 y cortafuegos UFW; alta de registros DNS tipo A y validación de conectividad interna. |
| **S12** | 30 Nov – 04 Dic | **Hito 6: Backups, Auditoría y Entrega** | Ejecución de copias `vzdump` (`.vma.zst`) de los 6 nodos, pruebas de replicación y contingencia, recopilación de evidencias y entrega final (4 de diciembre de 2026). |

## 3. Distribución de Responsabilidades
Todo el equipo participa en el diseño, validación cruzada y documentación de cada bloque técnico para asegurar el dominio completo de la infraestructura:
* **Virtualización, Plataforma Windows Server y Directorio Activo:** Despliegue en Proxmox VE (`asixab04`), configuración de AD DS, DNS, DHCP, estructura de OUs, grupos de seguridad y servidores de archivos DFS (`dc01`, `dc02`, `fs01`, `fs02`).
* **Sistemas Linux, Servicios Web/BBDD, Seguridad y Documentación:** Aprovisionamiento y hardening de nodos Linux (`web-db01`, `web-db02`), configuración de Nginx, MariaDB, UFW, auditoría de conectividad, gestión de copias `vzdump` y estructuración del repositorio técnico.
