# Retos y Soluciones

## Introducción

El desarrollo de este proyecto presentó numerosos desafíos técnicos, especialmente en lo relacionado con la conectividad entre máquinas virtuales distribuidas en diferentes PCs físicos y la configuración de servicios que interactúan entre sí. A continuación se documentan los principales retos enfrentados, su causa raíz y la solución aplicada.

## Reto 1 - Hipervísor y Hardware

El proyecto inicialmente se intentó implementar en un único PC con 8 GB de RAM usando VirtualBox. La cantidad de VMs requeridas (pfSense, servidores DMZ, servidores internos, PCs de empleados) superaba los recursos disponibles, generando degradación severa del rendimiento.

Adicionalmente, VirtualBox tiene un límite de 4 adaptadores de red por VM, lo que resultó insuficiente para pfSense que requería 6 interfaces (WAN, DMZ, INTER_SERVERS, VLAN_ING, VLAN_SEC, MANAGEMENT).

### Causa Raíz

Subestimación de los recursos de hardware necesarios para virtualizar una infraestructura empresarial completa. El límite de adaptadores de VirtualBox es una restricción arquitectural de la plataforma.

### Solución Aplicada

Se distribuyó la infraestructura en 2 PCs físicos para balancear la carga de recursos. Se simplificó la arquitectura eliminando zonas no esenciales para el proyecto (MANAGEMENT, subredes TRANSIT) y consolidando servicios donde fue posible. Para pfSense se redujo el número de interfaces necesarias a 4, usando el límite de VirtualBox. En los casos donde se necesitaban más adaptadores o mejor rendimiento se utilizó VMware Workstation como hipervisor alternativo.

## Reto 2 - Conectar VMs en diferentes PCs

Este fue el reto más persistente y complejo del proyecto. Las VMs en diferentes PCs físicos necesitaban comunicarse entre sí para que la infraestructura funcionara como una red unificada. La conectividad dependía del hotspot móvil como medio físico compartido, lo que introdujo múltiples complicaciones.

El primer problema fue que algunos hotspots móviles tienen activado el aislamiento de clientes (client isolation), que impide la comunicación directa entre dispositivos conectados al mismo punto de acceso. Esto se manifestó como pings fallidos entre PCs físicos incluso cuando estaban conectados al mismo hotspot.

El segundo problema fue que las VMs en modo Bridged obtenían IPs del rango del hotspot (172.20.10.x o 192.168.1.x) pero los servidores tenían IPs estáticas del esquema del proyecto (192.168.70.x). Estas son redes completamente diferentes y el hotspot no puede enrutar entre ellas.

El tercer problema fue que las IPs asignadas por el hotspot cambian cada vez que un dispositivo se reconecta, lo que hacía inestables las rutas estáticas configuradas en pfSense.

### Causa Raíz

El hotspot móvil no fue diseñado para soportar infraestructuras de red complejas con múltiples subredes y enrutamiento entre zonas. Es un medio de conectividad básico que no ofrece las garantías de una red LAN empresarial.

### Solución Aplicada

Se experimentaron varias aproximaciones antes de encontrar la solución funcional:

**Primer intento:** configurar ZeroTier como VPN entre PCs. Aunque funcional en teoría, añadía complejidad de configuración y una capa adicional de abstracción que dificultaba el diagnóstico de problemas.

**Segundo intento:** usar rutas estáticas en pfSense apuntando a la IP del hotspot de cada PC. El problema fue que estas IPs cambiaban frecuentemente.

**Solución final:** se configuraron todas las VMs en modo Bridged apuntando al adaptador WiFi del PC anfitrión, y se asignaron IPs estáticas del esquema del proyecto directamente en cada VM. Dado que pfSense también tenía sus interfaces en modo Bridged con las mismas IPs del esquema, podía enrutar el tráfico correctamente entre zonas sin depender de las IPs del hotspot. El hotspot actuó únicamente como medio físico de transporte transparente.

## Reto 3 - Acceder a la interfaz de pfSense

pfSense bloquea por defecto el acceso a su interfaz web (WebConfigurator) desde interfaces OPT. Al intentar acceder desde la VM de Kali (conectada a OPT1) la página no cargaba. Adicionalmente, cada vez que se reiniciaba pfSense o se modificaban reglas, el acceso se perdía y había que recrear las reglas de acceso.

Otro problema relacionado fue que el servicio PHP-FPM (que gestiona la interfaz web) se caía frecuentemente, retornando errores 50x al intentar cargar cualquier página de configuración.

### Causa Raíz

pfSense aplica el principio de mínimo privilegio por defecto, bloqueando el acceso administrativo desde interfaces que no sean la LAN. Los errores 50x de PHP-FPM ocurrían cuando pfSense estaba procesando cambios de configuración intensivos o cuando había conflictos entre servicios.

### Solución Aplicada

Se crearon reglas de acceso desde la shell de pfSense usando el comando easyrule:

`easyrule pass opt1 tcp 192.168.70.2 192.168.70.1 443`

Este comando crea una regla que permite el tráfico HTTPS desde la IP de Kali hacia pfSense. Para los errores de PHP-FPM se utilizó la opción 16 del menú de consola (Restart PHP-FPM) como primera medida, y la opción 5 (Reboot system) cuando el problema persistía.

## Reto 4 - Configurar Squid (Proxy)

La configuración del proxy Squid fue uno de los procesos más complejos del proyecto. Se presentaron múltiples problemas encadenados.

El primer problema fue que SquidGuard bloqueaba todo el tráfico incluyendo sitios permitidos, retornando el error the requested URL could not be retrieved para cualquier URL incluyendo http://example.com/.

