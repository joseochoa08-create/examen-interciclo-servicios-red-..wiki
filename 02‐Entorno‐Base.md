## 01 Arquitectura y Requisitos
* **Rol del servicio:** Configuración base del servidor en CentOS Stream 10, identificación del host, salida a Internet y respaldo previo de archivos de configuración.
* **Hostname asignado:** `srv-ochoa`
* **Direccionamiento IP:** `192.168.0.9` (interfaz `enp0s3`).
* **Puertos utilizados:** ICMP (diagnóstico de red).
* **Paquetes instalados:** `firewalld`, `policycoreutils-python-utils`, `curl`
* **Rutas de archivos de configuración y respaldos:** `/etc/hostname` | Carpeta de respaldos: `/root/backups_interciclo/`

## 02 Despliegue y Configuración

```bash
sudo hostnamectl set-hostname srv-ochoa
exec bash
```
Se asignó el nombre `srv-ochoa` al servidor y se reinició la sesión de consola para ver el prompt `jochoa@srv-ochoa`.

```bash
whoami
hostname
ip -br addr
ping -c 10 8.8.8.8
```
Se comprobó el usuario activo (`jochoa`), el hostname (`srv-ochoa`), la IP de la red (`192.168.0.9`) y la salida a Internet enviando 10 paquetes ICMP sin pérdidas.

```bash
sudo mkdir -p /root/backups_interciclo
sudo cp -p /etc/named.conf /root/backups_interciclo/named.conf.bak
sudo cp -p /etc/httpd/conf/httpd.conf /root/backups_interciclo/httpd.conf.bak
sudo cp -p /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.bak
sudo ls -l /root/backups_interciclo/
```
Se creó la carpeta `/root/backups_interciclo/` y se guardó copia de los archivos originales de DNS, Apache y SSH antes de tocar ninguna configuración.

## 03 Aseguramiento Seguridad SELinux/Firewall

```bash
sudo systemctl enable --now firewalld
sudo firewall-cmd --list-all
getenforce
```
Se activó `firewalld` de forma permanente, se revisó que solo estén abiertos los servicios necesarios y se confirmó que SELinux sigue en modo `Enforcing`.

## 04 Pruebas de Aceptación y Troubleshooting

### Evidencias funcionales (Servidor)
```text
[jochoa@srv-ochoa ~]\$ whoami
jochoa
[jochoa@srv-ochoa ~]\$ hostname
srv-ochoa
[jochoa@srv-ochoa ~]\$ ip -br addr
lo               UNKNOWN        127.0.0.1/8 ::1/128
enp0s3           UP             192.168.0.9/24
[jochoa@srv-ochoa ~]\$ ping -c 10 8.8.8.8
10 packets transmitted, 10 received, 0% packet loss
[jochoa@srv-ochoa ~]\$ sudo ls -l /root/backups_interciclo/
-rw-r--r--. 1 root root  12005 httpd.conf.bak
-rw-------. 1 root root   3673 sshd_config.bak
```

<img width="978" height="658" alt="Captura de pantalla 2026-11-21 191012" src="https://github.com/user-attachments/assets/b812281c-a063-406d-912f-7703f0c4b67d" />


### Troubleshooting
* **Problema:** Cuando quise revisar los respaldos que creé en `/root/backups_interciclo/` usando `ls -l`, la terminal me rechazó con "Permiso denegado".
* **Por qué pasó:** Estaba ejecutando el comando desde mi usuario normal (`jochoa`) y la carpeta `/root` está bloqueada para usuarios que no son administradores.
* **Cómo lo solucioné:** Volví a lanzar el comando agregando `sudo` al principio (`sudo ls -l /root/backups_interciclo/`), puse mi contraseña y ya pude ver los archivos respaldados.
