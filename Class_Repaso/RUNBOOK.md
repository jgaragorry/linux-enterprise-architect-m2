# Runbook: disco dedicado, Nginx, SFTP enjaulado y cuotas

![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-servidor_web-009639?style=flat-square&logo=nginx&logoColor=white)
![OpenSSH](https://img.shields.io/badge/OpenSSH-internal--sftp-0A66C2?style=flat-square&logo=openssh&logoColor=white)
![ext4](https://img.shields.io/badge/ext4-cuotas_de_usuario_y_grupo-4B5563?style=flat-square)

Este documento es la guía de ejecución. Se sigue en orden, de la fase 0 a la fase 8. Cada fase tiene un objetivo, los comandos exactos, la explicación de cada uno y una verificación. Si la verificación no da lo esperado, no avanzo.

## Convenciones

* El disco vacío de 4 GB aparece aquí como `/dev/sdb` y su partición como `/dev/sdb1`. Si en la VM tiene otro nombre, lo reemplazo en todos los comandos.
* Los comandos con `sudo` modifican el sistema. Los demás solo leen.
* Las copias de respaldo llevan el sufijo `.bak.lab`. Las uso en la fase 8 para restaurar.
* Las contraseñas del laboratorio son didácticas. En un entorno real se usan claves SSH o contraseñas generadas.

## Orden de ejecución

```mermaid
flowchart LR
    F0["0 Preparar"] --> F1["1 Diagnóstico"] --> F2["2 Paquetes"] --> F3["3 Disco y montaje"]
    F3 --> F4["4 Nginx"] --> F5["5 SFTP"] --> F6["6 Cuotas"] --> F7["7 Pruebas"] --> F8["8 Destrucción"]
```

---

## Fase 0: Preparar la máquina virtual

Objetivo: tener un punto de retorno y un disco adicional vacío visible dentro de Ubuntu.

### 0.1 Tomar un snapshot

En VMware: menú de la VM, Snapshot, Take Snapshot. Nombre sugerido: `antes-del-lab`.

Por qué: es la forma más rápida de volver al inicio. Si algo sale mal en el particionado, no tengo que arreglar nada a mano.

### 0.2 Agregar el disco adicional

Con la VM apagada: Settings, Add, Hard Disk, tipo SCSI, tamaño 4 GB, y dejarlo como archivo único. Luego encender la VM.

Por qué: el disco nuevo es la pieza central del laboratorio. Lo agrego antes del snapshot final si quiero que la reversión lo conserve vacío.

### 0.3 Confirmar sistema y permisos

```bash
cat /etc/os-release
sudo -v
```

* `cat /etc/os-release`: muestra la distribución y la versión. Espero ver Ubuntu 24.04.
* `sudo -v`: pide la contraseña y renueva el permiso de `sudo` sin ejecutar ningún comando. Si falla, esa cuenta no puede continuar el laboratorio.

Verificación: la versión es Ubuntu 24.04 y `sudo -v` no da error.

---

## Fase 1: Diagnóstico de discos e inodos

Objetivo: identificar sin dudas cuál es el disco del sistema y cuál es el disco vacío, antes de ejecutar cualquier comando que escriba.

### 1.1 Ver discos y sistemas de archivos

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
df -hT
df -i /
```

* `lsblk`: lista los dispositivos de bloque en forma de árbol. `-o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT` elige las columnas: nombre, tamaño, tipo (disk o part), tipo de sistema de archivos y dónde está montado.
* `df -hT`: muestra el espacio de cada sistema de archivos montado. `-h` usa unidades legibles (MB, GB) y `-T` agrega el tipo.
* `df -i /`: muestra los inodos de `/`. `-i` cambia la columna de bloques por inodos usados y libres.

Qué mirar: el disco que tiene una partición montada en `/` es el del sistema y no se toca. El disco de 4 GB sin particiones ni punto de montaje es el nuestro.

Sobre los inodos: cada archivo o directorio consume un inodo, que es la ficha donde se guardan sus metadatos (dueño, permisos, fechas, ubicación de los bloques). Un sistema de archivos puede quedarse sin inodos aunque le sobre espacio. Por eso miro `df -i` desde el principio.

### 1.2 Confirmar que el disco está realmente vacío

```bash
sudo fdisk -l /dev/sdb
sudo wipefs /dev/sdb
```

* `fdisk -l /dev/sdb`: lista (`-l`) la tabla de particiones del disco. Debe indicar el tamaño de 4 GiB y ninguna partición.
* `wipefs /dev/sdb`: sin la opción `-a` solo muestra las firmas de sistema de archivos o de tabla de particiones que existan. No borra nada. Si no imprime nada, el disco está limpio.

Verificación: `fdisk -l` no muestra particiones y `wipefs` no imprime firmas.

---

## Fase 2: Instalar paquetes

Objetivo: instalar todo lo necesario antes de configurar.

```bash
sudo apt update
sudo apt install -y nginx quota openssh-server e2fsprogs util-linux
systemctl is-active nginx
systemctl is-active ssh
```

* `apt update`: descarga el índice actualizado de paquetes. No instala nada.
* `apt install -y`: instala los paquetes sin pedir confirmación (`-y`).
* `nginx`: el servidor web.
* `quota`: trae `quotacheck`, `quotaon`, `setquota` y `repquota`.
* `openssh-server`: el servicio SSH, que incluye el subsistema SFTP.
* `e2fsprogs`: trae `mkfs.ext4`, `tune2fs`, `chattr` y `lsattr`.
* `util-linux`: trae `lsblk`, `fdisk`, `findmnt` y `mount`. Ya viene instalado, pero lo dejo explícito.
* `systemctl is-active <servicio>`: imprime `active` si el servicio está corriendo.

Verificación: los dos `systemctl is-active` responden `active`. El servicio de OpenSSH en Ubuntu se llama `ssh`, no `sshd`.

---

## Fase 3: Partición, sistema de archivos y montaje persistente

Objetivo: pasar de un disco crudo a un directorio utilizable que se monte solo en cada arranque.

El camino es siempre el mismo y conviene aprenderlo como una secuencia: disco, tabla de particiones, partición, sistema de archivos, punto de montaje, entrada en `/etc/fstab`.

### 3.1 Crear la partición

```bash
sudo fdisk /dev/sdb
```

Dentro de `fdisk` escribo estas teclas, una por una, con Enter:

| Tecla | Qué hace |
|-------|----------|
| `o` | Crea una tabla de particiones nueva y vacía de tipo DOS (MBR) |
| `n` | Crea una partición nueva |
| `p` | La define como primaria |
| `1` | Le asigna el número 1, es decir `/dev/sdb1` |
| Enter | Acepta el primer sector por defecto |
| Enter | Acepta el último sector por defecto, que usa todo el disco |
| `w` | Escribe los cambios en el disco y sale |

Hasta que no escribo `w`, nada se graba. Si me equivoco antes, salgo con `q` y empiezo de nuevo.

Luego aviso al kernel:

```bash
sudo partprobe /dev/sdb
lsblk -f /dev/sdb
```

* `partprobe`: le pide al kernel que vuelva a leer la tabla de particiones sin reiniciar.
* `lsblk -f`: muestra la información de sistema de archivos del disco (FSTYPE, LABEL, UUID, MOUNTPOINT).

Verificación: aparece `sdb1`. Todavía no tiene FSTYPE porque no tiene sistema de archivos.

### 3.2 Crear el sistema de archivos ext4

```bash
sudo mkfs.ext4 -L WEBDATA /dev/sdb1
sudo tune2fs -l /dev/sdb1 | grep -E "Filesystem volume name|Filesystem UUID|Block size|Inode count"
```

* `mkfs.ext4`: crea un sistema de archivos ext4. `-L WEBDATA` le pone la etiqueta `WEBDATA`.
* `tune2fs -l`: muestra (`-l`) los datos del superbloque, que es la zona donde ext4 guarda su configuración.
* `grep -E "a|b|c"`: filtra con expresión regular extendida. El `|` significa "esto o esto otro".

Por qué ext4: tiene journaling (si se corta la luz, se recupera sin corrupción), es estable y soporta cuotas de usuario y de grupo sin configuración adicional.

Verificación: se ven el nombre `WEBDATA`, un UUID, el tamaño de bloque (normalmente 4096) y la cantidad total de inodos. Ese número es el límite de archivos que cabrán en el disco.

### 3.3 Crear el punto de montaje y respaldar fstab

```bash
sudo mkdir -p /srv/webdata
sudo cp /etc/fstab /etc/fstab.bak.lab
```

* `mkdir -p`: crea el directorio y sus padres, y no da error si ya existe.
* `/srv`: el directorio que el estándar de Linux reserva para datos que sirve el sistema, como webs o FTP.
* `cp /etc/fstab /etc/fstab.bak.lab`: copia de seguridad. Un error en `fstab` puede impedir el arranque, así que respaldo siempre antes de tocarlo.

### 3.4 Registrar el montaje en /etc/fstab

```bash
UUID_WEB=$(sudo blkid -s UUID -o value /dev/sdb1)
echo "UUID=$UUID_WEB  /srv/webdata  ext4  defaults,usrquota,grpquota,nofail  0  2" | sudo tee -a /etc/fstab
tail -n 3 /etc/fstab
```

* `blkid -s UUID -o value /dev/sdb1`: imprime solo el UUID (`-s UUID`) y sin el formato `UUID="..."` (`-o value`). Lo guardo en la variable `UUID_WEB` para no copiarlo a mano y evitar errores de tipeo.
* `echo "..." | sudo tee -a`: agrega (`-a`, append) la línea al final del archivo. Uso `tee` porque la redirección `>>` no hereda el `sudo`.
* `tail -n 3`: muestra las últimas tres líneas para comprobar que se agregó.

La línea de `/etc/fstab` tiene seis campos:

| Campo | Valor | Significado |
|-------|-------|-------------|
| 1 | `UUID=...` | Identifica la partición por su UUID. La letra del disco (`sdb`) puede cambiar entre arranques, el UUID no |
| 2 | `/srv/webdata` | Dónde se monta |
| 3 | `ext4` | Tipo de sistema de archivos |
| 4 | `defaults,usrquota,grpquota,nofail` | Opciones de montaje |
| 5 | `0` | `dump`: 0 significa que no se respalda con esa herramienta |
| 6 | `2` | `pass`: orden de revisión con `fsck` en el arranque. `1` es solo para `/`, `2` para el resto, `0` para no revisar |

Opciones del campo 4:

* `defaults`: conjunto estándar (`rw`, `suid`, `dev`, `exec`, `auto`, `nouser`, `async`).
* `usrquota`: habilita cuotas por usuario.
* `grpquota`: habilita cuotas por grupo.
* `nofail`: si el disco no está presente, el arranque continúa en vez de caer al modo de emergencia.

### 3.5 Montar y validar

```bash
sudo systemctl daemon-reload
sudo mount -a
sudo findmnt --verify
df -hT /srv/webdata
findmnt -no OPTIONS /srv/webdata
```

* `daemon-reload`: systemd genera unidades de montaje a partir de `fstab`. Este comando le avisa que el archivo cambió.
* `mount -a`: monta todo lo de `fstab` que aún no esté montado. Si hay un error en mi línea, aparece ahora y no en el próximo arranque.
* `findmnt --verify`: revisa `fstab` y reporta errores de sintaxis o dispositivos inexistentes.
* `df -hT /srv/webdata`: confirma el tamaño y el tipo.
* `findmnt -no OPTIONS`: muestra solo (`-n` sin encabezado, `-o OPTIONS`) las opciones con las que quedó montado.

Verificación: `df` muestra `/dev/sdb1` de tipo `ext4` en `/srv/webdata`, y las opciones incluyen `usrquota` y `grpquota`.

---

## Fase 4: Nginx sirviendo desde el disco dedicado

Objetivo: que el contenido web viva en `/srv/webdata/html`.

### 4.1 Crear directorios y contenido

```bash
sudo mkdir -p /srv/webdata/html /srv/webdata/chroot
echo "<h1>Servidor web en disco dedicado (/srv/webdata): operativo</h1>" | sudo tee /srv/webdata/html/index.html >/dev/null
sudo chown -R www-data:www-data /srv/webdata/html
sudo chmod -R 0755 /srv/webdata/html
cat /srv/webdata/html/index.html
```

* `mkdir -p`: crea los dos directorios de una vez. `html` es para la web y `chroot` para las jaulas SFTP de la fase 5.
* `tee ... >/dev/null`: escribe el archivo con permisos de root y descarta la salida que `tee` imprimiría en pantalla.
* `chown -R www-data:www-data`: cambia dueño y grupo de forma recursiva (`-R`). `www-data` es el usuario con el que Nginx ejecuta sus procesos.
* `chmod -R 0755`: dueño lee, escribe y entra; grupo y otros leen y entran. Los directorios necesitan `x` para poder atravesarse.

Un detalle que conviene entender: para que Nginx llegue a `index.html` necesita permiso de entrada (`x`) en cada directorio del camino: `/srv`, `/srv/webdata` y `/srv/webdata/html`. Con root y 0755 en los dos primeros, ya lo tiene.

### 4.2 Configurar el sitio y recargar

```bash
sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.bak.lab
sudo tee /etc/nginx/sites-available/default >/dev/null <<'EOF'
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    root /srv/webdata/html;
    index index.html index.htm;

    server_name _;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
sudo nginx -t
sudo systemctl reload nginx
curl -s http://localhost
```

Cada línea del archivo:

* `listen 80 default_server`: escucha en el puerto 80 IPv4 y atiende cualquier petición que no coincida con otro sitio.
* `listen [::]:80 default_server`: lo mismo para IPv6.
* `root /srv/webdata/html`: el directorio base de los archivos. Es el cambio central de esta fase.
* `index index.html index.htm`: qué archivo entrega cuando piden un directorio.
* `server_name _`: nombre comodín que no coincide con ningún dominio real.
* `location /`: reglas para todas las rutas.
* `try_files $uri $uri/ =404`: busca primero un archivo con esa ruta, luego un directorio, y si no existe responde 404.

Los comandos:

* `<<'EOF'`: bloque de texto literal. Las comillas simples en `'EOF'` evitan que la shell interprete `$uri`.
* `nginx -t`: prueba la sintaxis de la configuración sin aplicarla.
* `systemctl reload nginx`: aplica la configuración nueva sin cortar conexiones activas.
* `curl -s`: pide la página en modo silencioso, sin barra de progreso.

Verificación: `curl` devuelve el `<h1>` escrito. Desde el anfitrión, abro `http://IP-DE-LA-VM` en el navegador. La IP la veo en la VM con `ip -br a`.

---

## Fase 5: Usuarios SFTP enjaulados

Objetivo: que `webpub01` y `webpub02` puedan subir archivos a su propia carpeta y no puedan hacer nada más.

### Cómo funciona la jaula

`ChrootDirectory` hace que, al iniciar sesión, el directorio indicado pase a ser la raíz `/` del usuario. No puede subir por encima. OpenSSH exige una regla estricta: todo el camino hasta la jaula debe pertenecer a root y no ser escribible por nadie más. Por eso la raíz de la jaula es de root y el usuario solo escribe en una subcarpeta.

```mermaid
flowchart TD
    A["/srv/webdata<br/>root:root 0755"] --> B["/srv/webdata/chroot<br/>root:root 0755"]
    B --> C["/srv/webdata/chroot/webpub01<br/>root:root 0755<br/>RAIZ DE LA JAULA"]
    C --> D["releases<br/>root:webeditors 2770<br/>el usuario escribe aqui"]
```

### 5.1 Crear grupo, usuarios y directorios

```bash
sudo groupadd -f webeditors

for u in webpub01 webpub02; do
  sudo mkdir -p "/srv/webdata/chroot/$u/releases"
  sudo useradd -M -d / -s /usr/sbin/nologin -G webeditors "$u"
  echo "$u:ClaveWeb2026!" | sudo chpasswd
  sudo chown root:root "/srv/webdata/chroot/$u"
  sudo chmod 0755 "/srv/webdata/chroot/$u"
  sudo chown root:webeditors "/srv/webdata/chroot/$u/releases"
  sudo chmod 2770 "/srv/webdata/chroot/$u/releases"
done

sudo chown root:root /srv/webdata /srv/webdata/chroot
sudo chmod 0755 /srv/webdata /srv/webdata/chroot
```

* `groupadd -f webeditors`: crea el grupo. `-f` evita el error si ya existe.
* `for u in ...; do ... done`: repite el bloque para cada usuario. `$u` toma el valor `webpub01` y luego `webpub02`.
* `mkdir -p`: crea la jaula y la carpeta `releases` en un solo paso.
* `useradd`: crea el usuario.
  * `-M`: no crea directorio home. Ya creé la jaula yo mismo, con los permisos exactos.
  * `-d /`: el home es `/`. Como la jaula convierte su carpeta en `/`, el usuario entra directo a la raíz de su jaula.
  * `-s /usr/sbin/nologin`: shell que rechaza inicios de sesión interactivos. SFTP sigue funcionando porque `internal-sftp` no usa la shell.
  * `-G webeditors`: lo agrega al grupo secundario `webeditors`.
* `chpasswd`: lee líneas `usuario:contraseña` desde la entrada estándar y asigna la contraseña.
* `chown root:root` y `chmod 0755` en la jaula: exigencia de OpenSSH, explicada arriba.
* `chown root:webeditors` en `releases`: el grupo del directorio es `webeditors`.
* `chmod 2770` en `releases`: tiene tres partes.
  * El `2` activa el bit setgid: todo archivo creado ahí hereda el grupo `webeditors`, sin importar quién lo cree. Esto es lo que hace que la cuota de grupo funcione en la fase 6.
  * El primer `7`: root lee, escribe y entra.
  * El segundo `7`: el grupo `webeditors` lee, escribe y entra.
  * El `0`: otros no tienen ningún permiso.
* Los dos `chown` y `chmod` finales: aseguran que `/srv/webdata` y `/srv/webdata/chroot` también sean de root y no escribibles por otros.

Verificación:

```bash
getent group webeditors
ls -ld /srv/webdata /srv/webdata/chroot /srv/webdata/chroot/webpub01 /srv/webdata/chroot/webpub01/releases
```

`getent group` lista los miembros del grupo. `ls -ld` muestra los permisos del directorio en sí y no de su contenido (`-d`). En `releases` debe verse `drwxrws---`: la `s` en la posición del grupo es el setgid.

### 5.2 Configurar OpenSSH

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.lab
sudo tee -a /etc/ssh/sshd_config >/dev/null <<'EOF'

Match Group webeditors
    ChrootDirectory /srv/webdata/chroot/%u
    ForceCommand internal-sftp
    PasswordAuthentication yes
    PermitTTY no
    AllowTcpForwarding no
    X11Forwarding no
EOF
sudo sshd -t
sudo systemctl restart ssh
systemctl is-active ssh
```

* `tee -a`: agrega el bloque al final del archivo. Tiene que ir al final porque `Match` aplica a todo lo que sigue hasta otro `Match` o el fin del archivo.
* `Match Group webeditors`: las directivas siguientes solo valen para miembros de ese grupo. Los demás usuarios no cambian.
* `ChrootDirectory /srv/webdata/chroot/%u`: la jaula. `%u` se reemplaza por el nombre del usuario que inicia sesión.
* `ForceCommand internal-sftp`: ignora lo que el cliente pida ejecutar y fuerza el servidor SFTP interno. Este modo no necesita binarios ni dispositivos dentro de la jaula.
* `PasswordAuthentication yes`: permite contraseña para este grupo. En Ubuntu, algunos archivos de `/etc/ssh/sshd_config.d/` la desactivan, y esta línea dentro del `Match` lo corrige solo para estos usuarios.
* `PermitTTY no`: no asigna terminal.
* `AllowTcpForwarding no`: impide usar la conexión como túnel hacia otros puertos.
* `X11Forwarding no`: impide el reenvío de interfaz gráfica.
* `sshd -t`: valida la sintaxis. Si imprime un error, no reinicio y lo corrijo primero.
* `systemctl restart ssh`: aplica los cambios.

Verificación: `sshd -t` no imprime nada y `systemctl is-active ssh` devuelve `active`.

---

## Fase 6: Cuotas por usuario y por grupo

Objetivo: limitar cuánto espacio puede ocupar cada usuario y el grupo completo.

### 6.1 Cargar el módulo del kernel

```bash
sudo modprobe quota_v2
lsmod | grep quota
```

* `modprobe quota_v2`: carga el módulo del kernel que implementa el formato de cuotas.
* `lsmod | grep quota`: lista los módulos cargados y filtra los de cuotas.

Si `modprobe` dice que no encuentra el módulo, es porque el kernel instalado no lo trae. Se resuelve con:

```bash
sudo apt install -y linux-modules-extra-$(uname -r)
sudo modprobe quota_v2
```

`uname -r` imprime la versión del kernel en uso, y el paquete extra debe coincidir con ella.

### 6.2 Inicializar y activar

```bash
sudo quotacheck -cugmv /srv/webdata
sudo quotaon -uvg /srv/webdata
sudo quotaon -pa
```

* `quotacheck`: recorre el sistema de archivos y crea las bases de datos de cuotas.
  * `-c`: crea los archivos nuevos (`aquota.user` y `aquota.group`).
  * `-u`: para usuarios.
  * `-g`: para grupos.
  * `-m`: no intenta remontar en solo lectura, algo que fallaría con el disco en uso.
  * `-v`: modo detallado.
* `quotaon -uvg`: activa el cumplimiento de las cuotas de usuario (`-u`) y de grupo (`-g`), con mensajes (`-v`).
* `quotaon -pa`: imprime (`-p`) el estado de cuotas de todos los sistemas de archivos (`-a`).

La diferencia entre las dos cosas importa. Las opciones de `fstab` le dicen al sistema que ese montaje admite cuotas. `quotacheck` crea las bases de datos y `quotaon` las enciende. Sin los tres pasos no se aplica ningún límite.

Verificación: `quotaon -pa` muestra `user quota on` y `group quota on` para `/srv/webdata`.

### 6.3 Asignar límites

```bash
for u in webpub01 webpub02; do
  sudo setquota -u "$u" 409600 512000 0 0 /srv/webdata
done

sudo setquota -g webeditors 1572864 2097152 0 0 /srv/webdata
sudo repquota -ugs /srv/webdata
```

Formato: `setquota -u|-g NOMBRE soft_bloques hard_bloques soft_inodos hard_inodos SISTEMA`

* Los bloques se expresan en KiB. 1 MB equivale a 1024 KiB.
* `0` en inodos significa sin límite.
* Soft (límite blando): se puede superar durante un período de gracia (7 días por defecto), y después se bloquea.
* Hard (límite duro): no se puede superar nunca. La escritura falla de inmediato.

Los valores:

| Quién | Soft | Hard | Cálculo |
|-------|------|------|---------|
| webpub01 y webpub02 | 409600 KiB (400 MB) | 512000 KiB (500 MB) | 400 x 1024 y 500 x 1024 |
| webeditors | 1572864 KiB (1.5 GB) | 2097152 KiB (2 GB) | 1.5 x 1024 x 1024 y 2 x 1024 x 1024 |

`repquota -ugs`: reporta cuotas de usuarios (`-u`) y grupos (`-g`) con unidades legibles (`-s`).

Verificación: `repquota` lista a `webpub01`, `webpub02` y `webeditors` con los límites configurados.

---

## Fase 7: Pruebas

Objetivo: comprobar con hechos cada decisión de las fases anteriores.

### 7.1 La jaula funciona

```bash
sftp webpub01@localhost
```

Dentro de `sftp>`:

```text
pwd
ls
cd /
ls
cd releases
exit
```

* `sftp usuario@host`: abre una sesión SFTP interactiva. Pide la contraseña (`ClaveWeb2026!`).
* `pwd`: muestra el directorio remoto actual. Debe ser `/`, que en realidad es `/srv/webdata/chroot/webpub01`.
* `ls`: solo se ve `releases`. No hay `/etc`, ni `/home`, ni nada más.

Ahora compruebo que no hay shell:

```bash
ssh webpub01@localhost
```

Debe rechazar la sesión con un mensaje como `This service allows sftp connections only.`

### 7.2 Subida normal y herencia de grupo

```bash
echo "contenido de prueba" > /tmp/hola.txt
sftp webpub01@localhost
```

Dentro de `sftp>`:

```text
cd releases
put /tmp/hola.txt
ls -l
exit
```

Luego, desde la sesión normal de la VM:

```bash
ls -l /srv/webdata/chroot/webpub01/releases
sudo repquota -ugs /srv/webdata
```

* `put archivo`: sube un archivo local al directorio remoto actual.
* En `ls -l` debe verse el dueño `webpub01` y el grupo `webeditors`. El grupo viene del setgid de la fase 5.
* `repquota` ya muestra algo de consumo para `webpub01` y para `webeditors`.

### 7.3 El límite duro de usuario detiene la subida

```bash
df -h /tmp
dd if=/dev/zero of=/tmp/prueba_550m.bin bs=1M count=550
sftp webpub01@localhost
```

Dentro de `sftp>`:

```text
cd releases
put /tmp/prueba_550m.bin
exit
```

Luego:

```bash
sudo repquota -ugs /srv/webdata
ls -lh /srv/webdata/chroot/webpub01/releases
rm -f /tmp/prueba_550m.bin
```

* `df -h /tmp`: verifico antes que hay al menos 550 MB libres donde voy a crear el archivo.
* `dd`: copia datos en bloques. `if=/dev/zero` es el origen (una fuente infinita de ceros), `of=` es el destino, `bs=1M` define bloques de 1 MB y `count=550` repite 550 veces.
* Para el límite duro de 500 MB, la transferencia se corta antes de llegar a 550 MB y sftp reporta un fallo de escritura. El mensaje exacto depende del cliente, y puede ser genérico.
* Lo que confirma el límite es `repquota`: el uso de `webpub01` queda en el hard (500 MB), y el archivo subido queda truncado.
* `rm -f`: borra el archivo de prueba sin preguntar y sin error si no existe.

### 7.4 Cuota de grupo

Con límites por usuario de 500 MB, dos usuarios suman como máximo 1 GB, y el límite del grupo está en 1.5 GB. Nunca se alcanza con estos números. Para verlo funcionar, bajo temporalmente el grupo por debajo de la suma de los usuarios:

```bash
sudo setquota -g webeditors 614400 716800 0 0 /srv/webdata
sudo repquota -gs /srv/webdata
```

Esto fija el grupo en 600 MB (soft) y 700 MB (hard). Ahora subo con `webpub01` un archivo de unos 400 MB y con `webpub02` otro de 400 MB, como en la prueba anterior pero con otro tamaño. El segundo `put` debe fallar al cruzar los 700 MB del grupo, aunque `webpub02` esté lejos de sus 500 MB personales.

```bash
sudo repquota -ugs /srv/webdata
```

Al terminar, restauro los valores originales:

```bash
sudo setquota -g webeditors 1572864 2097152 0 0 /srv/webdata
```

Esto muestra que se aplica el límite más restrictivo de los dos: el del usuario o el del grupo.

### 7.5 Archivo append-only con chattr

```bash
echo "release v1.0" | sudo tee /srv/webdata/html/version.txt >/dev/null
sudo chattr +a /srv/webdata/html/version.txt
lsattr /srv/webdata/html/version.txt
echo "otra linea" | sudo tee -a /srv/webdata/html/version.txt
echo "sobrescribo" | sudo tee /srv/webdata/html/version.txt
sudo rm /srv/webdata/html/version.txt
```

* `chattr +a`: agrega (`+`) el atributo `a` (append-only) al inodo. Solo se puede agregar al final del archivo.
* `lsattr`: lista los atributos del inodo. Debe aparecer una `a`.
* La línea con `tee -a` funciona porque agrega al final.
* La línea con `tee` sin `-a` falla porque intenta sobrescribir.
* El `rm` falla con `Operation not permitted`, incluso siendo root.

Este atributo vive en el inodo, no en los permisos. Por eso protege hasta de root, hasta que alguien ejecute `chattr -a`. Hay otro atributo, `+i` (inmutable), que además impide agregar contenido.

### 7.6 Auditar espacio e inodos

```bash
sudo du -sh /srv/webdata/*
df -hT /srv/webdata
df -i /srv/webdata
```

* `du -sh`: tamaño total (`-s`) en formato legible (`-h`) de cada elemento dentro de `/srv/webdata`.
* `df -hT`: bloques usados y libres del volumen.
* `df -i`: inodos usados y libres del volumen.

Los bloques y los inodos son dos recursos independientes. Para llenar el disco por inodos, basta con crear una enorme cantidad de archivos vacíos. Ahí se ve por qué `df -i` va en el diagnóstico.

---

## Fase 8: Destrucción del laboratorio

Objetivo: dejar la VM como al principio, deshaciendo todo en orden inverso al de la construcción.

Aquí empleo un criterio simple: primero deshago lo que depende de otras cosas y al final lo que sirve de base. Si en cambio quiero volver rápido, basta con revertir el snapshot de la fase 0.

### 8.1 Quitar el atributo append-only

```bash
sudo chattr -a /srv/webdata/html/version.txt
```

`chattr -a` quita el atributo. Sin este paso, no se puede borrar el archivo ni, más adelante, limpiar el disco por completo.

### 8.2 Restaurar Nginx

```bash
sudo cp /etc/nginx/sites-available/default.bak.lab /etc/nginx/sites-available/default
sudo nginx -t
sudo systemctl reload nginx
```

Hay que hacerlo antes de desmontar. Si no, Nginx quedaría apuntando a un directorio que desaparece.

### 8.3 Restaurar OpenSSH

```bash
sudo cp /etc/ssh/sshd_config.bak.lab /etc/ssh/sshd_config
sudo sshd -t
sudo systemctl restart ssh
```

Esto elimina el bloque `Match Group webeditors`.

### 8.4 Borrar usuarios y grupo

```bash
sudo userdel webpub01
sudo userdel webpub02
sudo groupdel webeditors
getent passwd webpub01 webpub02
getent group webeditors
```

* `userdel` sin `-r`: borra la cuenta sin intentar eliminar el home. No hace falta, porque el home era `/` y los datos están en el disco que voy a limpiar.
* `groupdel`: elimina el grupo. Se hace después de los usuarios.
* Los dos `getent` no deben imprimir nada.

### 8.5 Apagar cuotas y desmontar

```bash
sudo quotaoff -ugv /srv/webdata
sudo umount /srv/webdata
```

* `quotaoff -ugv`: apaga las cuotas de usuario y grupo.
* `umount`: desmonta el volumen. Si dice `target is busy`, hay alguna terminal parada en ese directorio. Salgo de él con `cd ~` y repito.

### 8.6 Limpiar fstab

```bash
sudo sed -i '\|/srv/webdata|d' /etc/fstab
sudo findmnt --verify
```

* `sed -i`: edita el archivo en el lugar.
* `\|/srv/webdata|d`: borra las líneas que contienen `/srv/webdata`. Usar `|` como delimitador permite escribir la barra sin escaparla.

Si prefiero restaurar el respaldo completo: `sudo cp /etc/fstab.bak.lab /etc/fstab`.

### 8.7 Borrar la partición y las firmas

```bash
sudo wipefs -a /dev/sdb1
sudo wipefs -a /dev/sdb
sudo partprobe /dev/sdb
sudo rmdir /srv/webdata
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
```

* `wipefs -a`: borra todas (`-a`) las firmas del dispositivo, lo que hace que el sistema deje de reconocer el sistema de archivos y la tabla de particiones. Es un comando destructivo, y antes de ejecutarlo confirmo en `lsblk` que `/dev/sdb` es el disco correcto.
* `partprobe`: hace que el kernel relea el disco ya sin particiones.
* `rmdir`: elimina el directorio del punto de montaje, que debe estar vacío.

Verificación: `lsblk` muestra `/dev/sdb` sin particiones, igual que en la fase 1. Se puede empezar otra vez desde la fase 1.

Opcionalmente, si quiero dejar el sistema completamente limpio:

```bash
sudo apt remove -y nginx quota
```

Dejo `openssh-server` instalado porque suele ser el acceso que uso a la VM.
