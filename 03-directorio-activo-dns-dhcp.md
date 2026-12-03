# 03. Directorio Activo, DNS y DHCP (`cibernova.local`)

## 1. Arquitectura de Active Directory Domain Services (AD DS)
Se ha desplegado un bosque y dominio único **`cibernova.local`** con redundancia mediante dos controladores de dominio con rol de Catálogo Global (GC) en el sitio `Default-First-Site-Name`:
* **`DC01` (`192.168.202.65`):** Controlador de dominio primario, servidor DNS integrado en AD y servidor DHCP.
* **`DC02` (`192.168.202.66`):** Controlador de dominio secundario y servidor DNS replicado.

### Verificación de Replicación AD DS
La replicación bidireccional entre `DC01` y `DC02` se ha validado mediante `repadmin /replsummary`, confirmando **0 errores en los 5 contextos de directorio** tanto en origen como en destino (evidencias en `evidencias/DC01/repadmin.png` y `evidencias/DC02/repadmin.png`).

## 2. Estructura de Unidades Organizativas (OUs)
Bajo la unidad raíz **`CiberNova`** se ha diseñado una jerarquía modular para aplicar directivas de grupo (GPO) y delegar administración de forma granular:

```text
cibernova.local
└── CiberNova
    ├── Bajas_Deshabilitados   # Cuentas de usuarios inactivos o dados de baja
    ├── Cuentas_Servicio       # svc_backup, svc_bbdd, svc_ia, svc_web
    ├── Equipos                # Estaciones de trabajo corporativas
    ├── Servidores             # Servidores miembros del dominio
    └── Usuarios               # Cuentas nominales + cuentas administrativas (ADM)
        ├── Administracion     # Contabilidad, facturación y tesorería (7 usuarios)
        ├── Comercial          # Ventas y preventa Barcelona/Madrid/Valencia (12 usuarios)
        ├── Consultoria        # Consultores sénior y júnior por sedes (20 usuarios)
        ├── Desarrollo         # Backend, frontend, full-stack, QA y DevOps (16 usuarios)
        ├── Direccion          # Dirección general, operaciones y CTO (4 usuarios)
        ├── Legal              # Abogacía y cumplimiento normativo (4 usuarios)
        ├── Marketing          # Campañas y diseño
        ├── RRHH               # Selección, nóminas y formación (5 usuarios)
        ├── Sistemas           # Administración de sistemas, redes y ciberseguridad (6 usuarios + 6 cuentas ADM)
        └── Soporte            # Soporte técnico N1/N2 y coordinación (9 usuarios)
```

> **Seguridad de Privilegios:** El personal técnico del departamento de **Sistemas** dispone de cuentas separadas para tareas cotidianas y cuentas dedicadas con sufijo **`(ADM)`** para administración privilegiada, siguiendo el principio de mínimo privilegio.

## 3. Modelo de Grupos de Seguridad (AGDLP)
* **Grupos Transversales:** `Becarios` (personal en prácticas de distintas áreas) y `Comite_Seguridad` (miembros designados para políticas y auditoría).
* **Grupos Domain Local (`DL_*`):** Nomenclatura normalizada por departamento, subcarpeta y nivel de acceso (`_Lee` para lectura y `_Mod` para modificación), como `DL_Adm_Lee`, `DL_Adm_Mod`, `DL_Des_Cod_Lee`, `DL_Dir_Est_Lee`, `DL_Leg_CS_Mod`, entre otros.

## 4. Servicio DNS Integrado en Active Directory
La zona de búsqueda directa **`cibernova.local`** se replica automáticamente entre `DC01` y `DC02` (SOA gestionado por el clúster AD, registros NS apuntando a `dc01.cibernova.local` y `dc02.cibernova.local`).

| Registro Host (A) | Dirección IPv4 | Tipo |
| :--- | :--- | :--- |
| `dc01.cibernova.local` | `192.168.202.65` | Estático |
| `dc02.cibernova.local` | `192.168.202.66` | Estático |
| `fs01.cibernova.local` | `192.168.202.67` | Estático |
| `fs02.cibernova.local` | `192.168.202.68` | Estático |
| `web-db01.cibernova.local` | `192.168.202.71` | Estático |
| `web-db02.cibernova.local` | `192.168.202.72` | Estático |

## 5. Servicio DHCP (`DC01`)
Configurado en `dc01.cibernova.local` bajo el ámbito **`[192.168.200.0] CiberNova`**:
* **Intervalo de distribución:** `192.168.202.72` a `192.168.202.78`.
* **Opciones de ámbito:**
  * `003 Enrutador`: `192.168.200.254`
  * `006 Servidores DNS`: `192.168.202.65`, `192.168.202.66`
  * `015 Nombre de dominio DNS`: `cibernova.local`
* **Control de acceso MAC (Filtro Permitir habilitado):** Autorización explícita por dirección física para los nodos del laboratorio (`dc02`, `fs01`, `fs02`, `web-db01`, `web-db02`), bloqueando concesiones a dispositivos no autorizados.
