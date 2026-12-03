# 04. Almacenamiento Corporativo y DFS (`FS01` / `FS02`)

## 1. Arquitectura de Alta Disponibilidad de Archivos
El almacenamiento centralizado de **CiberNova Solutions** se sustenta en dos servidores Windows Server 2022 unidos al dominio:
* **`FS01` (`192.168.202.67`):** Servidor de archivos primario y servidor de espacio de nombres DFS.
* **`FS02` (`192.168.202.68`):** Servidor de archivos secundario y destino de replicación DFS-R.

## 2. Espacio de Nombres DFS (`\\cibernova.local\empresa`)
Se ha implementado un espacio de nombres basado en dominio en **Modo Windows Server 2008**, respaldado localmente en `C:\Empresa` en ambos servidores:
* `\\cibernova.local\empresa\Comun` — Documentación general y plantillas corporativas.
* `\\cibernova.local\empresa\Departamentos` — Áreas departamentales segmentadas por permisos NTFS.
* `\\cibernova.local\empresa\Personales` — Carpetas individuales de usuario.
* `\\cibernova.local\empresa\Proyectos` — Espacios colaborativos por proyecto.

### Estructura Departamental (`Departamentos`)
Cada departamento cuenta con subcarpetas específicas verificadas en `FS01` (evidencias en `evidencias/FS01/`):
* **Administracion:** `Contabilidad`, `Facturacion`, `Presupuestos`
* **Comercial:** `Clientes`, `Ofertas`
* **Consultoria:** Documentación de proyectos de consultoría
* **Desarrollo:** `Becarios`, `Codigo`, `Releases`
* **Direccion:** `Actas`, `Comunicados`, `Estrategia`
* **Legal:** `Comite_Seguridad`, `Contratos`, `Politicas`
* **Marketing:** `Campanas`, `Diseno`
* **RRHH:** `Buzon_Documentacion`, `Expedientes`, `Nominas`, `Seleccion`
* **Sistemas:** `Documentacion`, `Privado`, `Software`
* **Soporte:** `Base_Conocimiento`, `Incidencias`

## 3. Replicación DFS-R (`Grupo asixab04`)
La sincronización continua de datos entre nodos se gestiona mediante el grupo de replicación **`Grupo asixab04`** en `cibernova.local`:
* **Miembro 1:** `FS01` — Ruta local `C:\Empresa` — Estado: `Habilitada` — Cuota provisional: `4,00 GB`.
* **Miembro 2:** `FS02` — Ruta local `C:\Empresa` — Estado: `Habilitada` — Cuota provisional: `4,00 GB`.

## 4. Seguridad SMB, ABE y Cuotas
* **Access-Based Enumeration (ABE):** Habilitado en los recursos compartidos para que cada empleado visualice exclusivamente las carpetas sobre las que posee permisos efectivos de lectura.
* **Control de Acceso NTFS:** Herencia deshabilitada en carpetas sensibles (`Nominas`, `Expedientes`, `Privado`, `Estrategia`, `Comite_Seguridad`) asignando ACLs vinculadas a los grupos `DL_*_Lee` y `DL_*_Mod`.
* **Gestión de Cuotas (FSRM):** Control de capacidad por carpeta departamental y personal para evitar el agotamiento del volumen de almacenamiento.
