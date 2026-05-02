# 🖥️ Equipos y Servidores en la Empresa

A continuación, se van a mencionar todos los equipos y servidores junto con su sistema operativo que van a ser necesarios para la realización efectiva de la red empresarial, especificando por qué se utiliza ese modelo y ese SO y la asignación de los servicios.

### Routers ISP

- **Cisco ASR 1001-X:** Router de Cisco con conexión Ethernet, con 6 puertos y ancho de banda que va desde 2.5G a 20G. Tiene como protocolos de seguridad WPA2-Enterprise, WPA2-PSK, garantizando de esta manera una efectiva entrega de servicios al Firewall.

### Firewall

- **FortiGate 600F:** Es un Firewall NGFW (Firewall de siguiente generación) que provee una protección ante amenazas de 7 Gbps. Tiene 4 puertos de 10G, para poder conectar posteriormente hacia la DMZ y los switches del núcleo. Tiene SD-WAN de forma nativa, permitiendo manejar los enlaces de Internet de forma automática. Se va a encargar de inspeccionar los paquetes entrantes y hacer también la función de router y control de acceso requeridos en el R1.

### DMZ

- **FortiSwitch 148F:** Con la implementación del FortiGate, ambos dispositivos se pueden gestionar mediante FortiLink. Esto hace que el Firewall vea los puertos del switch como interfaces, generando mayor velocidad en bloqueos cuando sea necesario. Empieza con 1Gbps de velocidad, pero se puede actualizar hasta 10Gbps para conectar con el Firewall. 

- **Servidor DNS:** De carácter externo, su SO va a ser **Red Hat Enterprise Linux (RHEL)**, y con servicio **BIND9**, para obtener gran escalabilidad y seguridad con SELinux (Linux con gran seguridad, implementa Control de Acceso Obligatorio), y con BIND se obtiene control sobre zonas y registros. 

- **Servidor Web:** Va a funcionar con **Ubuntu Server 24.04 LTS**, y con servicio **Nginx**, para de esta manera tener seguridad, compatibilidad y escalabilidad con diversos hardwares y softwares. Se puede gestionar de manera remota mediante _SSH_, para así optimizar recursos y administrar el Nginx. Se pueden manejar miles de conexiones con poco uso de la RAM.

- **Proxy Inverso:** Se va a usar **Debian 12** y **Nginx**, para poder obtener un alto rendimiento, seguridad y poco consumo de recursos a la hora de ejecución. Puede soportar de manera nativa SSL o TLS (HTTPS), y muy bueno para redirigir el tráfico a aplicaciones internas, como en el caso de esta red, para ocultar la identidad de los servidores de origen y distribuir el tráfico de la información para prevenir sobrecargas en el sistema.

- **Servidor FTP:** Para el SFTP, se va a utilizar **Ubuntu Server 24.04 LTS** y **OpenSSH** para SFTP, para garantizar seguridad y fiabilidad a la hora de que clientes externos compartan archivos a la empresa. SFTP utiliza SSH para cifrar los datos, garantizando la seguridad en el tráfico y en el servidor. Es fácil configurar SFTP en el servidor con Ubuntu, permitiendo gestionar usuarios y restringir directorios fácilmente.

### Core

- **Fortiswitch 1048E (2):** Deben ser switches multicapa, con alta velocidad y capacidad de conmutar datos. Estos dispositivos tienen puertos de 10G hasta 100G, permitiendo así que el enlace con el Firewall sea de 20G y entre ellos sea de 40G hasta las 100G, según sea necesario. Tienen gran capacidad de switching, por lo que no se van a congestionar los datos aun cuando haya alto tráfico de red. Estos se pueden rutear de manera estática o con OSPF, el cual es un protocolo para enrutar de manera dinámica y rápida.

### Switches de Distribución

- **Fortiswitch 424E:** Es un switch de capa 2 y 3, tiene 24 puertos de Gigabit Ethernet y 4 enlaces ascendentes o _uplinks_ de 10G, permitiendo así que los servidores no se encuentren con cuellos de botella al consultar la información necesaria. Se integra fácilmente con los switches del Core y el Firewall, siendo seguro y escalable también.

### Servidores Internos

- **Servidor Base de Datos:** Se va a utilizar **Ubuntu Server 24.04 LTS** y **PostgreSQL** para gestionar toda la base de datos de la empresa, al ser flexible y robusta a nivel empresarial. Además, es gratuita, de alto rendimiento y fácilmente escalable. 

- **Servidor de Archivos:** Se va a utilizar **Windows Server 2022** y **DFS (Distributed File System) para organizar las carpetas de todos los departamentos de forma organizada y accesible. Se pueden replicar datos en caso de que un disco falle, para que la información sea duradera.

- **Controlador de Dominio:** Se va a utilizar **Windows Server 2022** junto con **AD DS (Active Directory Domain Services)**. Este es el pilar para gestionar los permisos de los 12000 empleados, al permitir manejar de manera centralizada todos los usuarios, los dispositivos y los recursos de la red, habilitando autenticación segura y acceso remoto. Se pueden aplicar **GPOs**, o políticas de grupo, para gestionar de manera adecuada todos los departamentos en la empresa.

- **Servidor Antivirus:** Utilización de **Windows Server 2022** y **Kaspersky Security Center**, para gestionar de manera centralizada la seguridad de las PCs de todos los empleados.

- **Servidor DNS:** De carácter interno, se va a utilizar **Windows Server 2022** junto con AD y **DNS Server**, se va a utilizar para que los empleados puedan acceder a los recursos internos de la empresa de forma sencilla y efectiva.

### Empleados

- **Switches de Acceso:** Se van a utilizar los **FortiSwitch 148F-POE**. El POE (Power over Ethernet) significa que se pueden alimentar varios dispositivos y servicios sin necesidad de enchufar adicionalmente, tales como cámaras de seguridad o puntos de acceso de Wi-Fi. Además, tiene _Port Security_, o seguridad en los puertos, para gestionar las conexiones de dispositivos. Finalmente, tiene _uplinks_ de 10G, para conectarlos a los switches de distribución mediante cables de cobre. Es importante recalcar que en la empresa real, se van a necesitar cientos de ellos para manejar de manera adecuada todo el tráfico de red que van a generar los 12000 empleados proyectados.

- **PCs:** Yendo más allá del hardware de la computadora (marca, modelo, etc.), todos los PCs de los empleados van a tener de SO **Windows 11 Pro**, con varias restricciones (como se ve en el R5), a excepción de los empleados de TI y Ciberseguridad, los cuales van a tener mayores permisos para poder gestionar instalaciones de software y los dispositivos de red en caso de ser necesario. Como principales servicios, se van a tener _Agentes de Dominio_ vinculado al AD que se configuró en los servidores internos, _Endpoint Protection_, que es el Antivirus para los PCs, y protocolos como _RDP_ para el trabajo remoto o _SSH_ para gestionar de forma remota dispositivos.