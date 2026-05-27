# Respuestas

## R1: Segmentación de la Red

### ¿Qué tipo de dispositivo de red puede cumplir simultáneamente las funciones de firewall, router y control de acceso entre zonas?

Un firewall de próxima generación (NGFW) cumple simultáneamente estas funciones. En este proyecto se utilizó pfSense, una solución basada en FreeBSD que actúa como firewall con inspección de estado (stateful), router con enrutamiento entre interfaces y zonas, y dispositivo de control de acceso mediante reglas por interfaz. pfSense permite definir políticas de acceso diferenciadas para cada zona (DMZ, Servidores Internos, LAN de empleados), aplicando el principio de mínimo privilegio entre ellas.

### ¿Cómo se interconectan las zonas a nivel físico y lógico en un entorno virtualizado?

A nivel físico, cada zona se representa mediante un adaptador de red virtual asignado a la VM de pfSense. A nivel lógico, cada adaptador corresponde a una interfaz configurada en pfSense con su propia subred. En VirtualBox se utilizaron redes internas para conectar VMs del mismo PC físico, y adaptadores en modo Bridged para conectar VMs de diferentes PCs a través de la red física del hotspot móvil. Las reglas de firewall en pfSense controlan qué tráfico puede pasar entre las interfaces, segmentando lógicamente las zonas aunque compartan el mismo medio físico.

## R2: Control de Acceso a los Recursos

### ¿En qué capa del modelo TCP/IP opera la restricción de acceso por protocolo/puerto?

La restricción de acceso por protocolo y puerto opera en la capa de transporte (capa 4) del modelo TCP/IP. pfSense inspecciona los encabezados TCP/UDP para identificar el puerto de destino y aplicar las reglas correspondientes. SSH opera en el puerto 22, RDP en el puerto 3389, TeamViewer en el 5938 y AnyDesk en el 7070. Las reglas de firewall permiten o bloquean el tráfico basándose en estos puertos, independientemente del contenido de los paquetes.

### ¿Qué tipo de reglas debe configurar en el dispositivo de control de acceso para permitir solo SSH y RDP hacia los servidores?

Se deben configurar reglas de tipo Pass para los puertos 22 (SSH) y 3389 (RDP) desde las interfaces autorizadas hacia los servidores, y reglas de tipo Block para cualquier otro protocolo de administración remota. En pfSense se configuraron las siguientes reglas en la interfaz LAN (DMZ) y OPT1 (INTER_SERVERS):

- Pass TCP puerto 22 desde subnets autorizadas hacia servidores Linux
- Pass TCP puerto 3389 desde subnets autorizadas hacia servidores Windows
- Block TCP puerto 5938 (TeamViewer) desde cualquier origen
- Block TCP puerto 7070 (AnyDesk) desde cualquier origen

## R3: Filtrado de Contenido Web

### ¿Qué diferencia existe entre un firewall de paquetes y un proxy con filtrado de contenido?

Un firewall de paquetes opera en las capas 3 y 4 del modelo TCP/IP, tomando decisiones de permitir o bloquear tráfico basándose en IPs de origen y destino, puertos y protocolos. No inspecciona el contenido de los paquetes ni puede filtrar por categorías de sitios web.

Un proxy con filtrado de contenido opera en la capa de aplicación (capa 7), actuando como intermediario entre el cliente y el servidor web. Puede inspeccionar el contenido de las solicitudes HTTP/HTTPS, clasificar los sitios por categorías (adultos, juegos, apuestas, etc.) y tomar decisiones basadas en políticas de contenido. Esto permite un control mucho más granular del tráfico web.

### ¿Qué solución es más apropiada para el filtrado por categorías?

