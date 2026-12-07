# Runbook: NFSv4.2 cliente-servidor

![Ubuntu Server](https://img.shields.io/badge/Ubuntu%20Server-26.04%20LTS-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![NFS](https://img.shields.io/badge/NFS-4.2-0B7285?style=flat-square)
![Puertos](https://img.shields.io/badge/Puertos-2049%20%7C%208080%20%7C%2022-1971C2?style=flat-square)
![Privilegios](https://img.shields.io/badge/Requiere-sudo-C92A2A?style=flat-square)

Este es el orden en que ejecuto el laboratorio. No saltes fases.

| Fase | Tema | Nodo |
| --- | --- | --- |
| [0](#fase-0-preparación) | Preparación | Mac |
| [1](#fase-1-máquinas-virtuales-y-red) | Máquinas virtuales y red | Ambos |
| [2](#fase-2-disco-de-datos-con-xfs) | Disco de datos con XFS | `nfs-srv` |
| [3](#fase-3-levantar-el-servidor-nfs) | Levantar el servidor NFS | `nfs-srv` |
| [4](#fase-4-montar-en-el-cliente) | Montar en el cliente | `srv-admin` |
| [5](#fase-5-cargar-contenido) | Cargar contenido | Ambos |
| [6](#fase-6-acceder-por-http) | Acceder por HTTP | `srv-admin` y Mac |
| [7](#fase-7-validar-y-romper) | Validar y romper | Ambos |
| [8](#fase-8-observar-y-diagnosticar) | Observar y diagnosticar | Ambos |
| [9](#fase-9-destruir-el-laboratorio) | Destruir el laboratorio | Ambos |

---

## Fase 0: preparación

### Cómo leer los comandos

| Elemento | Significado |
| --- | --- |
| `sudo` | Ejecuta el comando con privilegios de administrador |
| `&&` | Ejecuta lo siguiente solo si lo anterior terminó bien |
| `\|` | Entrega la salida de un comando como entrada del siguiente |
| `> /dev/null` | Descarta la salida en pantalla |
| `tee archivo` | Escribe en un archivo lo que recibe. Con `sudo` permite escribir en rutas protegidas |
| `tee -a` | Agrega al final sin borrar el contenido |
| `<<'EOF' ... EOF` | Bloque de texto literal. Las variables no se expanden |
| `<<EOF ... EOF` | Bloque de texto donde las variables sí se reemplazan |

### Valores del laboratorio

| Dato | Valor |
| --- | --- |
| Red | `172.16.235.0/24` |
| Puerta de enlace NAT | `172.16.235.2` |
| Cliente `srv-admin` | `172.16.235.129` |
| Servidor `nfs-srv` | `172.16.235.130` |
| Grupo compartido | `shared_apps`, GID `2050` |
| Usuario administrador | UID `1000` en ambos nodos |

### Comprobar la red de Fusion

**Nodo: Mac**

```bash
ifconfig | grep -B 3 "172.16.235"
```

- `ifconfig` lista las interfaces de red del Mac.
- `grep` filtra las líneas que contienen el rango.
- `-B 3` muestra además las tres líneas anteriores, donde suele aparecer el nombre de la interfaz.

**Punto de control:** aparece una interfaz del Mac con una IP `172.16.235.x`. Si no aparece, enciende una VM en modo NAT y repite. Si tu rango es otro, ajusta las IP antes de seguir.

---

## Fase 1: máquinas virtuales y red

### 1.1 Crear `nfs-srv`

En VMware Fusion:

1. Apaga la VM base y `srv-admin`.
2. Crea un clon completo (**Full Clone**) de la VM base y llámalo `nfs-srv`. Un clon completo no depende del disco original.
3. En **Settings > Network Adapter > Advanced**, genera una nueva dirección MAC.
4. En **Settings > Add Device > Hard Disk**, agrega un disco de **4 GB**.
5. Enciende **solo** `nfs-srv`. Así evitas un choque de IP mientras todavía es una copia.

### 1.2 Dar identidad propia al clon

Un clon hereda el nombre, el identificador de máquina y las llaves SSH. Lo corrijo desde la consola de VMware.

**Nodo: `nfs-srv`**

```bash
sudo hostnamectl set-hostname nfs-srv
sudo sed -i 's/^127\.0\.1\.1.*/127.0.1.1 nfs-srv/' /etc/hosts

sudo rm -f /etc/machine-id /var/lib/dbus/machine-id
sudo systemd-machine-id-setup
sudo ln -s /etc/machine-id /var/lib/dbus/machine-id

sudo rm -f /etc/ssh/ssh_host_*
sudo ssh-keygen -A
sudo systemctl restart ssh
```

| Comando | Qué hace |
| --- | --- |
| `hostnamectl set-hostname` | Cambia el nombre del equipo de forma permanente |
| `sed -i 's/…/…/' /etc/hosts` | Reemplaza, dentro del archivo, la línea que asocia el nombre local |
| `rm -f` | Borra sin preguntar y sin error si el archivo no existe |
| `systemd-machine-id-setup` | Genera un `/etc/machine-id` nuevo |
| `ln -s` | Crea el enlace que D-Bus usa para leer ese mismo identificador |
| `ssh-keygen -A` | Genera las llaves de servidor SSH que falten |
| `systemctl restart ssh` | Reinicia SSH para que use las llaves nuevas |

### 1.3 Asignar la IP estática

**Nodo: `nfs-srv`, desde la consola**

```bash
IFACE=$(ip -4 route show default | awk '{print $5; exit}')
echo "Interfaz detectada: $IFACE"
```

- `ip -4 route show default` muestra la ruta de salida IPv4.
- `awk '{print $5; exit}'` toma la quinta palabra de la primera línea, que es la interfaz (normalmente `ens160`).
- `IFACE=$(...)` guarda el resultado en una variable de esta sesión.

Si la variable sale vacía, mira el nombre con `ip -br a` y asígnalo a mano: `IFACE=ens160`.

```bash
sudo mkdir -p /root/netplan.bak /etc/cloud/cloud.cfg.d
sudo find /etc/netplan -name '*.yaml' -exec mv {} /root/netplan.bak/ \;
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg

sudo tee /etc/netplan/01-netcfg.yaml > /dev/null <<EOF
network:
  version: 2
  ethernets:
    ${IFACE}:
      dhcp4: false
      addresses:
        - 172.16.235.130/24
      routes:
        - to: default
          via: 172.16.235.2
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
EOF

sudo chmod 600 /etc/netplan/01-netcfg.yaml
sudo netplan generate && sudo netplan apply
```

| Elemento | Qué hace |
| --- | --- |
| `/root/netplan.bak` | Respaldo de la configuración anterior |
| `mkdir -p` | Crea el directorio y sus padres. No falla si ya existe |
| `find ... -exec mv {} ... \;` | Mueve cada YAML encontrado al respaldo |
| `99-disable-network-config.cfg` | Impide que cloud-init vuelva a escribir la red |
| `/etc/netplan/01-netcfg.yaml` | Archivo que describe la red del nodo |
| `version: 2` | Versión del formato de Netplan |
| `dhcp4: false` | No pide IP automática |
| `addresses` | IP fija y máscara (`/24` equivale a `255.255.255.0`) |
| `routes` | Todo lo que no es local sale por `172.16.235.2` |
| `nameservers` | Servidores DNS |
| `chmod 600` | Solo `root` puede leer y escribir el archivo |
| `netplan generate` | Valida el YAML y genera la configuración |
| `netplan apply` | La activa |

La indentación en YAML se hace con espacios. Un tabulador rompe el archivo.

### 1.4 Verificar ambos nodos

Enciende `srv-admin` y revisa su IP.

**Nodo: `srv-admin`**

```bash
ip -br a
```

`-br` muestra una línea por interfaz. Debe figurar `172.16.235.129/24`. Si no, repite el paso 1.3 en `srv-admin` usando `.129`.

```bash
ping -c 3 172.16.235.130
id -u
```

- `ping -c 3` envía tres paquetes y termina.
- `id -u` imprime el UID de tu usuario.

**Nodo: `nfs-srv`**

```bash
ping -c 3 172.16.235.129
ping -c 3 archive.ubuntu.com
id -u
```

**Punto de control:** los nodos se ven entre sí, `nfs-srv` resuelve nombres externos y `id -u` devuelve `1000` en ambos. Si el UID difiere, corrígelo antes de continuar: NFS identifica a las personas por número, no por nombre.

Desde aquí puedes trabajar por SSH: `ssh usuario@172.16.235.130` y `ssh usuario@172.16.235.129`.

---

## Fase 2: disco de datos con XFS

**Nodo: `nfs-srv`**

Los datos van en un disco aparte. Si el disco de datos se llena, el sistema operativo sigue funcionando.

### 2.1 Identificar el disco

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

- `lsblk` lista los dispositivos de bloque.
- `-o` elige las columnas: nombre, tamaño, tipo, sistema de archivos y dónde está montado.

Busca el disco de **4 G** sin particiones, sin `FSTYPE` y sin punto de montaje. Suele ser `/dev/nvme0n2` (NVMe) o `/dev/sdb` (SCSI).

```bash
DISK=/dev/nvme0n2     # cambia este valor si tu disco tiene otro nombre
lsblk "$DISK"
```

> **Detente aquí.** Los comandos siguientes borran el contenido de `$DISK`. Confirma que mide 4 G y que está vacío.

### 2.2 Particionar y formatear

```bash
sudo parted -s "$DISK" mklabel gpt
sudo parted -s -a optimal "$DISK" mkpart primary xfs 0% 100%
sudo udevadm settle
PART=$(lsblk -lnpo NAME,TYPE "$DISK" | awk '$2=="part"{print $1; exit}')
echo "Partición: $PART"
sudo mkfs.xfs -L nfs_data "$PART"
```

| Elemento | Qué hace |
| --- | --- |
| `parted -s` | Particiona sin hacer preguntas |
| `mklabel gpt` | Crea una tabla de particiones GPT |
| `-a optimal` | Alinea la partición para el mejor rendimiento |
| `mkpart primary xfs 0% 100%` | Una partición con todo el disco. `primary` es su nombre y `xfs` el tipo previsto |
| `udevadm settle` | Espera a que el sistema registre la partición nueva |
| `lsblk -lnpo` | Lista sin árbol (`-l`), sin encabezado (`-n`), con ruta completa (`-p`) y columnas elegidas (`-o`) |
| `mkfs.xfs` | Crea el sistema de archivos |
| `-L nfs_data` | Le pone una etiqueta legible |

### 2.3 Montar de forma persistente

```bash
sudo mkdir -p /srv/nfs_share
UUID_NFS=$(sudo blkid -s UUID -o value "$PART")
echo "UUID=${UUID_NFS}  /srv/nfs_share  xfs  defaults,noatime,nofail  0  0" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
```

| Elemento | Qué hace |
| --- | --- |
| `/srv/nfs_share` | Punto de montaje del volumen. `/srv` es para datos que el equipo sirve a otros |
| `blkid -s UUID -o value` | Devuelve solo el identificador único de la partición |
| `/etc/fstab` | Tabla de montajes que se aplica en cada arranque |
| `UUID=` | Identifica el volumen aunque cambie el nombre del dispositivo |
| `defaults` | Opciones estándar de montaje |
| `noatime` | No escribe en disco cada vez que alguien lee un archivo |
| `nofail` | El equipo arranca aunque el disco no esté |
| `0 0` | Sin volcado y sin `fsck` al arranque. XFS se repara con `xfs_repair` |
| `daemon-reload` | systemd vuelve a leer `fstab` |
| `mount -a` | Monta todo lo declarado. Sirve para probar sin reiniciar |

**Punto de control**

```bash
df -hT /srv/nfs_share
```

`-h` muestra tamaños legibles y `-T` el tipo. Debe indicar `xfs` y un tamaño cercano a 4 G.

---

## Fase 3: levantar el servidor NFS

**Nodo: `nfs-srv`**

### 3.1 Instalar paquetes

```bash
sudo apt update
sudo apt install -y nfs-kernel-server xfsprogs acl
```

| Elemento | Qué hace |
| --- | --- |
| `apt update` | Actualiza la lista de paquetes disponibles |
| `install -y` | Instala aceptando la confirmación |
| `nfs-kernel-server` | Servidor NFS integrado en el kernel |
| `xfsprogs` | Herramientas de XFS |
| `acl` | Comandos `setfacl` y `getfacl` |

### 3.2 Limitar el protocolo a NFSv4.2

En lugar de editar `/etc/nfs.conf`, agrego un archivo en `/etc/nfs.conf.d/`. Se lee después y sobrevive mejor a las actualizaciones.

```bash
sudo mkdir -p /etc/nfs.conf.d
sudo tee /etc/nfs.conf.d/99-lab-nfsv42.conf > /dev/null <<'EOF'
[nfsd]
vers3=n
vers4=y
vers4.0=n
vers4.1=n
vers4.2=y
tcp=y
udp=n
EOF

sudo systemctl mask --now rpcbind.service rpcbind.socket rpc-statd.service
sudo systemctl enable nfs-server
sudo systemctl restart nfs-server
```

| Elemento | Qué hace |
| --- | --- |
| `[nfsd]` | Sección que configura el servidor |
| `vers3=n` | Desactiva NFSv3 |
| `vers4=y` | Habilita la familia 4 |
| `vers4.0=n`, `vers4.1=n` | Descarta las versiones menores anteriores |
| `vers4.2=y` | Deja activa la 4.2 |
| `tcp=y`, `udp=n` | Solo TCP |
| `mask --now` | Detiene los servicios e impide que otro los arranque |
| `rpcbind`, `rpc-statd` | Auxiliares de NFSv3 que ya no necesito. `rpcbind` usa el puerto 111 |
| `enable` | Arranca el servicio en cada inicio |
| `restart` | Aplica la configuración ahora |

**Punto de control**

```bash
sudo nfsconf --dump
sudo cat /proc/fs/nfsd/versions
```

`nfsconf --dump` muestra la configuración efectiva. El segundo comando pregunta al kernel qué versiones ofrece: `+4.2` debe estar activa, y `3`, `4.0` y `4.1` no deben aparecer con `+`.

### 3.3 Crear el grupo compartido

```bash
sudo groupadd -g 2050 shared_apps
sudo usermod -aG shared_apps "$(id -nu 1000)"
sudo usermod -aG shared_apps www-data
sudo exportfs -f
id "$(id -nu 1000)"
id www-data
```

| Elemento | Qué hace |
| --- | --- |
| `groupadd -g 2050` | Crea el grupo con un GID fijo |
| `usermod -aG` | Agrega (`-a`) un grupo suplementario (`-G`). Sin `-a` reemplazarías los grupos actuales |
| `id -nu 1000` | Devuelve el nombre del usuario con UID 1000 |
| `www-data` | Usuario con el que corre Nginx en el cliente |
| `exportfs -f` | Vacía la caché del kernel para que relea identidades y exportaciones |
| `id` | Muestra UID, GID y grupos |

¿Por qué en el servidor, si estos usuarios trabajan en el cliente? Porque con `manage-gids` activo, el servidor recibe el UID y busca los grupos en **su propio** `/etc/group`. En una empresa, ese papel lo cumple un directorio central (LDAP o Active Directory).

### 3.4 Preparar el directorio compartido

```bash
sudo mkdir -p /srv/nfs_share/assets
sudo chown root:shared_apps /srv/nfs_share/assets
sudo chmod 2775 /srv/nfs_share/assets
sudo setfacl -d -m u::rwx,g::rwx,o::r-x /srv/nfs_share/assets
getfacl /srv/nfs_share/assets
```

| Elemento | Qué hace |
| --- | --- |
| `assets` | Único directorio donde el cliente podrá escribir |
| `chown root:shared_apps` | Dueño `root`, grupo `shared_apps` |
| `2` en `2775` | Bit SGID: lo creado dentro hereda el grupo del directorio |
| `775` | Dueño y grupo: todo. Otros: leer y entrar |
| `setfacl -d -m` | Define (`-m`) una ACL por defecto (`-d`) que heredan los archivos nuevos |
| `g::rwx` | El grupo podrá modificar lo que cree cualquier miembro, sin depender de la `umask` |
| `getfacl` | Muestra permisos y ACL |

SGID resuelve **qué grupo** tiene el archivo. La ACL por defecto resuelve **qué puede hacer** ese grupo.

### 3.5 Declarar las exportaciones

```bash
sudo tee /etc/exports > /dev/null <<'EOF'
# Pseudo-raiz NFSv4. El cliente monta el subdirectorio /assets
/srv/nfs_share  172.16.235.129(rw,sync,fsid=0,no_subtree_check,root_squash,mountpoint)
EOF

sudo exportfs -rav
```

| Elemento | Qué hace |
| --- | --- |
| `/etc/exports` | Define qué directorios se comparten |
| `172.16.235.129(...)` | Único cliente autorizado. No dejes espacio antes del paréntesis |
| `rw` | Lectura y escritura. Los permisos del sistema de archivos deciden dónde: solo `assets` admite al grupo |
| `sync` | Responde después de guardar en almacenamiento estable |
| `fsid=0` | Marca la raíz virtual de NFSv4. El cliente la ve como `/` |
| `no_subtree_check` | Omite una verificación por subárbol que causa errores al renombrar |
| `root_squash` | Convierte al `root` del cliente en `nobody` (UID 65534) |
| `mountpoint` | Exporta solo si `/srv/nfs_share` tiene el disco de datos montado |
| `exportfs -r` | Vuelve a sincronizar las exportaciones |
| `exportfs -a` | Todas |
| `exportfs -v` | Con detalle |

`assets` no necesita su propia línea: está dentro del mismo volumen y queda cubierto por la raíz.

La opción `mountpoint` evita un error silencioso: si el disco no monta, el servidor no comparte la carpeta vacía del disco del sistema.

### 3.6 Cerrar el firewall

```bash
sudo ufw allow OpenSSH
sudo ufw allow from 172.16.235.129 to any port 2049 proto tcp
sudo ufw --force enable
```

| Elemento | Qué hace |
| --- | --- |
| `allow OpenSSH` | Permite administrar por SSH. Va primero para no quedar fuera |
| `from ... to any port 2049` | Solo el cliente llega al puerto NFS |
| `proto tcp` | Solo TCP |
| `--force enable` | Activa el firewall sin pedir confirmación |

**Punto de control**

```bash
sudo exportfs -v
sudo ss -tulpn
sudo ufw status numbered
```

- `ss -tulpn` lista puertos TCP (`-t`) y UDP (`-u`) en escucha (`-l`), con proceso (`-p`) y en números (`-n`).
- Debe aparecer `2049` en TCP y **no** debe aparecer `111`. El `2049` no muestra proceso porque lo atiende el kernel. SSH y el resolutor DNS local son normales.

---

## Fase 4: montar en el cliente

**Nodo: `srv-admin`**

### 4.1 Instalar el cliente y sincronizar el grupo

```bash
sudo apt update
sudo apt install -y nfs-common
sudo groupadd -g 2050 shared_apps
sudo usermod -aG shared_apps "$USER"
sudo usermod -aG shared_apps www-data
exit
```

- `nfs-common` contiene las herramientas para montar NFS.
- `$USER` es tu usuario actual.
- `exit` cierra la sesión. Los grupos nuevos se cargan al volver a entrar.

Vuelve a conectarte y comprueba:

```bash
id
```

Debe figurar `2050(shared_apps)`.

### 4.2 Montaje manual de prueba

Primero monto a mano. Si algo falla, el error se ve de inmediato y no queda nada persistente.

```bash
sudo mkdir -p /mnt/shared_assets
sudo mount -t nfs -o vers=4.2,proto=tcp,rw,hard,sync 172.16.235.130:/assets /mnt/shared_assets
findmnt /mnt/shared_assets
df -hT /mnt/shared_assets
```

| Elemento | Qué hace |
| --- | --- |
| `/mnt/shared_assets` | Carpeta local donde aparece el contenido remoto |
| `mount -t nfs` | Monta un sistema de archivos de tipo NFS |
| `vers=4.2` | Exige 4.2. Si el servidor no la ofrece, falla |
| `proto=tcp` | Transporte TCP |
| `rw` | Lectura y escritura |
| `hard` | Si el servidor no responde, reintenta indefinidamente |
| `sync` | Cada escritura se envía al servidor antes de devolver el control |
| `172.16.235.130:/assets` | Servidor y ruta **relativa a la pseudo-raíz** |
| `findmnt` | Muestra origen, destino y opciones efectivas |

La ruta es `:/assets` y no `:/srv/nfs_share/assets`, porque `fsid=0` convirtió `/srv/nfs_share` en `/`.

**Punto de control:** el tipo es `nfs4` y las opciones incluyen `vers=4.2` y `hard`.

### 4.3 Hacerlo persistente

```bash
sudo umount /mnt/shared_assets
echo "172.16.235.130:/assets  /mnt/shared_assets  nfs  vers=4.2,proto=tcp,rw,hard,sync,_netdev,nofail  0  0" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
findmnt /mnt/shared_assets
```

| Elemento | Qué hace |
| --- | --- |
| `umount` | Desmonta la prueba manual |
| `nfs` | Tipo en `fstab`. La versión se fija con `vers=4.2` |
| `_netdev` | Indica que el montaje necesita red, para ordenarlo correctamente |
| `nofail` | El arranque no falla si el servidor no está disponible |
| `0 0` | NFS no usa volcado ni `fsck` |

**Punto de control:** `findmnt` vuelve a mostrar el montaje.

---

## Fase 5: cargar contenido

### 5.1 Publicar archivos desde el cliente

**Nodo: `srv-admin`, con tu usuario normal (sin `sudo`)**

```bash
mkdir -p /mnt/shared_assets/site
cd /mnt/shared_assets/site

cat > index.html <<'EOF'
<!doctype html>
<html lang="es">
<head><meta charset="utf-8"><title>Laboratorio NFS</title></head>
<body>
  <h1>Contenido servido desde NFSv4.2</h1>
  <p>Este archivo vive en nfs-srv y lo publica srv-admin.</p>
</body>
</html>
EOF

echo '{"release":"v1","origen":"srv-admin"}' > release.json
dd if=/dev/urandom of=muestra.bin bs=1M count=20 status=progress
sha256sum index.html release.json muestra.bin > SHA256SUMS
ls -la
cd ~
```

| Elemento | Qué hace |
| --- | --- |
| `site/` | Subcarpeta que luego publicará Nginx |
| `index.html` | Página de prueba |
| `release.json` | Simula los datos de una versión desplegada |
| `dd` | Copia bloques de datos |
| `if=/dev/urandom` | Origen: bytes aleatorios |
| `of=muestra.bin` | Archivo de destino |
| `bs=1M count=20` | 20 bloques de 1 MiB |
| `status=progress` | Muestra el avance |
| `sha256sum` | Calcula la huella de cada archivo |
| `SHA256SUMS` | Lista de huellas para comprobar integridad |
| `ls -la` | Lista con detalle, incluidos los ocultos |
| `cd ~` | Sale del montaje para poder desmontarlo más adelante |

### 5.2 Comprobar en el servidor

**Nodo: `nfs-srv`**

```bash
cd /srv/nfs_share/assets/site
ls -la
sha256sum -c SHA256SUMS
cd ~
```

`-c` recalcula las huellas y las compara con la lista.

**Punto de control:** los tres archivos muestran `OK` (o `La suma coincide`, según el idioma), pertenecen al grupo `shared_apps` y tienen permisos `-rw-rw-r--`.

---

## Fase 6: acceder por HTTP

### 6.1 Instalar y configurar Nginx

**Nodo: `srv-admin`**

```bash
sudo apt install -y nginx
sudo ss -tlnp | grep ':8080' || echo "Puerto 8080 libre"
```

Si el puerto está ocupado, elige otro y úsalo en el resto de la fase.

```bash
sudo tee /etc/nginx/sites-available/shared-assets > /dev/null <<'EOF'
server {
    listen 8080;
    listen [::]:8080;
    server_name _;

    location = /healthz {
        default_type text/plain;
        return 200 "ok\n";
    }

    location /assets/ {
        alias /mnt/shared_assets/site/;
        index index.html;
    }
}
EOF

sudo ln -sfn /etc/nginx/sites-available/shared-assets /etc/nginx/sites-enabled/shared-assets
sudo nginx -t
sudo systemctl enable nginx
sudo systemctl restart nginx
sudo ufw allow from 172.16.235.0/24 to any port 8080 proto tcp
```

| Elemento | Qué hace |
| --- | --- |
| `sites-available/` | Sitios definidos |
| `sites-enabled/` | Sitios activos, mediante enlaces |
| `listen 8080` | Puerto en IPv4. `[::]:8080` es IPv6 |
| `server_name _` | Sitio genérico sin nombre de dominio |
| `location = /healthz` | Respuesta que no toca el disco. La uso en la prueba de caída |
| `location /assets/` | Rutas que se sirven desde NFS |
| `alias` | Traduce `/assets/` a la carpeta del montaje |
| `index` | Archivo por defecto |
| `ln -sfn` | Crea o reemplaza el enlace simbólico |
| `nginx -t` | Valida la sintaxis antes de aplicar |
| `restart nginx` | Recarga la configuración y los grupos de `www-data` |
| `ufw allow ... 8080` | Permite el acceso desde la red del laboratorio. Si UFW está inactivo en este nodo, la regla queda guardada |

### 6.2 Consumir el servicio

**Nodo: Mac**

```bash
curl -i http://172.16.235.129:8080/healthz
curl -i http://172.16.235.129:8080/assets/
curl http://172.16.235.129:8080/assets/release.json
```

`curl` hace la petición HTTP y `-i` incluye las cabeceras de respuesta. También puedes abrir `http://172.16.235.129:8080/assets/` en el navegador.

**Punto de control:** respuestas `200 OK` y el JSON de la versión `v1`.

### 6.3 Cambiar en origen y ver el efecto

**Nodo: `nfs-srv`**

```bash
echo '{"release":"v2","origen":"nfs-srv"}' | sudo tee /srv/nfs_share/assets/site/release.json
```

**Nodo: Mac**

```bash
curl http://172.16.235.129:8080/assets/release.json
```

Debe responder `v2` sin reiniciar nada. Si todavía ves `v1`, espera unos segundos: el cliente guarda en caché los atributos de los archivos y los revalida periódicamente.

---

## Fase 7: validar y romper

Aquí compruebas que el diseño hace lo que dice.

### 7.1 `root_squash`

**Nodo: `srv-admin`**

```bash
sudo touch /mnt/shared_assets/prueba_root.txt
```

**Resultado esperado:** `Permission denied`. El servidor trata a tu `root` como `nobody`, y `nobody` no tiene permiso de escritura sobre un directorio `2775`.

Para ver la conversión de identidad, crea una carpeta temporal abierta.

**Nodo: `nfs-srv`**

```bash
sudo mkdir /srv/nfs_share/assets/squash_demo
sudo chmod 1777 /srv/nfs_share/assets/squash_demo
```

`1777` permite escribir a cualquiera. El `1` (sticky bit) impide borrar archivos ajenos.

**Nodo: `srv-admin`**

```bash
sudo touch /mnt/shared_assets/squash_demo/prueba_root.txt
ls -ln /mnt/shared_assets/squash_demo/
```

`-n` muestra UID y GID numéricos. El dueño debe ser `65534`, nunca `0`.

**Nodo: `nfs-srv`**

```bash
sudo rm -r /srv/nfs_share/assets/squash_demo
```

`-r` borra el directorio con su contenido.

### 7.2 Escritura colaborativa

**Nodo: `srv-admin`**

```bash
echo "creado por $USER" > /mnt/shared_assets/colaboracion.txt
echo "agregado por www-data" | sudo -u www-data tee -a /mnt/shared_assets/colaboracion.txt
ls -l /mnt/shared_assets/colaboracion.txt
cat /mnt/shared_assets/colaboracion.txt
```

`sudo -u www-data` ejecuta como ese usuario.

**Resultado esperado:** dos líneas, grupo `shared_apps` y permisos `-rw-rw-r--`. Dos identidades distintas editaron el mismo archivo.

### 7.3 Persistencia tras reinicio

**Nodo: `nfs-srv`**

```bash
sudo reboot
```

Cuando vuelva:

```bash
findmnt /srv/nfs_share
systemctl is-active nfs-server
sudo exportfs -v
```

**Nodo: `srv-admin`**

```bash
sudo reboot
```

Cuando vuelva:

```bash
findmnt /mnt/shared_assets
curl http://localhost:8080/assets/release.json
```

**Resultado esperado:** todo está activo sin que hayas montado nada a mano.

### 7.4 Caída del servidor

```mermaid
sequenceDiagram
    autonumber
    participant P as Proceso en srv-admin
    participant C as Cliente NFS
    participant S as nfs-srv

    S--xS: se detiene nfs-server
    P->>C: escribir archivo
    C-xS: solicitud sin respuesta
    loop montaje hard
        C-xS: reintento
    end
    Note over P: proceso en espera, estado D
    S->>S: arranca nfs-server
    C->>S: reintento y recuperación de estado
    S-->>C: confirmación
    C-->>P: escritura completada
```

**Nodo: `nfs-srv`**

```bash
sudo systemctl stop nfs-server
```

**Nodo: `srv-admin`** (usa una sola terminal para todo el bloque)

```bash
nohup bash -c 'echo "escrito durante la caida" > /mnt/shared_assets/durante_caida.txt; date > /tmp/escritura_nfs.log' > /dev/null 2>&1 &
PID=$!
sleep 5
ps -o pid,stat,wchan:30,cmd -p "$PID"
curl --max-time 5 http://localhost:8080/healthz
```

| Elemento | Qué hace |
| --- | --- |
| `nohup` | El proceso sigue aunque cierres la terminal |
| `bash -c '...'` | Escribe en el montaje y, al terminar, anota la hora en `/tmp` |
| `2>&1` | Envía los errores al mismo destino que la salida |
| `&` | Ejecuta en segundo plano |
| `$!` | PID del último proceso en segundo plano |
| `sleep 5` | Espera cinco segundos |
| `ps -o` | Muestra PID, estado, función del kernel donde espera y comando |
| `--max-time 5` | `curl` abandona a los cinco segundos |

**Resultado esperado:** el proceso aparece en estado `D` (espera ininterrumpible) y `/healthz` responde `ok`. Nginx sigue vivo, pero las peticiones a `/assets/` pueden quedarse esperando o responder desde caché.

**Nodo: `nfs-srv`**

```bash
sudo systemctl start nfs-server
```

**Nodo: `srv-admin`**

```bash
wait "$PID"
cat /tmp/escritura_nfs.log
cat /mnt/shared_assets/durante_caida.txt
```

`wait` espera a que el proceso termine. Puede tardar un par de minutos: NFSv4 abre un periodo de gracia para que los clientes recuperen su estado, y el cliente espacia sus reintentos.

**Resultado esperado:** la escritura se completa sin desmontar ni reiniciar.

Pregunta para la clase: con `soft`, la operación habría devuelto un error pasado cierto tiempo. ¿Tu aplicación sabe qué hacer con una escritura a medias?

---

## Fase 8: observar y diagnosticar

### Comandos de observación

| Objetivo | Nodo | Comando |
| --- | --- | --- |
| Exportaciones y opciones reales | `nfs-srv` | `sudo exportfs -v` |
| Conexiones al puerto NFS | `nfs-srv` | `sudo ss -tn state established '( sport = :2049 )'` |
| Clientes NFSv4 registrados | `nfs-srv` | `sudo sh -c 'cat /proc/fs/nfsd/clients/*/info'` |
| Operaciones atendidas | `nfs-srv` | `sudo nfsstat -s` |
| Registro del servicio | `nfs-srv` | `sudo journalctl -u nfs-server -b` |
| Opciones efectivas del montaje | `srv-admin` | `nfsstat -m` |
| Llamadas RPC y retransmisiones | `srv-admin` | `nfsstat -c` |
| Estadísticas por montaje | `srv-admin` | `mountstats /mnt/shared_assets` |
| Mensajes del kernel | `srv-admin` | `sudo dmesg \| grep -i nfs` |

- En `ss`, `-t` es TCP, `-n` muestra números y el filtro limita al puerto local 2049.
- En `nfsstat`, `-s` es servidor, `-c` cliente y `-m` montajes.
- En `journalctl`, `-u` filtra por servicio y `-b` por el arranque actual.

### Errores frecuentes

| Síntoma | Revisa |
| --- | --- |
| `access denied by server` | La IP del cliente en `/etc/exports` y que `/srv/nfs_share` esté montado |
| `No such file or directory` al montar | La ruta debe ser `:/assets` |
| `Protocol not supported` | `/proc/fs/nfsd/versions` y la opción `vers=4.2` |
| El montaje se queda esperando | `systemctl is-active nfs-server`, `sudo ufw status` y `ping` |
| `Permission denied` con usuario normal | `id` en **ambos** nodos, UID iguales, permisos `2775`. Luego `sudo exportfs -f` en el servidor |
| `Stale file handle` | Se reemplazó la exportación o el disco. Desmonta y vuelve a montar |
| Nginx responde `403` | Permisos de `site/` y que exista `index.html` |
| Nginx responde `404` | `findmnt /mnt/shared_assets` y la ruta del `alias` |

### Desmontaje cuando el servidor no vuelve

```bash
sudo umount -f /mnt/shared_assets
sudo umount -l /mnt/shared_assets
```

`-f` fuerza el desmontaje. `-l` (lazy) desconecta la carpeta ahora y limpia cuando deja de estar en uso. Úsalo como último recurso: las escrituras pendientes pueden perderse.

---

## Fase 9: destruir el laboratorio

Primero el cliente, después el servidor. Estos comandos borran datos.

### 9.1 Cliente

**Nodo: `srv-admin`**

```bash
cd ~
sudo rm -f /etc/nginx/sites-enabled/shared-assets /etc/nginx/sites-available/shared-assets
sudo nginx -t && sudo systemctl reload nginx
sudo ufw delete allow from 172.16.235.0/24 to any port 8080 proto tcp
sudo umount /mnt/shared_assets
sudo sed -i.bak '\#/mnt/shared_assets#d' /etc/fstab
sudo systemctl daemon-reload
sudo rmdir /mnt/shared_assets
sudo gpasswd -d "$USER" shared_apps
sudo gpasswd -d www-data shared_apps
sudo groupdel shared_apps
rm -f /tmp/escritura_nfs.log
```

| Elemento | Qué hace |
| --- | --- |
| `reload nginx` | Aplica la configuración sin cortar el servicio |
| `ufw delete` | Elimina la regla indicada |
| `sed -i.bak '\#…#d'` | Borra la línea que contiene la ruta y guarda copia en `fstab.bak` |
| `rmdir` | Borra el directorio solo si está vacío |
| `gpasswd -d` | Saca al usuario del grupo |
| `groupdel` | Elimina el grupo |

Los paquetes `nginx` y `nfs-common` quedan instalados, porque `srv-admin` puede estar usándolos en otros laboratorios.

### 9.2 Servidor

**Nodo: `nfs-srv`**

```bash
sudo exportfs -ua
sudo systemctl disable --now nfs-server
sudo truncate -s 0 /etc/exports
sudo rm -f /etc/nfs.conf.d/99-lab-nfsv42.conf
sudo systemctl unmask rpcbind.service rpcbind.socket rpc-statd.service
sudo ufw delete allow from 172.16.235.129 to any port 2049 proto tcp

PART=$(findmnt -no SOURCE /srv/nfs_share)
echo "Se borrará: $PART"
```

Confirma que es la partición del disco de 4 GB.

```bash
sudo umount /srv/nfs_share
sudo sed -i.bak '\#/srv/nfs_share#d' /etc/fstab
sudo systemctl daemon-reload
sudo wipefs -a "$PART"
sudo rmdir /srv/nfs_share
sudo gpasswd -d "$(id -nu 1000)" shared_apps
sudo gpasswd -d www-data shared_apps
sudo groupdel shared_apps
```

| Elemento | Qué hace |
| --- | --- |
| `exportfs -ua` | Retira todas las exportaciones |
| `disable --now` | Detiene el servicio y evita que arranque |
| `truncate -s 0` | Deja el archivo vacío |
| `unmask` | Permite volver a usar los servicios |
| `findmnt -no SOURCE` | Devuelve el dispositivo montado en esa ruta |
| `wipefs -a` | Borra las firmas del sistema de archivos |

Si `nfs-srv` era exclusivo del laboratorio, basta con eliminar la VM desde VMware Fusion.

### 9.3 Volver a empezar

**Nodo: Mac**

```bash
ssh-keygen -R 172.16.235.130
```

`-R` elimina de `known_hosts` la llave del servidor anterior.

Si eliminaste la VM, comienza en la fase 1. Si la conservaste, retoma desde la fase 2. La fase 2.2 crea una tabla de particiones nueva sobre el disco, así que antes verifica con `lsblk` cuál es.

---

## Lista de cierre

- [ ] `nfs-srv` ofrece solo NFSv4.2 y no escucha en el puerto 111.
- [ ] El disco XFS monta solo después de reiniciar.
- [ ] `root` del cliente no puede escribir como `root`.
- [ ] El usuario normal y `www-data` editan el mismo archivo.
- [ ] El contenido se ve desde el Mac por HTTP.
- [ ] La escritura iniciada durante la caída se completó al volver el servidor.
- [ ] Puedes explicar por qué cada opción de `/etc/exports` y `/etc/fstab` está ahí.
