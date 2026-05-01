# 💻 Esquema de Direccionamiento IP

Con base en el **VLSM** (Variable Length Subnet Masking), se planteó un esquema de direccionamiento IP para todos los dispositivos de la empresa, desde los computadores de los empleados hasta los servidores internos de la corporación. 

Se hizo de esta manera para garantizar trazabilidad y orden en el flujo de los datos, además de permitir plantear VLANs de forma organizada cuando fuese necesario.

## Tabla de Direccionamiento IP

 Zona | Dirección de red | Prefijo | Hosts libres | Rango de IPs usable | Gateway | Broadcast |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *VLAN_ING* | 192.168.10.0 | /19 | 8192 | 192.168.10.2 - 192.168.31.254 | 192.168.10.1 | 192.168.31.255 |
| *VLAN_OPS* | 192.168.32.0 | /20 | 4096 | 192.168.32.2 - 192.168.47.254 | 192.168.32.1 | 192.168.47.255 |
| *VLAN_CORPS* | 192.168.48.0 | /21 | 2048 | 192.168.48.2 - 192.168.55.254 | 192.168.48.1 | 192.168.55.255 |
| *VLAN_SEC* | 192.168.56.0 | /21 | 2048 | 192.168.56.2 - 192.168.63.254 | 192.168.56.1 | 192.168.63.255 |
| *VLAN_RD* | 192.168.63.0 | /22 | 1024 | 192.168.63.2 - 192.168.66.254 | 192.168.63.1 | 192.168.66.255 |
| *MANAGEMENT* | 192.168.67.0 | /23 | 512 | 192.168.67.2 - 192.168.68.254 | 192.168.67.1 | 192.168.68.255 |
| *INTER_SERVERS* | 192.168.69.0 | /27 | 32 | 192.168.69.2 - 192.168.69.31 | 192.168.69.1 | 192.168.69.32 |
| *DMZ_PUBLIC* | 192.168.69.33 | /29 | 7 | 192.168.69.35 - 192.168.69.39 | 192.168.69.34 | 192.168.69.40 |
| *TRANSIT_1* | 192.168.69.41 | /29 | 7 | 192.168.69.43 - 192.168.69.47 | 192.168.69.42 | 192.168.69.48 |
| *TRANSIT_2* | 192.168.69.49 | /29 | 7 | 192.168.69.51 - 192.168.69.55 | 192.168.69.50 | 192.168.69.56 |