Un proxy con filtrado de contenido es la solución más apropiada para el filtrado por categorías. En este proyecto se implementó Squid como proxy HTTP y SquidGuard como filtro de contenido integrado. SquidGuard utiliza listas negras (blacklists) organizadas por categorías para bloquear sitios web no autorizados. Se descargó la blacklist de la Universidad de Toulouse que clasifica sitios en categorías como adult, gambling, drogue, entre otras. Esta solución permite bloquear categorías completas de contenido sin necesidad de especificar cada sitio individualmente, lo que es mucho más escalable que las reglas de firewall por IP.

## R4: Plataforma de equipos clientes y servidores

### Justificación del sistema operativo para cada servidor:

- pfSense (FreeBSD): sistema operativo BSD especializado en funciones de red, con alto rendimiento en enrutamiento y filtrado de paquetes, herramientas integradas de firewall (pf), VPN y proxy.

- Servidor Web (Ubuntu Server 24.04 LTS): distribución Linux con soporte a largo plazo, amplia documentación, compatible con Nginx y con bajo consumo de recursos al no tener interfaz gráfica.

- Servidor DNS DMZ (AlmaLinux 9): distribución empresarial compatible con RHEL, con SELinux habilitado por defecto que refuerza el aislamiento del proceso BIND9 mediante control de acceso obligatorio. Ideal para servidores críticos que requieren alta seguridad.

- Controlador de Dominio (Windows Server 2022): Active Directory Domain Services es un servicio nativo de Microsoft, con integración perfecta con equipos Windows 11. Ofrece gestión centralizada de usuarios, políticas de grupo y autenticación Kerberos.

- Servidor de Archivos (Windows Server 2022): la integración nativa con Active Directory permite gestionar permisos de carpetas compartidas SMB directamente por grupos del dominio, simplificando la administración y garantizando consistencia con las políticas de seguridad.

- Equipos cliente (Windows 11 Pro): sistema operativo estándar para equipos de trabajo en entornos empresariales Windows, con soporte nativo para unirse a dominios Active Directory y recibir GPOs.

## R5: Autenticación centralizada y políticas de acceso por rol

### ¿Qué servicio de directorio permite gestionar de forma centralizada la autenticación y las políticas de los equipos cliente de una red empresarial Windows o Linux?

En entornos Windows, Active Directory Domain Services (AD DS) de Microsoft es el servicio de directorio estándar para gestión centralizada de autenticación y políticas. Utiliza el protocolo Kerberos para autenticación, LDAP para consultas al directorio y Group Policy Objects (GPOs) para aplicar políticas diferenciadas por usuario, grupo o unidad organizativa.

En entornos heterogéneos o Linux, la alternativa de código abierto es OpenLDAP, que implementa el protocolo LDAP para gestión de usuarios y grupos. Puede integrarse con Samba para compartir recursos con equipos Windows y con PAM para autenticación en sistemas Linux.

En este proyecto se utilizó Active Directory Domain Services con Windows Server 2022 dado que los equipos cliente son Windows 11 Pro, lo que garantiza compatibilidad nativa y simplifica la configuración de GPOs.

### ¿Cómo se verifica que una política de grupo se está aplicando correctamente en un equipo cliente Windows?

Se puede verificar mediante los siguientes métodos:

- Ejecutar gpresult en CMD para ver las políticas aplicadas al usuario y equipo actual:

`gpresult /r`

- Forzar la actualización de políticas y verificar el resultado:

`gpupdate /force`

- Usar el visor de eventos de Windows (eventvwr) para revisar los logs de aplicación de GPOs.

- Verificar directamente el comportamiento: intentar abrir CMD o Panel de Control con un usuario normal y confirmar que está bloqueado.

## R6: Distribución de software autorizado

### ¿Cómo se puede restringir el acceso a un recurso de red compartido SMB a un grupo específico de usuarios del directorio?

En Windows Server con Active Directory se configura en dos niveles:

- Permisos de compartir (Share Permissions): definen quién puede acceder a la carpeta a través de la red. Se configuró otorgando permiso de lectura únicamente al grupo GRP_Soporte y denegando acceso a todos los demás.

