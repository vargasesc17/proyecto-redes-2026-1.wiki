# 🖥️ Equipos y Servidores en la Empresa

A continuación, se van a mencionar todos los equipos y servidores junto con su sistema operativo que van a ser necesarios para la realización efectiva de la red empresarial, especificando por qué se utiliza ese modelo y ese SO y la asignación de los servicios.

### Routers ISP

- **Cisco ASR 1001-X:** Router de Cisco con conexión Ethernet, con 6 puertos y ancho de banda que va desde 2.5G a 20G. Tiene como protocolos de seguridad WPA2-Enterprise, WPA2-PSK, garantizando de esta manera una efectiva entrega de servicios al Firewall.

### Firewall

| Dispositivo | Dirección | Funcionalidad | Servicios | Ubicación |
| :--- | :--- | :--- | :--- | :--- |
| Firewall (pfSense) | 192.168.70.41 (TRANSIT_0), 192.168.70.45 (TRANSIT_1), 192.168.70.49 (TRANSIT_2) | Se va a encargar de controlar y filtrar todo el tráfico entre el Internet, la DMZ, la LAN de empleados y los servidores internos. Es el único punto de entrada y salida que va a tener la empresa. | Inspección de estado (stateful), NAT/PAT, Reglas para cada interfaz, pfBlockerNG (bloquea IPs y dominios maliciosos), Suricata (IDS/IPS), DHCP Server, DNS Resolver, Traffic Shaper. Además del logging y el dashboard web. | Perímetro de red, entre el ISP, el núcleo y DMZ. |

### DMZ

| Dispositivo | Dirección | Funcionalidad | Servicios | Ubicación |
| :--- | :--- | :--- | :--- | :--- |
| Switch DMZ | 192.168.68.5 (MANAGEMENT), 192.168.70.34 (DMZ_PUBLIC) | Interconecta los servidores de la DMZ con el Firewall (pfSense) y entre sí. Segmenta los servidores públicos en una red separada a la de la empresa, garantizando que el tráfico entrante o saliente pase por el Firewall. | Switching de capa 2, 802.1Q (si es necesario), STP/RSTP, Seguridad de puertos, enlaces en cobre y uplink hacia el pfSense, BPDU Guard (para evitar ataques STP). | DMZ |
| Servidor DNS (Público) | 192.168.70.35 (DMZ_PUBLIC) | Resuelve consultas DNS que provienen del Internet hacia los recursos públicos de la empresa. No tiene visibilidad de la red interna. Con SELinux se refuerza el aislamiento del proceso BIND9 mediante Control de Acceso Obligatorio. | Uso de Red Hat Enterprise Linux (RHEL) como SO, BIND9 (TCP/UDP en el puerto 53), DNS Split Horizon (separación de consultas internas de las externas del Internet), SELinux para reforzar el sistema. | DMZ |
| Servidor Proxy Inverso | 192.168.70.36 (DMZ_PUBLIC) | Es el primer punto de contacto de todo el tráfico entrante de Internet (HTTP/HTTPS) con la empresa. Revisa las peticiones y las envía al servidor web, distribuyendo cargas y ocultando la arquitectura interna del exterior. | Uso de Debian 12 y Nginx (proxy reverso), soporte de TLS/SSL (HTTPS), headers de seguridad (HSTS), bajo consumo de recursos. | DMZ |
| Servidor Web | 192.168.70.37 (DMZ_PUBLIC) | Va a alojar y servir los sitios web de la empresa, recibiendo el tráfico desde el proxy inverso. Se gestiona de manera remota con SSH para así administrar recursos y administrar Nginx. | Uso de Ubuntu Server 24.04 LTS y Nginx (para manejar muchas peticiones simultáneas sin gastar mucha RAM), SSH administrado de manera remota, HTTP/HTTPS, certificados SSL internos y logs de acceso. | DMZ |
| Servidor Correo/SFTP | 192.168.70.38 (DMZ_PUBLIC) | Provee transferencia de archivos de forma cifrada y segura para clientes externos que necesiten comunicarse con la empresa. Viaja cifrado mediante SSH, garantizando así confidencialidad e integridad. | Uso de Ubuntu Server 24.04 LTS y OpenSSH para el cifrado, SFTP, todo el tráfico de archivos cifrado, administración fácil de permisos y configuraciones, gestión de usuarios por directorio restringido. | DMZ |

### Core

| Dispositivo | Dirección | Funcionalidad | Servicios | Ubicación |
| :--- | :--- | :--- | :--- | :--- |
| Core Switch 1 | 192.168.68.2 (MANAGEMENT), 192.168.70.46 (TRANSIT_1) | Se encarga del enrutamiento entre VLANs, enlace con Firewall y servidores internos, gestiona el tráfico de la red. Capaz de mantener la red aun sin el switch 2. | Routing L3 (inter-VLAN), STP/RSTP (árbol de expansión), HSRP o VRRP (gateway redundante), QoS (gestión y mejora del flujo de tráfico), ACLs de capa 3, EtherChannel (enlace con Core-2 por fibra óptica), soporte de VLANs 10/20/30/40/50 | Zona del núcleo (Core) |
| Core Switch 2 | 192.168.68.3 (MANAGEMENT), 192.168.70.50 (TRANSIT_2) | Trabaja de la mano con el Switch 1, mismas funcionalidades y actúa a modo de backup por si ese llega a fallar. | Mismos que el Switch 1. | Zona del núcleo (Core) |

