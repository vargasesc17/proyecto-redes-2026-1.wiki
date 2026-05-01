# 💻 Esquema de Direccionamiento IP

Con base en el **VLSM** (Variable Length Subnet Masking), se planteó un esquema de direccionamiento IP para todos los dispositivos de la empresa, desde los computadores de los empleados hasta los servidores internos de la corporación. 

Se hizo de esta manera para garantizar trazabilidad y orden en el flujo de los datos, además de permitir plantear VLANs de forma organizada cuando fuese necesario.

Es importante tener en cuenta el crecimiento proyectado que iba a tener la empresa al cabo de 5 años, ya que se especificó que crecería hasta en un 30%. Es por eso que no se tomaron en cuenta los 9000 empleados inicialmente propuestos, sino aproximadamente 12000. Así se dividió la empresa:

Sección | Número actual de empleados | % Empleados | Empleados con 30% de crecimiento
| :--- | :--- | :--- | :--- |
| Ingeniería y Producto (ING) | 4050 | 45% | 5400 |
| Operaciones de Ventas (OPS) | 2250 | 25% | 3000 |
| Administración, Finanzas, RRHH (CORPS) | 1350 | 15% | 1800 |
| TI y Ciberseguridad (SEC) | 900 | 10% | 1200 |
| Innovación e Investigación (RD) | 450 | 5% | 600 |

De esta manera, se garantiza que todas las zonas crezcan de manera proporcional y atendiendo a las necesidades de la empresa.

## Tabla de Direccionamiento IP

En las instrucciones del proyecto, se planteó la siguiente pregunta:

> _¿Cuántos hosts requiere cada zona considerando el crecimiento proyectado del 30 %? ¿Qué prefijo de subred es el más eficiente para cada zona?_

Teniendo en cuenta la división de los empleados, los servidores y dispositivos internos de la red, se planteó el siguiente esquema:

 Zona | Dirección de red | Prefijo | Hosts libres | Rango de IPs usable | Gateway | Broadcast |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| VLAN_ING | 192.168.10.0 | /19 | 8190 | 192.168.10.2 - 192.168.31.254 | 192.168.10.1 | 192.168.31.255 |
| VLAN_OPS | 192.168.32.0 | /20 | 4094 | 192.168.32.2 - 192.168.47.254 | 192.168.32.1 | 192.168.47.255 |
| VLAN_CORPS | 192.168.48.0 | /21 | 2046 | 192.168.48.2 - 192.168.55.254 | 192.168.48.1 | 192.168.55.255 |
| VLAN_SEC | 192.168.56.0 | /21 | 2046 | 192.168.56.2 - 192.168.63.254 | 192.168.56.1 | 192.168.63.255 |
| VLAN_RD | 192.168.64.0 | /22 | 1022 | 192.168.64.2 - 192.168.67.254 | 192.168.64.1 | 192.168.67.255 |
| MANAGEMENT | 192.168.68.0 | /23 | 510 | 192.168.68.2 - 192.168.69.254 | 192.168.68.1 | 192.168.69.255 |
| INTER_SERVERS | 192.168.70.0 | /27 | 30 | 192.168.70.2 - 192.168.70.30 | 192.168.70.1 | 192.168.70.31 |
| DMZ_PUBLIC | 192.168.70.32 | /29 | 6 | 192.168.70.34 - 192.168.70.38 | 192.168.70.33 | 192.168.70.39 |
| TRANSIT_0 | 192.168.70.40 | /30 | 2 | 192.168.70.41 - 192.168.70.42 | 192.168.70.41 | 192.168.70.43 |
| TRANSIT_1 | 192.168.70.44 | /30 | 2 | 192.168.70.45 - 192.168.70.46 | 192.168.70.45 | 192.168.70.47 |
| TRANSIT_2 | 192.168.70.48 | /30 | 2 | 192.168.70.49 - 192.168.70.50 | 192.168.70.49 | 192.168.70.51 |


## Descripción de la segmentación

### 1.  **Zona LAN de Empleados:** Es la zona más grande de toda la red, ya que alberga los posibles 12000 empleados que la empresa tendrá algún día. Para facilitar el manejo del tráfico, se dividió en 5 VLANs principales.
  - _VLAN_ING:_ Es la subred más grande de toda la empresa, constituyendo casi la mitad de todos los empleados.
  - _VLAN_OPS:_ Sección importante que garantiza que la empresa siga creciendo en ventas y demás. Con mayor flujo a DMZ e Internet.
  - _VLAN_CORPS:_ Subred donde se manejan los empleados de Administración, Finanzas y Recursos Humanos.
  - _VLAN_SEC:_ Sección importante en la empresa, va a estar monitoreando constantemente el estado de la red. Aquí también se incluye el grupo de soporte técnico.
  - _VLAN_RD:_ Subred que garantiza que la empresa se empape de nuevas tecnologías sin afectar a la red principal.

Ahora, es importante recalcar que estas subredes son demasiado grandes, por lo que para un caso real probablemente también sea necesario hacer un subnetting de cada departamento, especialmente los de Ingeniería, Operaciones y Administración y Finanzas. Pero para efectos de este proyecto, se deja así. 

### 2. **Management**: Es una subred importante ya que va a ser mediante la cual se puedan monitorear los switches, routers y servidores en caso de que la red general esté fallando por problemas técnicos. A esta subred se le van a asignar las IPS a cada switch (distribución, core, acceso), al Firewall, al router ISP e interfaces de los servidores. Exclusiva para administradores.

### 3. **Servidores Internos**: O como se ve en la tabla, _INTER_SERVERS_, es la subred mediante la cual se le van a asignar IPs a cada servidor en el ecosistema de la red interna, a los que no se les puede acceder mediante Internet.

### 4. **DMZ**: Subred especial que va a definir las IPs para los servidores de la empresa que van a estar expuestos al Internet.

### 5. **Transit**: Estas tres subredes son de tránsito, es decir, subredes pequeñas para unir los 2 switches de capa 3 y el Firewall.
  - _TRANSIT_0:_ Conecta al Firewall con el Core Switch 1.
  - _TRANSIT_1:_ Conecta al Firewall con el Core Switch 2.
  - _TRANSIT_2:_ Conecta los dos switches entre sí.


 