- Permisos NTFS (Security Permissions): definen quién puede acceder al sistema de archivos localmente. Se configuró agregando 
GRP_Soporte con permisos de lectura y ejecución en las propiedades de seguridad de la carpeta.

Ambos niveles de permisos deben configurarse de forma consistente. El acceso efectivo es el más restrictivo entre los permisos de compartir y los permisos NTFS.

### ¿Dónde debe ubicarse este servidor, en la zona de servidores internos o en la DMZ?

El servidor de archivos debe ubicarse en la zona de servidores internos, no en la DMZ. La DMZ está diseñada para alojar servicios que necesitan ser accesibles desde Internet de forma controlada. El servidor de archivos con software autorizado solo debe ser accesible para los analistas de soporte técnico desde la red interna, nunca desde Internet. Ubicarlo en la DMZ expondría información sensible de la empresa a potenciales atacantes externos. Al estar en la zona de servidores internos, pfSense garantiza que solo el tráfico SMB proveniente de usuarios autorizados de la red interna pueda llegar a él.

## R7: Servidor Web Corporativo en la DMZ

### ¿Qué protocolo garantiza la confidencialidad del tráfico web entre el cliente y el servidor?

El protocolo HTTPS (HTTP Secure) garantiza la confidencialidad del tráfico web mediante cifrado TLS (Transport Layer Security). En este proyecto se configuró HTTPS en el servidor web con un certificado SSL autofirmado generado con OpenSSL. El certificado cifra toda la comunicación entre el navegador del empleado y el servidor web, protegiendo la información transmitida de posibles interceptaciones. En un ambiente de producción se utilizaría un certificado firmado por una Autoridad Certificadora (CA) reconocida como Let's Encrypt para evitar advertencias de seguridad en los navegadores.

### ¿Cómo se gestiona la resolución del nombre del dominio corporativo dentro de la red?

La resolución del dominio corporativo mackbecav.net se gestiona mediante el servidor DNS de la DMZ (BIND9 en 192.168.70.35). Este servidor tiene configurada la zona autoritativa de mackbecav.net con el registro A que apunta [www.mackbecav.net](http://www.mackbecav.net/) a la IP del servidor web (192.168.70.37).

Los equipos cliente tienen configurado como DNS el Controlador de Dominio (192.168.70.8), el cual tiene configurados forwarders hacia el servidor DNS de la DMZ (192.168.70.35) para resolver dominios que no pertenecen a surconnect.local. De esta forma cuando un empleado escribe [www.mackbecav.net](http://www.mackbecav.net/) en el navegador, el proceso es:

- El equipo cliente consulta al Controlador de Dominio (DNS primario)
- El Controlador de Dominio no conoce mackbecav.net y reenvía al DNS de la DMZ
- El DNS de la DMZ resuelve [www.mackbecav.net](http://www.mackbecav.net/) → 192.168.70.37
- El equipo cliente se conecta al servidor web directamente

### ¿Debe el servidor DNS que resuelve el dominio corporativo estar en la DMZ o en la zona de servidores internos?

Para este proyecto se implementó un servidor DNS en la DMZ que resuelve el dominio corporativo mackbecav.net. Esta decisión tiene las siguientes implicaciones de seguridad:

- Ventajas de ubicarlo en la DMZ: puede recibir consultas tanto desde Internet como desde la red interna, es accesible para clientes externos que quieran resolver el dominio, y está aislado de la red interna en caso de compromiso.

- Desventajas: está expuesto a ataques desde Internet como DNS amplification o cache poisoning, por lo que requiere configuración rigurosa de SELinux y restricciones de consultas recursivas.

La arquitectura ideal para producción sería implementar DNS Split-Horizon con dos servidores: uno en la DMZ para consultas externas y otro en los servidores internos para consultas internas, de modo que el DNS externo no tenga visibilidad de la topología interna de la red.