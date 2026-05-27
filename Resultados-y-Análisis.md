# Resultados

## Esquema de Direccionamiento IP

Aunque en la teoría del esquema que se puede ver [aquí](wiki/Subnetting-y-Direcciones-IP), en la realidad de la virtualización no se podían generar tantas máquinas virtuales, principalmente por falta de recursos físicos, tanto de almacenamiento como de RAM de nuestros computadores. Por esto se virtualizaron solamente el pfSense, el servidor Web, el servidor DNS de la DMZ, el Controlador de Dominio, el Servidor de Archivos, el DNS interno (aunque finalmente no se usó) y el PC de Empleado, donde se gestionaron tanto el empleado normal como el de soporte y TI.

A continuación, puede ver una tabla de asignación de IPs por dispositivo en la red:

| Dispositivo | Zona | IP Asignada | Prefijo
| :--- | :--- | :--- | :--- |
| pfSense (WAN) | WAN | DHCP | - |
| pfSense (DMZ) | DMZ_PUBLIC | 192.168.70.33 | /29 |
| pfSense (INTER_SERVERS) | INTER_SERVERS | 192.168.70.1 | /27 |
| pfSense (VLAN_ING_ | VLAN_ING | 192.168.10.1 | /19 |
| Server Web | DMZ_PUBLIC | 192.168.70.37 | /29 |
| Server DNS DMZ | DMZ_PUBLIC | 192.168.70.35 | /29 |
| Controlador de Dominio | INTER_SERVERS | 192.168.70.8 | /27 |
| Server Archivos | INTER_SERVERS | 192.168.70.7 | /27 |
| PC Empleado | VLAN_ING | 192.168.10.2 | /19 |

## Montaje y Configuración

### Entorno Virtualizado

La infraestructura se implementó distribuida en 2 PCs físicos conectados mediante hotspot móvil:

- PC1 (16GB RAM): pfSense, DMZ, Kali Linux (Administración del pfSense), PC Empleado
- PC2 (16GB RAM): Controlador de Dominio, Servidor de Archivos, DNS Interno (inutilizado) 

Se utilizó VirtualBox como hipervisor principal para las VMs de pfSense y servidores Linux, y VMware Workstation para la VM de Windows 11 Pro en el PC 1.

### Configuración del Entorno Virtual

Para la comunicación entre VMs del mismo PC se usaron redes internas de VirtualBox con el nombre dmz. Para la comunicación entre VMs de diferentes PCs se usaron adaptadores en modo Bridged apuntando al adaptador WiFi de cada PC, permitiendo que el tráfico fluyera a través del hotspot móvil compartido.

### Orden de Implementación

Orden de Implementación

1. Configuración de pfSense con interfaces y reglas básicas
2. Configuración del Servidor DNS de la DMZ con la zona mackbecav.net
3. Configuración del Servidor Web con Nginx y HTTPS
4. Verificación de conectividad entre zonas
5. Configuración del Controlador de Dominio con Active Directory y GPOs
6. Configuración del Servidor de Archivos con carpeta compartida SMB
7. Unión del PC empleado al dominio
8. Configuración de Squid y SquidGuard para filtrado de contenido
9. Verificación integral de todos los requerimientos

## Validación de Políticas de Acceso por Rol

### Usuario Normal (martin polo — GRP_Empleados)

Se verificaron las siguientes restricciones:

- Panel de Control bloqueado: al intentar abrirlo aparece mensaje de restricción por administrador
- CMD bloqueado: al intentar abrir el Símbolo del sistema aparece mensaje de acceso restringido
- Instalación de software restringida: el sistema solicita credenciales de administrador al intentar instalar cualquier aplicación
- Cuenta de invitado deshabilitada: no aparece en las opciones de inicio de sesión
- Política de contraseñas: longitud mínima 10 caracteres con complejidad requerida verificada al crear usuarios
- Bloqueo de cuenta: tras 3 intentos fallidos la cuenta queda bloqueada automáticamente

### Usuario Soporte (karol esquivel — GRP_Soporte)

Se verificaron los mayores privilegios:

- Panel de Control accesible sin restricciones
- CMD accesible sin restricciones
- Instalación de software permitida
- Acceso a \192.168.70.7\SoftwareAutorizado exitoso
- Capacidad de desbloquear cuentas bloqueadas desde Active Directory

## Validación de Acceso al Servidor Web

### Acceso desde la LAN

Desde el PC empleado (192.168.10.2) se verificó:

- `nslookup www.mackbecav.net` resuelve correctamente a 192.168.70.37
- https://www.mackbecav.net/ carga la página corporativa de SurConnect IT Solutions en el navegador Edge
- La conexión usa HTTPS con certificado SSL, garantizando confidencialidad del tráfico

### Control de Acceso Perimetral
Se verificaron los siguientes casos de acceso permitido y denegado:

Acceso permitido:

- PC empleado → https://www.mackbecav.net/: exitoso
- PC empleado → RDP a servidor Windows: exitoso (puerto 3389)
- PC empleado → SSH a servidor Linux: exitoso (puerto 22)

Acceso denegado:

- PC empleado → Telnet (puerto 23): bloqueado por pfSense
- PC empleado → TeamViewer (puerto 5938): bloqueado por pfSense
- PC empleado → AnyDesk (puerto 7070): bloqueado por pfSense
- PC empleado → ``pornhub.com``: bloqueado por SquidGuardAcceso desde la LAN
