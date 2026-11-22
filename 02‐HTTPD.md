## 01 Arquitectura y Requisitos
* **Rol del servicio:** Servidor Web Apache (`httpd`) encargado de mostrar la página institucional por defecto mediante el dominio `http://ochoa.lab`.
* **Hostname asignado:** `srv-ochoa`
* **Direccionamiento IP:** `192.168.0.9`
* **Puertos utilizados:** Puerto `80 TCP` (servicio `http`).
* **Paquetes instalados:** `httpd`
* **Rutas de archivos de configuración y respaldos:** `/etc/httpd/conf/httpd.conf`, `/usr/share/httpd/noindex/index.html` | Respaldo: `/root/backups_interciclo/httpd.conf.bak`

## 02 Despliegue y Configuración

```bash
sudo dnf install -y httpd
sudo cp -p /etc/httpd/conf/httpd.conf /root/backups_interciclo/httpd.conf.bak
```
Se instaló Apache (`httpd`) y se guardó respaldo de su archivo principal de configuración.

```bash
sudo rm -f /var/www/html/index.html
sudo nano /usr/share/httpd/noindex/index.html
```
Se conservó la página por defecto sin alterar su diseño ni logotipo institucional, editando el título `<h1>` para mostrar `jose_ochoa (JOSE JULIAN OCHOA CHUNCHI) | http://ochoa.lab`.

```bash
sudo systemctl enable --now httpd
sudo systemctl restart httpd
systemctl is-active httpd
```
Se habilitó, inició y verificó el servicio `httpd` en estado `active`.

## 03 Aseguramiento Seguridad SELinux/Firewall

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo restorecon -Rv /usr/share/httpd/noindex
getenforce
```
Se abrió únicamente el servicio `http` (`80 TCP`) en `firewalld`, se restauraron los permisos SELinux de la carpeta web por defecto y se confirmó el modo `Enforcing`.

## 04 Pruebas de Aceptación y Troubleshooting

### Evidencias funcionales (Servidor y Cliente)
```text
[jochoa@srv-ochoa ~]\$ systemctl is-active httpd
active
```
* Acceso validado desde el navegador del cliente Windows en **`http://ochoa.lab`** / **`http://ochoa.lab`**, cargando la página oficial por defecto con sus colores, logotipo institucional e identificador **`jose_ochoa (JOSE JULIAN OCHOA CHUNCHI) | http://ochoa.lab`**.

<img width="953" height="322" alt="image" src="https://github.com/user-attachments/assets/2e5b7700-0676-4d0f-bd93-1cce343c540e" />

<img width="941" height="938" alt="image" src="https://github.com/user-attachments/assets/6bad1780-2b55-4b6a-8ce7-472fda70cc8b" />


### Troubleshooting
* **Problema:** Al abrir `http://ochoa.lab` en Google Chrome desde Windows, me salía el error `DNS_PROBE_FINISHED_NXDOMAIN` como si la página no existiera, aunque en PowerShell el DNS sí respondía.
* **Por qué pasó:** Chrome tenía encendida la opción de "DNS seguro" (DNS sobre HTTPS), lo que hacía que el navegador se saltara el servidor DNS local de mi red y buscara el dominio en Internet.
* **Cómo lo solucioné:** Entré a la configuración de seguridad de Chrome (`chrome://settings/security`), apagué la opción "Usar DNS seguro", recargué la página con `Ctrl + F5` y cargó la portada de Apache con mi nombre.