El segundo problema fue que Squid no podía descargar las blacklists desde las URLs configuradas, retornando errores 404 o de 
conexión. Varias URLs de blacklists populares habían cambiado o dejado de estar disponibles.

El tercer problema fue que al intentar reiniciar Squid desde la shell, el servicio reportaba fatal: Squid is already running aunque no respondía correctamente. Había múltiples procesos zombie de Squid que impedían el reinicio limpio.

El cuarto problema fue una directiva obsoleta dns_v4_first en el archivo de configuración de Squid que generaba advertencias y afectaba el rendimiento.

El quinto problema fue que la Virtual IP requerida por pfBlockerNG para el DNSBL no podía configurarse correctamente porque VirtualBox no soporta ciertas configuraciones de IPs virtuales.

### Causa Raíz

Squid es un software complejo con múltiples componentes interdependientes. La configuración de SquidGuard requiere que la regla Default access esté en allow para que el tráfico no bloqueado pase normalmente. Las blacklists tienen URLs que cambian con frecuencia. La directiva dns_v4_first fue eliminada en versiones recientes de Squid pero seguía presente en el archivo de configuración generado por pfSense.

### Solución Aplicada
Para el bloqueo total de SquidGuard se identificó que la regla Default access en Common ACL estaba configurada en deny, bloqueando todo el tráfico no explícitamente permitido. Se cambió a allow para permitir el tráfico normal y solo bloquear las categorías específicas configuradas.

Para las blacklists se probaron múltiples URLs hasta que se asignaron unas propias en la interfaz de manera local, entre las que están URLs como `Instagram.com`, `pornhub.com` o `Facebook.com`. Esto, para probar que el proxy sí funcionaba en los PCs de empleados.

## Reto 5 - Conectar entre VirtualBox y VMware en el mismo PC.

Al tener pfSense en VirtualBox y la VM de empleados en VMware en el mismo PC físico, las dos VMs no podían comunicarse aunque ambas estaban configuradas en modo Bridged. La VM de Windows 11 en VMware usaba el adaptador Ethernet físico del PC mientras pfSense en VirtualBox usaba el adaptador WiFi, resultando en que estaban en redes físicas completamente diferentes.

### Causa Raíz

VMware en modo Bridged automático selecciona el adaptador físico de mayor prioridad, que en este caso era el Ethernet. VirtualBox en modo Bridged estaba configurado manualmente para usar el WiFi. Al usar adaptadores físicos diferentes, las VMs quedaban en redes separadas sin posibilidad de comunicación directa.

### Solución Aplicada

Se accedió al Virtual Network Editor de VMware (Edit → Virtual Network Editor) y se cambió el adaptador Bridged para que apuntara específicamente al adaptador WiFi en lugar del automático. Con ambos hipervisores usando el mismo adaptador físico (WiFi) como puente, las VMs pudieron comunicarse correctamente a través del hotspot.

## Reto 6 - Configuración del Server Archivos

Aunque la carpeta SoftwareAutorizado se configuró correctamente en la interfaz gráfica de Windows Server, los equipos cliente retornaban el `error system error 67: network name cannot be found` al intentar acceder mediante el comando net use.

Adicionalmente, el comando `net view \192.168.70.7` retornaba there are no entries in the list, indicando que el servidor no estaba publicando ningún recurso compartido visible.

### Causa Raíz

La configuración de carpetas compartidas mediante la interfaz gráfica (Advanced Sharing) no siempre activa correctamente el servicio de compartición en Windows Server cuando se hace desde una cuenta con permisos insuficientes. El firewall de Windows Server bloqueaba el tráfico SMB entrante ya que la regla Compartir archivos e impresoras no estaba habilitada.

### Solución Aplicada

Se creó el recurso compartido directamente desde CMD como administrador del dominio usando el comando:

`net share SoftwareAutorizado=C:\SoftwareAutorizado /grant:GRP_Soporte,READ`

Se habilitó explícitamente la regla de firewall para SMB:

`netsh advfirewall firewall set rule group="Compartir archivos e impresoras" new enable=yes`

Se verificó la visibilidad del recurso con net share y net view antes de probar el acceso desde los equipos cliente.

## Reto 7 - Firewall de Windows bloqueando conectividad

En múltiples ocasiones el firewall local de Windows (tanto en Windows Server como en Windows 11) bloqueaba el tráfico legítimo de la red, generando falsos problemas de conectividad. Esto ocurrió especialmente con:

- Ping bloqueado desde pfSense hacia servidores Windows
- Acceso SMB bloqueado hacia el servidor de archivos
- RDP bloqueado hacia el Controlador de Dominio

Esto dificultaba el diagnóstico ya que los síntomas eran idénticos a un problema de routing o reglas de pfSense.

### Causa Raíz

Windows tiene un firewall local activo por defecto que bloquea la mayoría del tráfico entrante. En un ambiente de prueba virtualizado con IPs del esquema propio (192.168.70.x), Windows no reconoce automáticamente estas redes como confiables y aplica el perfil de red pública que es el más restrictivo.

### Solución Aplicada

Se desactivó temporalmente el firewall de Windows en los servidores para verificar conectividad durante la fase de diagnóstico:

`netsh advfirewall set allprofiles state off`

Una vez identificados los puertos necesarios se habilitaron reglas específicas en lugar de dejar el firewall completamente desactivado. Para el ping se habilitó la regla ICMP, para SMB se habilitó Compartir archivos e impresoras, y para RDP se verificó que la regla correspondiente estuviera activa.

---

Hubo muchos más retos a lo largo del camino de la virtualización de esta red, pero estos fueron los más memorables y persistentes a lo largo de la ejecución.