### Switches de Distribución

| Dispositivo | Dirección | Funcionalidad | Servicios | Ubicación |
| :--- | :--- | :--- | :--- | :--- |
| Switches de Distribución | 192.168.68.4 (MANAGEMENT) | Encargados de manejar el tráfico de cada VLAN y dirigirlo hacia el núcleo. Es una capa intermedia, manejando uplinks y políticas especiales antes que el núcleo. | 802.1Q Trunk (trunking), STP/RSTP (para prevenir bucles), manejo VLANs 10/20/30/40/50, QoS (mejorar el flujo del tráfico), seguridad de puertos, redundancia hacia los switches core. | Zona de Distribución, entre el núcleo y las VLANs de empleados (Acceso) |

### Servidores Internos

| Dispositivo | Dirección | Funcionalidad | Servicios | Ubicación |
| :--- | :--- | :--- | :--- | :--- |
| Servidor DNS (Interno) | 192.168.70.6 (INTER_SERVERS) | Resuelve consultas DNS exclusivamente para los equipos internos de la empresa. Conoce la topología interna completa, a diferencia del DNS público de la DMZ. Trabaja en conjunto con el DNS público mediante Split-Horizon. | AlmaLinux 9, BIND9, zonas internas privadas, forwarding al DNS público para resolución externa, integración con Active Directory para resolver nombres de dominio corporativo, SELinux, sin exposición a Internet. | Zona Servidores Internos |
| Servidor de Archivos | 192.168.70.7 (INTER_SERVERS) | Almacena y comparte los archivos e información de la empresa de forma centralizada. El acceso está restringido según el grupo al que pertenezca cada usuario en Active Directory, garantizando que cada empleado solo vea lo que le corresponde. | Windows Server 2022, Samba SMB/CIFS (compartir archivos en red), integración con Active Directory para permisos por grupo, cuotas de disco, registro de accesos (auditoría), respaldo programado. | Zona Servidores Internos |
| Controlador de Dominio | 192.168.70.8 (INTER_SERVERS) | Gestiona la autenticación y autorización centralizada de todos los usuarios y equipos de la empresa con Active Directory. Aquí se definen políticas de acceso, contraseñas y permisos para las VLANs y los departamentos. | Windows Server 2022, Active Directory Domain Services (AD DS), LDAP/LDAPS, Kerberos (para autenticación), Group Policy Objects (GPO), DNS integrado con AD DS, gestión centralizada por VLANs o departamentos. | Zona Servidores Internos |
| Servidor Base de Datos | 192.168.70.9 (INTER_SERVERS) | Guarda y gestiona los datos estructurados de las aplicaciones internas de la empresa. No es accesible directamente desde Internet ni desde la red de empleados, solo se comunica con los servidores de aplicaciones que lo necesiten. | Red Hat Enterprise Linux / AlmaLinux 9, PostgreSQL, acceso restringido por IP, backups automáticos, logs de consulta para auditorías, conexión cifrada mediante TLS, SELinux. | Zona Servidores Internos |



### Empleados

| Dispositivo | Dirección | Funcionalidad | Servicios | Ubicación |
| :--- | :--- | :--- | :--- | :--- |
| Switches de Acceso | Gateways de cada VLAN + IP por switch en VLAN MANAGEMENT | Conectan los PCs y dispositivos de la VLAN asignada a la red, hacia los switches de distribución. | 802.1Q, STP/RSTP, Seguridad de puertos, BPDU Guard, PortFast en puertos de acceso, uplink trunk hacia distribución. Los switches de TI/Seguridad tienen ACLs adicionales para control. | Capa de Acceso |
| PCs Empleados | Asignado por DHCP según VLAN | Equipo de trabajo estándar para empleados de cada departamento. Restringido por GPOs del Controlador de Dominio para limitar instalación de software, acceso a configuraciones del sistema y navegación no autorizada. | Windows 11 Pro, Agente de Dominio (vinculado al AD del Controlador de Dominio), Endpoint Protection, RDP (puerto 3389, para trabajo remoto controlado), actualizaciones gestionadas centralmente por GPO, acceso restringido según perfil de usuario del departamento. | Zona de Empleados |
| PCs Empleados TI | Asignado por DHCP en VLAN TI/Seguridad únicamente | Equipo de trabajo para el personal técnico encargado de administrar la infraestructura de red, servidores y seguridad. Tiene mayores privilegios que un PC estándar para poder gestionar dispositivos de red, instalar herramientas y acceder a zonas restringidas de la red. | Windows 11 Pro con mayores permisos, Agente de Dominio, SSH, RDP, acceso a VLAN de Management, instalación de software técnico, Endpoint Protection. | Zona de Empleados |

## Virtualización

Para poder completar este proyecto, varios dispositivos deben virtualizarse para verificar una buena conexión de red, que cumpla con los requisitos propuestos por el Gerente de TI. Se deben hacer 3 redes máquinas virtuales (VMs) distintas: WAN (Internet), LAN y DMZ, todas conectadas al Firewall. Los dos switches Core se virtualidad para conectar la red interna con el Firewall. Luego los servidores internos, siendo el más importante para la demostración el Controlador de Dominio, para establecer los permisos y restricciones a los empleados. Se va a usar VMWare Fusion Pro y Virtual Box.