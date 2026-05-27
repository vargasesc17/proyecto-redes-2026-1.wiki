# Descripción General

La zona de servidores internos aloja los servicios críticos de la empresa que no deben ser accesibles directamente desde Internet. La subred asignada es 192.168.70.0/27, con gateway 192.168.70.1 (pfSense). Los servidores de esta zona se virtualizaron en un PC físico diferente al del pfSense, conectados en modo Bridged apuntando al adaptador WiFi para comunicarse con los demás PCs a través del hotspot móvil.

## Controlador de Dominio

### Especificaciones de la máquina virtual

- Nombre: Controlador-Dominio
- SO: Windows Server 2022 Standard Evaluation (Desktop Experience)
- RAM: 4GB
- Disco: 50GB (dinámico)
- Red: Red Interna (intent) y Bridged
- IP Estática: 192.168.70.8/27
- Gateway: 192.168.70.1

### Instalación de Windows Server 2022

Se instaló Windows Server 2022 Standard Evaluation con interfaz gráfica (Desktop Experience) desde la ISO oficial de Microsoft. Durante la instalación se seleccionó la opción de instalación personalizada para tener control sobre el particionado del disco.

### Configuración de Active Directory

Se instaló el rol de Servicios de Dominio de Active Directory (AD DS) mediante el Administrador del servidor, siguiendo estos pasos:
- Instalación del rol AD DS desde Administrar > Agregar roles y características
- Promoción del servidor a Controlador de Dominio
- Creación de nuevo bosque con dominio raíz: surconnect.local
- Nivel funcional del bosque y dominio: Windows Server 2016
- Contraseña DSRM configurada

### Estructura de Active Directory

| Parámetro | Valor |
| :--- | :--- |
| OU Empleados | GRP_Empleados → empleado1
| OU TI_Seguridad | GRP_TI → empleadoTI
| OU Soporte_Tecnico | GRP_Soporte → empleadoSoporte

### Políticas de Grupo

- *GPO_Empleados:*
   - Deshabilitar Panel de Control
   - Deshabilitar acceso al símbolo del sistema (CMD)
   - Deshabilitar cuenta de invitado
   - Longitud mínima de contraseña: 10 caracteres
   - Complejidad de contraseña: habilitada
   - Bloqueo de cuenta tras 3 intentos fallidos

- *GPO_Restricción_Software:*
   - Nivel de seguridad predeterminado: No permitido
   - Reglas de excepción para C:\Windows\*, C:\Program Files\*, C:\Program Files (x86)\*
   - GRP_Soporte excluido mediante denegación en pestaña Delegación

## Servidor de Archivos

### Especificaciones de la máquina virtual

- Nombre: Servidor-Archivos
- SO: Windows Server 2022 Standard Evaluation (Desktop Experience)
- RAM: 4GB
- Disco: 50GB (dinámico)
- Red: Red Interna (intent) y Bridged
- IP Estática: 192.168.70.7/27
- Gateway: 192.168.70.1
- DNS: 192.168.70.8

### Unión al Dominio

El servidor fue unido al dominio surconnect.local mediante Panel de Control > Sistema > Configuración avanzada del sistema > Cambiar. Se utilizaron las credenciales del Administrador del dominio para completar la unión.

### Carpeta compartida SoftwareAutorizado

Se creó la carpeta C:\SoftwareAutorizado con la siguiente configuración de permisos:

| Parámetro | Valor |
| :--- | :--- |
| Ruta | C:\SoftwareAutorizado
| Nombre del Recurso Compartido | SoftwareAutorizado
| Permisos de red | GRP_Soporte - Lectura
| Permisos de seguridad | GRP_Soporte — Lectura, Lectura y ejecución, Mostrar contenido

## Servidor DNS Interno

Aunque fue inicializada, finalmente no fue utilizada en lo absoluto para el proyecto, puesto que el Controlador de Dominio podía cumplir con creces esta funcionalidad.

