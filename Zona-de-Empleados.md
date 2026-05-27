# Descripción General
La zona de empleados representa los equipos de trabajo del personal de SurConnect IT Solutions. Para efectos de este proyecto se implementó un PC físico con Windows 11 Pro como equipo cliente, el cual se unió al dominio _surconnect.local_ para demostrar el funcionamiento de las políticas de acceso por rol (R5) y el acceso a los recursos de la red empresarial.

Dado que el proyecto requiere demostrar dos perfiles de usuario (empleado normal y empleado TI/Soporte), se utilizó un único equipo físico con múltiples cuentas de usuario del dominio, lo cual es una práctica válida en entornos empresariales reales donde el perfil del usuario define los permisos independientemente del equipo desde el que inicie sesión.

## Especificaciones del Equipo del Cliente

- Tipo: Máquina Virtual
- Sistema Operativo: Windows 11 Home (luego cambiado a Pro)
- RAM: 8 GB
- Adaptador de red: WiFi
- IP: 192.168.10.2/19
- Gateway: 192.168.10.1 (pfSense — interfaz VLAN_ING)
- DNS: 192.168.70.8 (Controlador de Dominio)
- DNS alternativo: 8.8.8.8

### Justificación del Sistema Operativo

Se eligió Windows 11 Pro porque es el sistema operativo estándar para equipos cliente en entornos empresariales Windows. Permite unirse a dominios Active Directory, aplicar GPOs y usar RDP para administración remota, cumpliendo con todos los requerimientos del proyecto.

### Configuración de Red

Se asignó una IP estática en el adaptador WiFi desde Panel de Control → Centro de redes y recursos compartidos → Cambiar configuración del adaptador → WiFi → Propiedades → IPv4:

- IP: 192.168.10.2
- Máscara: 255.255.224.0
- Gateway: 192.168.10.1
- DNS preferido: 192.168.70.8
- DNS alternativo: 8.8.8.8

Con esta configuración el equipo usa pfSense como gateway para salir a Internet y al Controlador de Dominio como servidor DNS para resolver nombres internos.

### Unión al Dominio

Para unir el equipo al dominio surconnect.local se siguieron estos pasos:

1. Panel de Control → Sistema → Configuración avanzada del sistema → Nombre de equipo → Cambiar
2. Seleccionar Dominio y escribir surconnect.local
3. Ingresar credenciales del administrador del dominio
4. Reiniciar el equipo

Tras el reinicio el equipo quedó registrado en Active Directory y disponible para aplicar las GPOs configuradas en el Controlador de Dominio.

### Configuración del Proxy

Para que el tráfico web del equipo pase por Squid (instalado en pfSense) y sea filtrado por SquidGuard, se configuró el proxy mediante una GPO desde el Controlador de Dominio:
User Configuration → Preferences → Control Panel Settings → Internet Settings → Internet Explorer 10 → Connections → LAN Settings:

- Use a proxy server for your LAN: activado
- Address: 192.168.10.1
- Port: 3128

Esta GPO garantiza que la configuración del proxy se aplique automáticamente a todos los usuarios del dominio sin necesidad de configurarlo manualmente en cada equipo.

Se forzó la actualización de GPOs en el equipo cliente con:

`gpupdate /force`

## Verificación de Políticas por Rol

Se verificó el funcionamiento de las GPOs iniciando sesión con cada usuario del dominio:

### Usuario Normal (martin polo - GRP_Empleados)

Se verificaron las siguientes restricciones:

- Panel de Control: al intentar abrir el Panel de Control aparece el mensaje de que esta acción ha sido bloqueada por el administrador del sistema
- CMD: al intentar abrir el Símbolo del sistema aparece el mensaje de acceso restringido
- Instalación de software: al intentar instalar una aplicación el sistema solicita credenciales de administrador y las rechaza para este usuario
- Cuenta de invitado: deshabilitada, no aparece en las opciones de inicio de sesión
- Política de contraseñas: al crear usuarios se verificó que la longitud mínima es de 10 caracteres con complejidad requerida
- Bloqueo de cuenta: tras 3 intentos fallidos de inicio de sesión la cuenta queda bloqueada y solo puede ser desbloqueada por un usuario del grupo de soporte técnico

### Usuario TI/Soporte (karol esquivel - GRP_Soporte)

Se verificaron los mayores permisos:

- Panel de Control: accesible sin restricciones
- CMD: accesible sin restricciones
- Instalación de software: permitida
- Acceso a carpeta SoftwareAutorizado: acceso completo de lectura a \192.168.70.7\SoftwareAutorizado
- Desbloqueo de cuentas: puede desbloquear cuentas bloqueadas desde Active Directory Users and Computers

## Verificación de Acceso al Sitio Web Corporativo

Se verificó el acceso al portal web corporativo desde el navegador del equipo cliente:

1. Se abrió el navegador Edge
2. Se ingresó la URL https://www.mackbecav.net/
3. El DNS del Controlador de Dominio reenvió la consulta al servidor DNS de la DMZ (192.168.70.35)
4. El DNS de la DMZ resolvió [www.mackbecav.net](http://www.mackbecav.net/) a 192.168.70.37
pfSense enrutó el tráfico desde VLAN_ING hacia la DMZ
5. El servidor web respondió con la página corporativa de SurConnect IT Solutions con HTTPS

El navegador mostró advertencia de certificado autofirmado, lo cual es esperado en un ambiente de prueba. En un ambiente de producción se utilizaría un certificado firmado por una CA reconocida.

## Verificación de Filtrado de Contenido

Con el proxy configurado mediante GPO se verificó el filtrado de contenido:

- Acceso a `google.com`: permitido, carga correctamente
- Acceso a `pornhub.com`: bloqueado, SquidGuard retorna página de acceso denegado
- Acceso a sitios de la categoría adult de la blacklist: bloqueados

Esto confirma que el proxy Squid + SquidGuard está filtrando correctamente el contenido web por categorías desde el equipo cliente.

## Verificación de Acceso al Servidor de Archivos

Se verificó el acceso al servidor de archivos desde el equipo cliente con ambos perfiles:

Con usuario normal (martin polo):

Al intentar acceder a `\192.168.70.7\SoftwareAutorizado` el sistema retorna error de acceso denegado, confirmando que los permisos están correctamente configurados.

Con usuario de soporte (karol esquivel):

Se ejecutó en CMD `net use \192.168.70.7\SoftwareAutorizado /user:surconnect\empleadoSoporte`

El acceso fue exitoso. Desde el Explorador de archivos se visualizó el contenido de la carpeta compartida con los instaladores de software disponibles.

## Verificación de Protocolos de Administración Remota

Se verificó que solo SSH y RDP están permitidos para la administración remota de servidores:

- RDP hacia el Controlador de Dominio

`mstsc /v:192.168.70.8`

La conexión fue exitosa, confirmando que RDP está permitido.

- SSH hacia el Servidor DNS de la DMZ

`ssh usuario@192.168.70.35`

La conexión fue exitosa, confirmando que SSH está permitido.

- Telnet bloqueado

`telnet 192.168.70.8 23`

La conexión fue rechazada, confirmando que Telnet y otros protocolos no autorizados están bloqueados por pfSense.
Las reglas de firewall en pfSense bloquean explícitamente los puertos de TeamViewer (5938) y AnyDesk (7070), cumpliendo con el requerimiento R2 de permitir únicamente protocolos seguros para la administración remota.