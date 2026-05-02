# 🗺️ Topología de Red

Para la topología de red, se utilizó el Modelo Jerárquico de 3 capas de Cisco, el cual permite crear una infraestructura escalable y eficiente, como lo necesita la empresa. Estas son las 3 capas:

- **Capa de núcleo**: Es la capa principal, la cual consta de 2 switches de capa 3 de alta velocidad para interconectar todas las zonas de la empresa.
- **Capa de distribución**: Consta de switches de capa 2, que funcionan según el área a la cual fueron asignados, ya sea a los servidores internos de la empresa o la zona de empleados. Garantizan que el flujo de información se haga de manera eficaz y controlada. Deben ir conectados a ambos switches del núcleo.
- **Capa de acceso**: Representa los dispositivos que van a utilizar los empleados de la empresa.

A continuación, se van a presentar las zonas más importantes de la red.

## 📸 Imagen de la topología
<img width="700" alt="topologia-mejor" src="https://github.com/user-attachments/assets/ff6485aa-c5b0-4d0e-837a-26b67fc7a7af" />


Realizado en draw.io


***

## Descripción de la topología

La red ha sido diseñada bajo el modelo jerárquico de tres capas (Núcleo, Distribución y Acceso), garantizando escalabilidad para 12,000 usuarios y alta disponibilidad en todos sus puntos críticos.

### 1. Perímetro y Seguridad

- **Next-Generation Firewall (NGFW):** Es el dispositivo de control de acceso de la red, verificando y gestionando el tráfico entre la DMZ, la LAN de empleados y los servidores internos. Además, también va a controlar el flujo de los datos que llegan y se van al Internet desde los routers ISP. El Firewall va a permitir que los usuarios de la LAN naveguen por Internet, pero de una manera segura y controlada, bloqueando sitios web que puedan vulnerar la seguridad de la red.

- **Zona Desmilitarizada (DMZ):** Es la subred que actúa como una capa de seguridad para la red de los empleados y los servidores internos de la empresa. En esta zona la empresa va a poder acceder a redes no confiables, como el Internet, pero con riesgo controlado y sin exponer los datos sensibles y confidenciales. De esta manera, si un atacante intenta acceder a datos corporativos de la empresa, el Firewall va a separar de manera lógica la red interna de la empresa con la DMZ, la cual va a estar expuesta al Internet. En esta zona van a habitar el **servidor web, el del DNS, el de archivos (FTP) y el proxy inverso**. Mediante ellos la empresa va a poder tener servicios públicos accesibles para los clientes desde Internet, pero sin vulnerar la red interna de toda la empresa.

### 2. Núcleo de la Red (Core)

- Se compone de dos switches de capa 3 interconectados, para garantizar alta disponibilidad y velocidad a la hora del enrutamiento. A través de ellos se va a dar el flujo de tráfico hacia la LAN de empleados y los servidores internos de la empresa. Si uno falla o necesita actualización, el otro puede actuar como respaldo sin tener que interrumpir el servicio.

### 3. Capa de Distribución y Servidores Internos

- **Distribución:** Los switches de distribución que están de color negro se encargan de segmentar la red y aplican las políticas de red, Mediante listas de acceso y otros filtros que se van a implementar.

- **Zona de los Servidores Internos de la Empresa**: Proveen servicios importantes de la infraestructura. Esta zona de la red no puede ser accesible desde Internet por cuestiones de seguridad. 
  - _Servidor de Base de Datos_, almacena datos de la empresa.
  - _Controlador de Dominio_, mediante el cual se van a manejar los permisos de los empleados de acuerdo a sus roles. 
  - _Servidor Antivirus_, provee seguridad a la red interna.
  - _Servidor DNS interno_ de la empresa, el cual va a conocer las IPs de los empleados dentro de la empresa.
  - _Servidor de Archivos_, almacenamiento de archivos. 

### 4. Capa de Acceso

La **Zona de Empleados** está compuesta por los dispositivos de los empleados a los cuales va a llegar la información del tráfico de datos, la cual está segmentada mediante VLSM para garantizar mayor orden en el manejo de los posibles 12000 empleados que la empresa va a tener. Se dividió mediante VLANs, cada una con su propia función dentro de la empresa. Es aquí donde se van a aplicar las políticas de red, en cuanto a temas como el acceso a Internet y permisos dentro del dispositivo, dependiendo del rol que el usuario tenga.

## Tipos de Conexiones

- **Cable de Cobre Categoría 6a:** Utilizado para conectar tres zonas de la red.
  - Switch DMZ a los servidores de la DMZ.
  - Switches de distribución de la zona de empleados a los PCs de los empleados.
  - Firewall con el router ISP.

- **Fibra Óptica:** Para garantizar mayor velocidad y rendimiento en la conexión.
  - Interconexión entre los 2 switches del núcleo.
  - Switches de distribución a los servidores internos de la empresa.
  - Switches del núcleo con el Firewall.

