## Entorno de virtualización

Para la implementación del firewall se utilizó VirtualBox como hipervisor principal. La elección de VirtualBox se justifica por ser una herramienta gratuita, multiplataforma y con soporte adecuado para sistemas operativos BSD, sobre el cual corre pfSense (FreeBSD).

## Especificaciones de la Máquina Virtual

- Nombre: pfSense-Firewall
- Tipo: BSD / FreeBSD 64-bit
- RAM: 2048 MB
- Disco duro: 16 GB (almacenamiento dinámico)
- Procesador: 1 CPU, 2 cores
- Adaptadores de red: 4

## Configuración de Adaptadores de Red
Dado que pfSense actúa como único punto de control entre todas las zonas de la red, requiere múltiples interfaces de red. Se configuraron 4 adaptadores:

| Adaptador | Modo | Zona | IP Asignada |
| :--- | :--- | :--- | :--- |
| **Adaptador 1 (em0)** | NAT | WAN (Internet) | DHCP automático |
| **Adaptador 2 (em1)** | Red Interna (`dmz`) | DMZ_PUBLIC | `192.168.70.33/29` |
| **Adaptador 3 (em2)** | Bridged (WiFi) | INTER_SERVERS | `192.168.70.1/27` |
| **Adaptador 4 (em3)** | Bridged (WiFi) | VLAN_ING (Empleados) | `192.168.10.1/19` |

El Adaptador 1 en modo NAT permite que pfSense tenga salida a Internet a través del PC anfitrión. Los adaptadores 2 en Red Interna conectan las VMs del mismo PC físico. Los adaptadores 3 y 4 en modo Bridged permiten la comunicación con VMs y PCs físicos en otros equipos a través del hotspot móvil.

## Instalación de pfSense
Se utilizó **pfSense CE (Community Edition) versión 2.8.1**, descargada desde el sitio oficial de Netgate en formato ISO.

El proceso de instalación fue el siguiente:
1. Se montó la ISO en el lector óptico virtual de la VM.
2. Al arrancar, el instalador de Netgate solicitó seleccionar la interfaz WAN; se seleccionó `em0`.
3. Se seleccionó la opción **Install pfSense**.
4. Se eligió el esquema de particionamiento **Auto (UFS)**.
5. La instalación se completó y se reinició la VM.
6. Se desmontó la ISO para evitar que volviera a arrancar desde ella.

## Configuración inicial desde la Consola

Al arrancar pfSense por primera vez, se accede a un menú de texto con opciones numeradas. Desde este menú se realizaron las siguientes configuraciones:

### Asignación de Interfaces (Opción 1)

Se asignaron las interfaces físicas a cada zona:

- WAN: em0
- LAN: em1 (DMZ)
- OPT1: em2 (INTER_SERVERS)
- OPT2: em3 (VLAN_ING)

No se configuraron VLANs en este paso.

### Asignación de IPs (Opción 2)

Se asignaron las IPs estáticas a cada interfaz según el esquema de direccionamiento:

- em0 (WAN): DHCP, obtiene IP automáticamente del NAT de VirtualBox
- em1 (LAN/DMZ): 192.168.70.33, prefijo /29, sin DHCP
- em2 (OPT1/INTER_SERVERS): 192.168.70.1, prefijo /27, sin DHCP
- em3 (OPT2/VLAN_ING): 192.168.10.1, prefijo /19, sin DHCP

En todas las interfaces LAN se respondió no a la configuración de servidor DHCP y no a la configuración de IPv6, ya que las IPs son estáticas y el proyecto no requiere IPv6.

## Acceso a la interfaz web

Para administrar pfSense mediante su interfaz web (WebConfigurator), se utilizó una VM de Kali Linux conectada a la red interna dmz con IP 192.168.70.2/27.

Dado que pfSense bloquea por defecto el acceso a la interfaz web desde interfaces OPT, fue necesario crear una regla de acceso temporal desde la shell de pfSense (Opción 8 del menú):

`easyrule pass opt1 tcp 192.168.70.2 192.168.70.1 443`

La interfaz web se accede mediante:

https://192.168.70.1/

Credenciales por defecto:

Usuario: admin
Contraseña: pfsense (modificada durante la configuración inicial)

## Configuración de Interfaces en la Interfaz Web

Desde Interfaces se renombraron y habilitaron cada una:

- LAN renombrada a DMZ con IP 192.168.70.33/29
- OPT1 renombrada a INTER_SERVERS con IP 192.168.70.1/27
- OPT2 renombrada a VLAN_ING con IP 192.168.10.1/19

Cada interfaz se habilitó marcando la casilla Enable y se aplicaron los cambios con Apply Changes.

## Verificación de continuidad

Desde la Opción 7 (Ping) del menú de consola de pfSense se verificó conectividad con:

- 8.8.8.8: confirmó salida a Internet por la WAN
- 192.168.70.35: confirmó conectividad con el Servidor DNS de la DMZ
- 192.168.70.37: confirmó conectividad con el Servidor Web de la DMZ
- 192.168.70.8: confirmó conectividad con el Controlador de Dominio

Todos los ping respondieron correctamente, confirmando que pfSense tiene visibilidad de todas las zonas de la red.