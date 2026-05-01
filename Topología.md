# 🗺️ Topología de Red

Para la topología de red, se utilizó el Modelo Jerárquico de 3 capas de Cisco, el cual permite crear una infraestructura escalable y eficiente, como lo necesita la empresa. Estas son las 3 capas:

- **Capa de núcleo**: Es la capa principal, la cual consta de 2 switches de capa 3 de alta velocidad para interconectar todas las zonas de la empresa.
- **Capa de distribución**: Consta de switches de capa 2, que funcionan según el área a la cual fueron asignados, ya sea a los servidores internos de la empresa o la zona de empleados. Garantizan que el flujo de información se haga de manera eficaz y controlada. Deben ir conectados a ambos switches del núcleo.
- **Capa de acceso**: Representa los dispositivos que van a utilizar los empleados de la empresa.

A continuación, se van a presentar las zonas más importantes de la red.

## 📸 Imagen de la topología
<img width="650" alt="topologia-mejor" src="https://github.com/user-attachments/assets/c58a3c64-360c-4162-b5c8-b5a42f4ed5f8" />

Como se puede ver en la imagen, se utilizaron dos switches de capa 3 e interconectados entre ellos a modo del **núcleo** de la red; por estos dos dispositivos va a pasar todo el tráfico de red y, en caso de que alguno tenga un mal funcionamiento, el otro va a actuar a modo de respaldo.

El Firewall va a ser el dispositivo de control de acceso de la red, verificando y gestionando el tráfico entre la DMZ, la LAN de empleados y los servidores internos. Además, también va a controlar el flujo de los datos que llegan y se van al Internet desde los routers ISP. El Firewall va a permitir que los usuarios de la LAN naveguen por Internet, pero de una manera segura y controlada, bloqueando sitios web que puedan vulnerar la seguridad de la red.

La sección de DMZ, la **Zona Desmilitarizada**, es la subred que actúa como una capa de seguridad para la red de los empleados y los servidores internos de la empresa. En esta zona la empresa va a poder acceder a redes no confiables, como el Internet, pero con riesgo controlado y sin exponer los datos sensibles y confidenciales. De esta manera, si un atacante intenta acceder a datos corporativos de la empresa, el Firewall va a separar de manera lógica la red interna de la empresa con la DMZ, la cual va a estar expuesta al Internet.

En esta zona van a habitar el servidor web, el del DNS y el proxy invertido. Mediante ellos la empresa va a poder tener servicios públicos accesibles para los clientes desde Internet, pero sin vulnerar la red interna de toda la empresa.

Ahora, los switches que están de color negro son diferentes a los demás, ya que hacen parte de la **Capa de Distribución** del modelo jerárquico. Mediante listas de acceso y otros filtros que se van a implementar, se va a definir y limitar el flujo de tráfico de datos con las políticas de red establecidas.

Pasando a la **Zona de los Servidores Internos de la Empresa**, se va a componer del servidor de Base de Datos, el Controlador de Dominio (mediante el cual se van a manejar los permisos de los empleados de acuerdo a sus roles), el Servidor Antivirus, el Servidor DNS interno de la empresa, el cual va a conocer las IPs de los empleados dentro de la empresa, y el Servidor de Archivos. Esta zona de la red no puede ser accesible desde Internet por cuestiones de seguridad. 

Finalmente, la **Zona de Empleados** es parte de la **Capa de Acceso** del modelo, está compuesta por los dispositivos de los empleados a los cuales va a llegar la información del tráfico de datos, la cual está segmentada mediante VLSM para garantizar mayor orden en el manejo de los posibles 12000 empleados que la empresa va a tener. Se dividió mediante VLANs, cada una con su propia función dentro de la empresa. Es aquí donde se van a aplicar las políticas de red, en cuanto a temas como el acceso a Internet y permisos dentro del dispositivo, dependiendo del rol que el usuario tenga.


