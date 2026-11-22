## 01 Arquitectura y Requisitos
* **Rol del servicio:** Acceso remoto seguro mediante OpenSSH (`sshd`) operando en puerto personalizado `2200` y accesible a través del dominio `ssh.ochoa.lab`.
* **Hostname asignado:** `srv-ochoa`
* **Direccionamiento IP:** `192.168.0.9`
* **Puertos utilizados:** Puerto personalizado `2200 TCP`.
* **Paquetes instalados:** `openssh-server`, `openssh-clients`, `policycoreutils-python-utils`
* **Rutas de archivos de configuración y respaldos:** `/etc/ssh/sshd_config` | Respaldo: `/root/backups_interciclo/sshd_config.bak`

## 02 Despliegue y Configuración

```bash
sudo cp -p /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.bak
sudo nano /etc/ssh/sshd_config
```
Se respaldó `/etc/ssh/sshd_config` y se cambió la línea del puerto de escucha de `#Port 22` a `Port 2200`.

```bash
sudo grep "^Port" /etc/ssh/sshd_config
sudo sshd -t
sudo systemctl restart sshd
sudo ss -tlnp | grep 2200
```
Se comprobó que `Port 2200` quedó guardado, se validó la sintaxis sin errores, se reinició `sshd` y se verificó que está escuchando en el puerto `2200`.

## 03 Aseguramiento Seguridad SELinux/Firewall

```bash
sudo semanage port -a -t ssh_port_t -p tcp 2200
sudo firewall-cmd --permanent --add-port=2200/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
getenforce
```
Se registró el puerto `2200/tcp` en SELinux como `ssh_port_t`, se abrió el puerto en `firewalld` y se confirmó que SELinux sigue en modo `Enforcing`.

## 04 Pruebas de Aceptación y Troubleshooting

### Evidencias funcionales (Servidor y Cliente)
```text
[jochoa@srv-ochoa ~]\$ sudo ss -tlnp | grep 2200
LISTEN 0      128          0.0.0.0:2200       0.0.0.0:*    users:(("sshd",pid=15316,fd=7))

PS C:\Users\ochoa> ssh -p 2200 jochoa@ssh.ochoa.lab
jochoa@ssh.ochoa.lab's password:
Last login: Sat Nov 21 15:47:53 2026
[jochoa@srv-ochoa ~]\$
```
<img width="955" height="748" alt="image" src="https://github.com/user-attachments/assets/11b74310-88ff-40d2-b845-471a3d02e901" />

<img width="946" height="653" alt="image" src="https://github.com/user-attachments/assets/a6fe433a-8629-43f7-9382-90a226092d5e" />


### Troubleshooting
* **Problema:** Quise comprobar con `grep "^Port" /etc/ssh/sshd_config` si el puerto `2200` había quedado bien guardado, pero la terminal me devolvió "Permiso denegado".
* **Por qué pasó:** El archivo de configuración del servicio SSH (`sshd_config`) tiene permisos restringidos solo para `root` para evitar que cualquier usuario lea o altere su configuración.
* **Cómo lo solucioné:** Ejecuté el comando con permisos de administrador (`sudo grep "^Port" /etc/ssh/sshd_config`) y pude confirmar que la línea `Port 2200` estaba activa.
