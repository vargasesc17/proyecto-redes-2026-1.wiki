# Conclusiones

## Sobre el Diseño de la Red

El diseño de la infraestructura de red para SurConnect IT Solutions demostró que la segmentación en zonas de seguridad diferenciadas es fundamental para proteger los activos de una organización. La separación en DMZ, Servidores Internos y LAN de empleados, con pfSense como único punto de control entre ellas, permitió implementar el principio de mínimo privilegio de forma efectiva: cada zona tiene acceso únicamente a los recursos estrictamente necesarios para su función.

La aplicación de VLSM para el diseño del esquema de direccionamiento demostró ser la técnica más eficiente para asignar bloques de IPs proporcionales a la cantidad de hosts de cada zona, evitando el desperdicio de direcciones y garantizando escalabilidad para el crecimiento proyectado del 30% en empleados.

## Sobre la Implementación

La implementación en un entorno virtualizado distribuido en múltiples PCs físicos conectados por hotspot móvil demostró que es posible replicar una infraestructura empresarial real con recursos de hardware limitados, aunque con restricciones importantes. Las principales limitaciones del entorno virtualizado respecto a un ambiente de producción real fueron la dependencia del hotspot como medio físico, el límite de adaptadores de red por VM en VirtualBox, y la competencia por recursos RAM entre VMs en el mismo PC anfitrión.

La distribución de roles entre VirtualBox y VMware Workstation según las necesidades específicas de cada VM demostró que en proyectos de esta naturaleza es válido y en ocasiones necesario combinar diferentes herramientas de virtualización para superar las limitaciones individuales de cada una.

## Sobre pfSense

pfSense demostró ser una solución robusta y completa para la gestión del perímetro de red empresarial. Su capacidad de actuar simultáneamente como firewall con inspección de estado, router con enrutamiento entre múltiples interfaces, servidor DHCP, servidor DNS y plataforma para servicios adicionales como Squid y SquidGuard lo convierte en una herramienta altamente versátil para entornos con recursos limitados. La interfaz web WebConfigurator facilita la gestión centralizada de todos estos servicios desde un único panel.

## Sobre Active Directory y Políticas de Grupo

La implementación de Active Directory Domain Services demostró ser la solución más adecuada para la gestión centralizada de autenticación y políticas en entornos Windows. Las GPOs permitieron aplicar políticas diferenciadas por rol de forma automática y transparente para el usuario, sin requerir configuración manual en cada equipo. La integración entre Active Directory, el Servidor de Archivos y los equipos cliente Windows 11 funcionó de forma nativa y consistente.

## Sobre el Proxy y Filtrado de Contenido

La implementación de Squid con SquidGuard demostró que el filtrado de contenido web por categorías requiere una solución de proxy en la capa de aplicación, ya que un firewall de paquetes operando en capas 3 y 4 no tiene capacidad para inspeccionar el contenido de las solicitudes HTTP ni clasificarlas por categorías. La distribución del proxy mediante GPO garantizó que todos los equipos cliente usaran el proxy sin posibilidad de eludirlo mediante configuración manual.

## Sobre los Requerimientos del Proyecto

Todos los requerimientos del Gerente de TI fueron implementados y verificados:

