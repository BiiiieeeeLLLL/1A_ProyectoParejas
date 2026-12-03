# 06. Estrategia de Backups y Plan de Contingencia

## 1. Política de Copias de Seguridad en Proxmox VE (`asixab04`)
Para garantizar la recuperación íntegra de todos los servicios críticos de **CiberNova Solutions** ante fallos de configuración, corrupción de datos o incidentes operativos, se realizan copias de seguridad completas de máquina virtual mediante **`vzdump`** con compresión **`Zstandard (.vma.zst)`** en el almacenamiento `local` del nodo `asixab04`.

## 2. Inventario de Backups Verificados
Según la auditoría del almacenamiento de copias en Proxmox VE (`evidencias/Backups.png`), se dispone de instantáneas recientes de los 6 nodos de producción:

| Archivo de Backup (`storage: local`) | VM ID | Nodo | Fecha y Hora | Formato | Tamaño |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `vzdump-qemu-105-2026_12_02-11_03_32.vma.zst` | `105` | `web-db01` | 2026-12-02 11:03:32 | `vma.zst` | `2.35 GiB` |
| `vzdump-qemu-106-2026_12_01-15_45_22.vma.zst` | `106` | `web-db02` | 2026-12-01 15:45:22 | `vma.zst` | `2.18 GiB` |
| `vzdump-qemu-100-2026_12_01-10_52_03.vma.zst` | `100` | `dc01` | 2026-12-01 10:52:03 | `vma.zst` | `14.10 GiB` |
| `vzdump-qemu-104-2026_11_30-13_19_22.vma.zst` | `104` | `fs02` | 2026-11-30 13:19:22 | `vma.zst` | `13.18 GiB` |
| `vzdump-qemu-103-2026_11_30-13_13_36.vma.zst` | `103` | `fs01` | 2026-11-30 13:13:36 | `vma.zst` | `14.10 GiB` |
| `vzdump-qemu-102-2026_11_30-13_07_54.vma.zst` | `102` | `dc02` | 2026-11-30 13:07:54 | `vma.zst` | `13.64 GiB` |

## 3. Procedimiento de Contingencia y Recuperación
1. **Conmutación por fallo de servicios redundantes (RTO < 1 min):**
   * **Autenticación y DNS:** Si `dc01` queda fuera de servicio, `dc02` (`192.168.202.66`) asume de forma transparente las peticiones LDAP, Kerberos y resolución DNS del dominio `cibernova.local`.
   * **Archivos Corporativos:** Si `fs01` cae, los clientes conectados mediante `\\cibernova.local\empresa` son redirigidos automáticamente a `fs02` (`192.168.202.68`), manteniendo acceso íntegro gracias a la réplica DFS-R.
   * **Web / BBDD:** Disponibilidad dual mediante los nodos `web-db01` y `web-db02`.
2. **Restauración completa de VM desde `vzdump` (RTO ~ 5–10 min):**
   * En caso de pérdida irrecuperable de un nodo, se restaura la imagen `.vma.zst` correspondiente desde Proxmox VE (`qmrestore`) sobre el almacenamiento ZFS RAID 10, verificando posteriormente la sincronización de AD (`repadmin /syncall`) o DFS-R (`dfsrdiag`).
