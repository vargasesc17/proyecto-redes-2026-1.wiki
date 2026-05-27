# Descripción General

La DMZ es la zona de la red que aloja los servidores accesibles desde Internet de forma controlada. Está separada de la red interna mediante el firewall pfSense, garantizando que cualquier tráfico entrante o saliente pase por él. La subred asignada es 192.168.70.32/29, con gateway 192.168.70.33 (pfSense).

Los servidores de la DMZ se virtualizaron en el mismo PC físico que pfSense, conectados mediante una red interna llamada dmz en VirtualBox, lo que garantiza aislamiento del tráfico externo.

## Servidor Web

### Especificaciones de la VM

- Nombre: Servidor-Web-DMZ
- Sistema Operativo: Ubuntu Server 24.04 LTS
- RAM: 1024 MB
- Disco: 20 GB
- Adaptador de red: Red Interna (dmz)
- IP: 192.168.70.37/29
- Gateway: 192.168.70.33
- DNS: 192.168.70.35

### Configuración de la Red

La IP estática se configuró mediante Netplan, editando el archivo `/etc/netplan/00-installer-config.yaml` con el siguiente contenido:

<img width="457" height="232" alt="image" src="https://github.com/user-attachments/assets/bf27438b-45b0-4101-b073-8a3f1d3219d5" />

Se aplicó la configuración con el comando `sudo netplan apply`.

### Instalación y Configuración de Nginx

Se instaló Nginx con el siguiente comando:

`sudo apt update && sudo apt install nginx -y`

Se habilitó e inició el servicio:

`sudo systemctl enable nginx --now`

### Configuración de HTTPS

Se generó un certificado SSL autofirmado con validez de 365 días mediante OpenSSL:

`sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/mackbecav.key -out /etc/ssl/certs/mackbecav.crt`

Durante la generación se completaron los siguientes campos:

- Country: CO
- State: Cundinamarca
- City: Bogota
- Organization: SurConnect IT Solutions
- Common Name: [www.mackbecav.net](http://www.mackbecav.net/)

Se configuró Nginx para usar el certificado editando `/etc/nginx/sites-available/default` con el siguiente contenido:

<img width="498" height="262" alt="image" src="https://github.com/user-attachments/assets/c40bcc8c-659b-4023-9fe5-69fb487daaef" />

Esta configuración redirige automáticamente el tráfico HTTP al HTTPS, garantizando que toda la comunicación con el servidor web esté cifrada.

Se verificó la configuración y se reinició Nginx:

`sudo nginx -t`
`sudo systemctl restart nginx`

### página Web Corporativa

Se personalizó la página de inicio en `/var/www/html/index.html` con información de SurConnect IT Solutions:

<img width="617" height="167" alt="image" src="https://github.com/user-attachments/assets/12feda17-6d3e-49d6-9dfb-5aa85a693297" />

### Apertura de Puertos en Firewall Local

Se abrieron los puertos 80 y 443 en el firewall local de Ubuntu:

`sudo ufw allow 80`
`sudo ufw allow 443`

### Verificación

Se verificó el funcionamiento del servidor web desde la VM de Kali con:

`curl -k https://192.168.70.37/`

Y con el nombre de dominio:

`curl -k https://www.mackbecav.net/`

Ambos comandos retornaron el HTML de la página corporativa. Adicionalmente se verificó el acceso desde el navegador Firefox de Kali y desde la VM de empleados con Windows 11.

## Servidor DNS Público

### Especificaciones de la VM

- Nombre: Servidor-DNS-DMZ
- Sistema Operativo: AlmaLinux 9
- RAM: 1024 MB
- Disco: 20 GB
- Adaptador de red: Red Interna (dmz)
- IP: 192.168.70.35/29
- Gateway: 192.168.70.33
- DNS: 127.0.0.1

### Justificación del Sistema Operativo

Se eligió AlmaLinux 9 por ser una distribución empresarial compatible binariamente con Red Hat Enterprise Linux (RHEL), estable, con soporte a largo plazo y con SELinux habilitado por defecto, lo que refuerza el aislamiento de los procesos del servidor DNS.

### Configuración de Red

La IP estática se configuró mediante NetworkManager con los siguientes comandos:

- `sudo nmcli con mod enp0s3 ipv4.addresses 192.168.70.35/29`

- `sudo nmcli con mod enp0s3 ipv4.gateway 192.168.70.33`

- `sudo nmcli con mod enp0s3 ipv4.dns 127.0.0.1`

- `sudo nmcli con mod enp0s3 ipv4.method manual`

- `sudo nmcli con up enp0s3`

### Instalación y Configuración de BIND9

Se actualizó el sistema e instaló BIND9:

- `sudo dnf update -y`
- `sudo dnf install bind bind-utils -y`

Se habilitó e inició el servicio:

`sudo systemctl enable named --now`

### Configuración de `named.conf`

Se editó el archivo `/etc/named.conf` para configurar el servidor DNS. Las modificaciones principales fueron:

- Cambiar la directiva listen-on para escuchar en la IP del servidor: `listen-on port 53 { 127.0.0.1; 192.168.70.35; }`
- Cambiar allow-query para permitir consultas desde cualquier origen: `allow-query { any; }`
- Se agregó al final del archivo la zona del dominio corporativo:

<img width="417" height="86" alt="image" src="https://github.com/user-attachments/assets/65d33497-eef4-43a4-89b1-24d1a9eebbbb" />

### Archivo de Zona `mackbecav.net`

Se creó el archivo `/var/named/mackbecav.net.zone` con los registros DNS del dominio corporativo:

<img width="487" height="182" alt="image" src="https://github.com/user-attachments/assets/f3b8dec6-2948-437a-98c6-be42369bb1bd" />

Este archivo define:

- El registro SOA que indica el servidor autoritativo de la zona
- El registro NS que apunta al servidor de nombres
- El registro A para dns.mackbecav.net apuntando a la IP del servidor DNS
- El registro A para [www.mackbecav.net](http://www.mackbecav.net/) apuntando a la IP del servidor web

### Apertura del Puerto DNS en Firewall Local

Se abrió el puerto 53 en el firewall local de AlmaLinux:

- `sudo firewall-cmd --add-service=dns --permanent`
- `sudo firewall-cmd --reload`

Se reinició el servicio para aplicar los cambios:

`sudo systemctl restart named`

### Verificación

Se verificó la resolución del dominio desde el mismo servidor:

`nslookup [www.mackbecav.net](http://www.mackbecav.net/) 127.0.0.1`

La respuesta fue:

- `Server: 127.0.0.1`
- `Address: 127.0.0.1#53`
- `Name: [www.mackbecav.net](http://www.mackbecav.net/)`
- `Address: 192.168.70.37`

El servidor DNS resuelve correctamente el dominio corporativo hacia la IP del servidor web. Se verificó también desde la VM de empleados que el dominio [www.mackbecav.net](http://www.mackbecav.net/) carga la página de SurConnect IT Solutions en el navegador.