# 05. Servidores Web y Bases de Datos (`web-db01` / `web-db02`)

## 1. Arquitectura de Nodos Linux
Para alojar las aplicaciones corporativas internas, portales y bases de datos relacionales se han desplegado dos servidores **Ubuntu Server 24.04 LTS**:
* **`web-db01` (`192.168.202.71/22`):** Nodo web y base de datos principal.
* **`web-db02` (`192.168.202.72/22`):** Nodo web y base de datos secundario.

## 2. Stack de Servicios Desplegados
* **Servidor Web (Nginx):** Configurado como servicio habilitado al arranque (`systemctl enable nginx`), escuchando en el puerto TCP `80` (`0.0.0.0:80`) y sirviendo respuestas `HTTP 200 OK` verificadas desde clientes y controladores de dominio.
* **Motor de Base de Datos (MariaDB 10.11.14):** Configurado como servicio persistente (`mariadb.service`), enlazado inicialmente a interfaz local (`127.0.0.1:3306`) para garantizar aislamiento frente a accesos no autorizados externos.
* **Administración Remota (OpenSSH):** Acceso administrativo seguro mediante SSH en el puerto TCP `22`.

## 3. Seguridad Perimetral y Resolución de Nombres
* **Cortafuegos UFW:** Activo con política por defecto de denegación entrante, permitiendo únicamente los puertos estrictamente necesarios para operación y administración: `22/tcp` (SSH), `80/tcp` (HTTP), `443/tcp` (HTTPS) y `3306/tcp` (MariaDB bajo control de red interna).
* **Integración DNS:** Ambos nodos resuelven correctamente todos los hosts del dominio `cibernova.local` (`dc01`, `dc02`, `fs01`, `fs02`, `web-db01`, `web-db02`) consultando a los servidores DNS internos `192.168.202.65` y `192.168.202.66` (evidencias en `evidencias/WEB-DB01/DNS.png` y `evidencias/WEB-DB02/hosts.png`).
