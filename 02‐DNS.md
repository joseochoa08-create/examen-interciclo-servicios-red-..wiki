## 01 Arquitectura y Requisitos
* **Rol del servicio:** Servidor DNS autoritativo (`named` / BIND) encargado de resolver los dominios internos de la zona directa `ochoa.lab`.
* **Hostname asignado:** `srv-ochoa`
* **Direccionamiento IP:** `192.168.0.9`
* **Puertos utilizados:** Puerto `53 TCP/UDP` (servicio `dns`).
* **Paquetes instalados:** `bind`, `bind-utils`
* **Rutas de archivos de configuración y respaldos:** `/etc/named.conf`, `/var/named/ochoa.lab.zone` | Respaldo: `/root/backups_interciclo/named.conf.bak`

## 02 Despliegue y Configuración

```bash
sudo dnf install -y bind bind-utils
sudo cp -p /etc/named.conf /root/backups_interciclo/named.conf.bak
```
Se instaló el servicio DNS BIND con sus herramientas de consulta y se respaldó `/etc/named.conf`.

```text
# Bloque configurado en /etc/named.conf
options {
    listen-on port 53 { any; };
    allow-query     { any; };
};

zone "ochoa.lab" IN {
    type master;
    file "ochoa.lab.zone";
    allow-update { none; };
};
```
Se permitió escuchar peticiones de red en `/etc/named.conf` y se declaró la zona maestra directa `ochoa.lab`.

```text
# Archivo de zona /var/named/ochoa.lab.zone
$TTL 86400
@   IN  SOA ns1.ochoa.lab. admin.ochoa.lab. (
        2026112101  ; Serial
        3600        ; Refresh
        1800        ; Retry
        604800      ; Expire
        86400 )     ; Minimum TTL

@       IN  NS      ns1.ochoa.lab.

ns1     IN  A       192.168.0.9
www     IN  A       192.168.0.9
ssh     IN  A       192.168.0.9
```
Se crearon los registros `A` apuntando `www.ochoa.lab` y `ssh.ochoa.lab` hacia `192.168.0.9`.

```bash
sudo chown root:named /var/named/ochoa.lab.zone
sudo chmod 640 /var/named/ochoa.lab.zone
sudo named-checkconf
sudo named-checkzone ochoa.lab /var/named/ochoa.lab.zone
sudo systemctl enable --now named
```
Se dieron permisos al grupo `named`, se validó que no hubiera errores de sintaxis (`OK`) y se encendió el servicio DNS.

## 03 Aseguramiento Seguridad SELinux/Firewall

```bash
sudo firewall-cmd --permanent --add-service=dns
sudo firewall-cmd --reload
sudo restorecon -Rv /var/named/ochoa.lab.zone
getenforce
```
Se abrió únicamente el servicio `dns` (`53 TCP/UDP`) en el firewall, se restauraron los contextos SELinux del archivo de zona y se comprobó el modo `Enforcing`.

## 04 Pruebas de Aceptación y Troubleshooting

### Evidencias funcionales (Servidor y Cliente)
```text
[jochoa@srv-ochoa ~]\$ sudo named-checkzone ochoa.lab /var/named/ochoa.lab.zone
zone ochoa.lab/IN: loaded serial 2026112101
OK

PS C:\Users\ochoa> nslookup ssh.ochoa.lab
Servidor:  UnKnown
Address:  192.168.0.9

Nombre:  ssh.ochoa.lab
Address: 192.168.0.9
```

<img width="962" height="652" alt="image" src="https://github.com/user-attachments/assets/d40cc5fc-5b4e-4353-9be9-e986447104a5" />

<img width="946" height="653" alt="image" src="https://github.com/user-attachments/assets/612f4842-18db-4bca-9df2-396d697e7063" />


### Troubleshooting
* **Problema:** Aunque ya había puesto la IP `192.168.0.9` como DNS en mi tarjeta Wi-Fi de Windows, al ejecutar `nslookup www.ochoa.lab` la computadora seguía consultando al router de mi casa y no encontraba el dominio.
* **Por qué pasó:** Windows tenía activo el protocolo IPv6 en la tarjeta de red y le daba prioridad al DNS IPv6 automático por encima del DNS IPv4 que configuré manualmente.
* **Cómo lo solucioné:** Entré a las propiedades del adaptador Wi-Fi en Windows (`ncpa.cpl`), desmarqué la casilla de `TCP/IPv6` y volví a probar `nslookup`, resolviendo al instante hacia `192.168.0.9`.