- R1: la red quedó segmentada en DMZ, Servidores Internos y LAN de empleados con pfSense controlando todo el tráfico entre zonas.
- R2: pfSense permite únicamente SSH y RDP para administración remota, bloqueando explícitamente TeamViewer, AnyDesk y Telnet.
- R3: Squid y SquidGuard filtran el contenido web por categorías, bloqueando contenido adulto, apuestas y drogas desde los equipos de empleados.
- R4: cada servidor tiene el sistema operativo más adecuado para su función, justificado técnicamente en la documentación.
- R5: Active Directory aplica políticas diferenciadas por rol, verificadas con usuarios de perfil normal y de soporte técnico.
- R6: el Servidor de Archivos restringe el acceso a la carpeta SoftwareAutorizado únicamente al grupo GRP_Soporte mediante permisos SMB y NTFS integrados con Active Directory.
- R7: el portal corporativo [www.mackbecav.net](http://www.mackbecav.net/) está disponible con HTTPS desde los equipos de la LAN, con resolución DNS gestionada internamente.

## Sobre el Trabajo en Equipo
El proyecto demostró la importancia de la coordinación entre los integrantes del equipo, especialmente en la fase de implementación donde cada PC físico alojaba componentes interdependientes. La distribución clara de responsabilidades y la documentación continua del proceso facilitaron la integración de los componentes desarrollados por cada integrante.

# Recomendaciones

Para un Ambiente de Producción Real

1. **Reemplazar el hotspot móvil por una red LAN física**
El hotspot móvil utilizado en este proyecto introduce latencia variable, posible aislamiento de clientes y dependencia de la cobertura del operador móvil. En producción se debe usar una red LAN cableada con switches gestionables que soporten VLANs 802.1Q, garantizando baja latencia, alta disponibilidad y segmentación de tráfico confiable.

2. **Implementar redundancia en el firewall**
pfSense soporta configuraciones de alta disponibilidad mediante CARP (Common Address Redundancy Protocol) con dos nodos en modo activo-pasivo. Si el firewall principal falla, el secundario asume automáticamente todas las funciones sin interrupción del servicio. Esto es crítico para una empresa del tamaño de SurConnect IT Solutions.

3. **Reemplazar los certificados SSL autofirmados**
Los certificados autofirmados generan advertencias de seguridad en los navegadores y no son apropiados para un ambiente de producción. Se recomienda usar certificados firmados por una Autoridad Certificadora reconocida. Para el portal corporativo interno se puede usar una CA interna con Windows Certificate Authority integrada en Active Directory, y para servicios externos se puede usar Let's Encrypt que ofrece certificados gratuitos con renovación automática.

4. **Implementar DNS con alta disponibilidad**
El servidor DNS es un punto único de fallo en la arquitectura actual. Se recomienda implementar al menos dos servidores DNS (primario y secundario) con replicación automática de zonas mediante transferencias de zona AXFR. Adicionalmente implementar DNS Split-Horizon con un servidor DNS externo en la DMZ para consultas de Internet y un servidor DNS interno para la red corporativa, de modo que el servidor externo no tenga visibilidad de la topología interna.

5. **Implementar IDS/IPS con Suricata**
pfSense incluye soporte para Suricata como sistema de detección y prevención de intrusiones. En producción se recomienda habilitarlo en la interfaz WAN para detectar y bloquear ataques conocidos como escaneos de puertos, intentos de explotación de vulnerabilidades y tráfico de malware. Las reglas de Suricata se actualizan automáticamente desde fuentes como Emerging Threats.

6. **Configurar respaldos automáticos**
Se recomienda configurar respaldos automáticos diarios de la configuración de pfSense hacia un servidor externo mediante SFTP o hacia la nube. Para los servidores Windows se recomienda Windows Server Backup con copias de seguridad programadas del estado del sistema y Active Directory. Para los servidores Linux se recomienda rsync o Bacula para respaldos incrementales de los datos críticos.

7. **Implementar monitoreo centralizado**
Se recomienda implementar una solución de monitoreo centralizado como Zabbix o Grafana con Prometheus para supervisar el estado de todos los dispositivos y servicios de la red en tiempo real. Esto permite detectar problemas antes de que afecten a los usuarios y generar reportes de disponibilidad y rendimiento.

8. **Fortalecer las políticas de contraseñas**
Aunque se implementó una longitud mínima de 10 caracteres con complejidad requerida, en producción se recomienda complementar con autenticación multifactor (MFA) para accesos privilegiados como administradores de dominio y acceso a la interfaz de pfSense. Windows Server 2022 soporta MFA mediante Azure AD o soluciones de terceros como Duo Security.

9. **Segmentar aún más la red de empleados**
Para una empresa de 9.000 empleados con operaciones en toda Sudamérica se recomienda implementar las 5 VLANs de empleados completamente (Ingeniería, Operaciones, Corporativo, TI/Seguridad, I+D) con switches gestionables que soporten 802.1Q en cada piso o área de oficinas. Esto reduce el dominio de broadcast y mejora el rendimiento de la red.

10. **Implementar NAC (Network Access Control)**
Se recomienda implementar una solución de control de acceso a la red que verifique que los equipos que intentan conectarse cumplen con los requisitos mínimos de seguridad (sistema operativo actualizado, antivirus activo, cifrado de disco habilitado) antes de permitirles acceso a la red corporativa. pfSense soporta integración con FreeRADIUS para este propósito.

# Contribuciones y Aportes de los Miembros del Equipo

## Karol Esquivel

Se encargó de la búsqueda de información para realizar la topología y la virtualización de las máquinas en las computadoras, así como alternativas de Hipervísores y sistemas operativos. Fue fundamental para la realización del esquema de direcciónes IP de la red, la cual fue crucial para posteriormente aplicarlas en el proyecto.

## Miguel Coronado

Se encargó, en el aspecto de la virtualización, de montar las máquinas virtuales concernientes a la zona de Servidores Internos, las cuales son el Controlador de Dominio y el Servidor de Archivos. Vale aclarar que también realizó y aplicó todos los GPOs, requerimientos y demás procesos que estos sistemas requerían para su correcto funcionamiento.

## Carlos Vargas

Se encargó de montar las máquinas virtuales de la DMZ, el pfSense y el PC de los empleados, desde su configuración, establecimiento de reglas y conexiones entre estas máquinas. También fue activo en la realización de la topología, así como de la asignación de sistemas operativos y servidores para cada dispositivo de la red.

Es importante aclarar que todos fuimos parte activa a la hora de conectar las máquinas e ir superando errores que surgían en el camino, ninguno se 'recostó' sobre los demás, sino que fue apoyo colaborativo toda esta última semana.

