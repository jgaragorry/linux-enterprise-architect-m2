# Runbook — Clase 07: Respaldos, retención y resiliencia de montajes en un servidor SFTP

![Ubuntu Server](https://img.shields.io/badge/Ubuntu_Server-26.04_LTS-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Fases](https://img.shields.io/badge/Fases-0_a_11-0A66C2?style=flat-square)

Este documento se sigue en orden. Cada fase empieza con el objetivo, sigue con los comandos exactos, explica qué hace cada comando, opción, archivo y directorio, y termina con una verificación. Si la verificación no da lo esperado, me detengo ahí y lo resuelvo antes de seguir: las fases posteriores dependen de las anteriores.

Lo que va en `MAYÚSCULAS` dentro de un comando es un valor que reemplazas por el tuyo.

**Fases**

- Bloque 1, preparación: Fase 0 a Fase 3
- Bloque 2, herramientas a mano: Fase 4 a Fase 7
- Bloque 3, automatización y operación: Fase 8 a Fase 11

---

## Fase 0: Acceso al servidor, paquetes y snapshot

**Objetivo:** entrar al servidor por SSH, confirmar que el estado heredado de las clases anteriores es el correcto, instalar lo que falte y sacar una foto de la VM a la que poder volver.

### 0.1 Obtener la IP de la VM

En la consola de VMware (la ventana de la VM), inicia sesión con tu usuario administrador y ejecuta:

```bash
ip -br address
```

- `ip`: herramienta de iproute2 para consultar y configurar la red.
- `-br` (brief): salida resumida, una línea por interfaz.
- `address`: muestra las direcciones IP de cada interfaz.

Anota la IP de la interfaz que no es `lo` (por ejemplo `ens33` o `ens160`).

### 0.2 Conectarse por SSH desde tu equipo

En tu equipo (no en la VM):

```bash
ssh ADMIN@IP_DEL_SERVIDOR
```

- `ssh`: cliente de Secure Shell.
- `ADMIN`: tu usuario administrador de la VM, el que tiene `sudo`. No uses un usuario SFTP: esos están enjaulados y no tienen shell.
- `IP_DEL_SERVIDOR`: la IP del paso anterior.

Desde aquí en adelante, todo se ejecuta en esta sesión SSH salvo que diga otra cosa. Trabajar por SSH y no en la consola de VMware permite copiar y pegar sin errores.

### 0.3 Definir las variables de sesión

```bash
export SFTP_USER="alumno1"
export UPLOAD_DIR="/srv/sftp/${SFTP_USER}/upload"
echo "Usuario SFTP: $SFTP_USER"
echo "Directorio de carga: $UPLOAD_DIR"
```

- `export`: crea la variable y la deja disponible para los procesos hijos de esta shell.
- `SFTP_USER`: reemplaza `alumno1` por uno de los usuarios SFTP que creaste en las clases anteriores.
- `UPLOAD_DIR`: la carpeta dentro de la jaula donde ese usuario sí puede escribir. En el curso la llamamos `upload`; si en tu servidor tiene otro nombre, ajústala aquí.
- `${SFTP_USER}`: las llaves delimitan el nombre de la variable dentro de un texto más largo.

Este bloque lo vuelves a pegar cada vez que abras una sesión SSH nueva o después de reiniciar.

### 0.4 Confirmar el estado heredado

```bash
findmnt /srv/sftp
ls -l /srv/sftp
sudo ls -ld "$UPLOAD_DIR"
sudo repquota -s /srv/sftp
```

- `findmnt /srv/sftp`: muestra si `/srv/sftp` es un punto de montaje, desde qué dispositivo y con qué opciones.
- `ls -l /srv/sftp`: lista las jaulas de los usuarios. En un chroot de OpenSSH, cada jaula debe pertenecer a `root` y no ser escribible por grupo ni por otros.
- `sudo ls -ld "$UPLOAD_DIR"`: `-d` muestra el directorio en sí y no su contenido. Aquí el dueño debe ser el usuario SFTP.
- `sudo repquota -s /srv/sftp`: reporte de cuotas del filesystem; `-s` muestra los tamaños en unidades legibles.

**Verificación:** `findmnt` devuelve una línea con un dispositivo (por ejemplo `/dev/sdb1`) y opciones que incluyen `usrquota` y `grpquota`; `UPLOAD_DIR` existe y pertenece a tu usuario SFTP; `repquota` lista usuarios sin errores.

### 0.5 Instalar y comprobar paquetes

```bash
sudo apt update
sudo apt install -y tar gzip rsync lsof parted cron logrotate
systemctl is-active cron
```

- `apt update`: refresca la lista de paquetes disponibles desde los repositorios.
- `apt install -y`: instala los paquetes indicados; `-y` responde "sí" a la confirmación.
- `tar`, `gzip`: empaquetado y compresión.
- `rsync`: sincronización de directorios.
- `lsof`: lista archivos abiertos por procesos.
- `parted`: particionado de discos.
- `cron`: el demonio que ejecuta tareas programadas.
- `logrotate`: rota y comprime logs.
- `systemctl is-active cron`: responde `active` si el servicio de cron está corriendo.

Si un paquete ya estaba instalado, `apt` lo informa y sigue; no es un error.

**Verificación:** `systemctl is-active cron` responde `active`.

### 0.6 Tomar un snapshot en VMware

En VMware, sobre la VM: **Snapshot > Take Snapshot** (en ESXi: **Actions > Snapshots > Take snapshot**). Nombre: `antes-clase07`.

Este snapshot es la red de seguridad de toda la clase. Si algo sale mal en la Fase 3 (la del arranque), se vuelve aquí en un minuto.

**Verificación:** el snapshot `antes-clase07` aparece en el administrador de snapshots.

---

## Fase 1: Cargar datos de prueba y acceder por SFTP

**Objetivo:** tener en `/srv/sftp` datos conocidos que después pueda respaldar, restaurar y comparar. Si respaldo un directorio vacío, no aprendo nada de la restauración.

### 1.1 Crear una estructura de datos dentro de la jaula

```bash
sudo mkdir -p "${UPLOAD_DIR}/lab07/docs" "${UPLOAD_DIR}/lab07/tmp"

for i in $(seq 1 20); do
  echo "Reporte $i generado el $(date '+%F %T')" | sudo tee "${UPLOAD_DIR}/lab07/docs/reporte_${i}.txt" >/dev/null
done

sudo dd if=/dev/urandom of="${UPLOAD_DIR}/lab07/datos_50M.bin" bs=1M count=50 status=progress
sudo touch "${UPLOAD_DIR}/lab07/tmp/sesion.tmp"
sudo chown -R "${SFTP_USER}:" "${UPLOAD_DIR}/lab07"
```

- `mkdir -p`: crea los directorios indicados y también los padres que falten; si ya existen, no da error.
- `lab07/`: carpeta propia de esta clase. Así, al destruir el laboratorio, borro una sola carpeta y no toco nada más del usuario.
- `lab07/docs/`: aquí van archivos de texto pequeños, fáciles de comparar.
- `lab07/tmp/`: aquí va un archivo temporal que voy a excluir de los respaldos.
- `for i in $(seq 1 20); do ... done`: repite el bloque con `i` valiendo de 1 a 20. `seq 1 20` genera esa secuencia.
- `echo "..." | sudo tee ARCHIVO >/dev/null`: `echo` genera el texto; `tee` lo escribe en el archivo con privilegios de root (una redirección `>` normal se ejecutaría con tu usuario y fallaría por permisos); `>/dev/null` descarta la copia que `tee` imprime en pantalla.
- `date '+%F %T'`: fecha y hora con formato `AAAA-MM-DD HH:MM:SS`.
- `dd`: copia bloques de datos.
  - `if=/dev/urandom`: archivo de entrada; `/dev/urandom` entrega bytes aleatorios. Uso datos aleatorios porque no se comprimen, así el tamaño del `.tar.gz` se parece al de datos reales como fotos o PDF.
  - `of=...datos_50M.bin`: archivo de salida.
  - `bs=1M`: tamaño de cada bloque, 1 MiB.
  - `count=50`: cantidad de bloques; 50 × 1 MiB = 50 MiB.
  - `status=progress`: muestra el avance.
- `touch .../sesion.tmp`: crea un archivo vacío (o actualiza su fecha si existe).
- `chown -R "${SFTP_USER}:"`: cambia dueño y grupo de forma recursiva (`-R`). Los dos puntos sin grupo después significan "el grupo principal de ese usuario". Sin esto, los archivos quedarían de root y el usuario SFTP no podría tocarlos.

Si la cuota de tu usuario es menor a 50 MB, baja `count` a 10.

### 1.2 Revisar lo que quedó

```bash
sudo ls -lR "${UPLOAD_DIR}/lab07" | head -n 30
sudo du -sh "${UPLOAD_DIR}/lab07"
```

- `ls -lR`: formato largo (`-l`) y recursivo (`-R`).
- `head -n 30`: muestra solo las primeras 30 líneas.
- `du -sh`: espacio usado; `-s` da el total y no el detalle, `-h` en unidades legibles.

**Verificación:** existen `docs/reporte_1.txt` a `docs/reporte_20.txt`, `datos_50M.bin` y `tmp/sesion.tmp`, todos con dueño `SFTP_USER`. El total ronda los 50 MB.

### 1.3 Subir un archivo como lo haría un cliente real

En tu equipo (no en la VM), crea un archivo y súbelo por SFTP:

```bash
echo "Archivo subido por SFTP desde el cliente" > subido_por_cliente.txt
sftp alumno1@IP_DEL_SERVIDOR
```

Dentro de la sesión `sftp>`:

```text
cd upload/lab07
put subido_por_cliente.txt
ls -l
bye
```

- `sftp USUARIO@IP`: abre una sesión SFTP. Al estar enjaulado, el usuario ve la raíz de su jaula como `/`.
- `cd upload/lab07`: entra a la carpeta escribible y a la subcarpeta del laboratorio.
- `put ARCHIVO`: sube el archivo local al servidor.
- `ls -l`: lista el contenido remoto.
- `bye`: cierra la sesión.

**Verificación:** de vuelta en la VM, el archivo existe y pertenece al usuario SFTP:

```bash
sudo ls -l "${UPLOAD_DIR}/lab07/subido_por_cliente.txt"
```

---

## Fase 2: Preparar el disco de respaldo

**Objetivo:** que los respaldos vivan en un disco distinto al de los datos. Un respaldo guardado en el mismo disco que respalda se pierde junto con él cuando ese disco falla.

### 2.1 Respaldar `/etc/fstab` antes de tocarlo

```bash
sudo cp -a /etc/fstab /etc/fstab.antes-clase07
ls -l /etc/fstab /etc/fstab.antes-clase07
```

- `cp -a`: copia conservando permisos, dueño y fechas.
- `/etc/fstab`: tabla de filesystems que el sistema monta al arrancar.
- `/etc/fstab.antes-clase07`: copia con un nombre fijo, no con fecha, para que el procedimiento de destrucción del README la encuentre sin adivinar.

Este archivo es la vuelta atrás si una edición de `fstab` sale mal. Lo hago antes de cualquier cambio de esta clase.

**Verificación:** ambos archivos existen y tienen el mismo tamaño.

### 2.2 Agregar el disco virtual en VMware

1. Apaga la VM: `sudo poweroff`.
2. En la configuración de la VM: **Add > Hard Disk > SCSI > Create a new virtual disk**, tamaño **20 GB** (o al menos el doble de lo que ocupa `/srv/sftp`).
3. Enciende la VM y vuelve a conectarte por SSH. Vuelve a pegar el bloque de variables de la Fase 0.3.

Si tu versión de VMware permite agregar el disco con la VM encendida y lo hiciste así, pide al kernel que vuelva a escanear el bus SCSI:

```bash
echo "- - -" | sudo tee /sys/class/scsi_host/host*/scan >/dev/null
```

- `/sys/class/scsi_host/hostN/scan`: archivo especial del kernel; escribir `- - -` (canal, destino y LUN comodín) le pide buscar discos nuevos.

### 2.3 Identificar el disco nuevo sin equivocarse

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL
```

- `lsblk`: lista dispositivos de bloque.
- `-o`: elige las columnas: nombre, tamaño, tipo (disco o partición), sistema de archivos, punto de montaje y modelo.

El disco nuevo es el de 20 GB que **no tiene particiones, ni FSTYPE, ni punto de montaje**. Normalmente es `sdc`, pero no lo asumas. Cuando lo tengas claro:

```bash
DISCO="/dev/sdX"
PART="${DISCO}1"
sudo wipefs "$DISCO"
```

- `DISCO`: reemplaza `sdX` por el disco nuevo. Todo lo que sigue en esta fase borra datos en ese disco, así que este es el momento de mirar dos veces.
- `PART`: nombre de la primera partición. En discos `sdX` es `sdX1`; en discos NVMe sería `nvme0n2p1`, y tendrías que ajustarlo.
- `wipefs DISCO` (sin `-a`): solo **muestra** firmas de sistemas de archivos o tablas de particiones. No borra nada.

**Verificación:** `wipefs` no imprime nada. Si imprime algo, ese disco tiene contenido y no es el que buscas.

### 2.4 Particionar y formatear

```bash
sudo parted -s "$DISCO" mklabel gpt mkpart backup ext4 1MiB 100%
sudo partprobe "$DISCO"
sudo udevadm settle
lsblk "$DISCO"
sudo mkfs.ext4 -L BACKUP -m 1 "$PART"
```

- `parted -s`: modo script (`-s`), no hace preguntas.
- `mklabel gpt`: crea una tabla de particiones GPT nueva en el disco.
- `mkpart backup ext4 1MiB 100%`: crea una partición llamada `backup`, marcada para `ext4`, que empieza en 1 MiB (alineación correcta para el disco) y ocupa hasta el final (`100%`).
- `partprobe`: avisa al kernel que la tabla de particiones cambió.
- `udevadm settle`: espera a que udev termine de crear los dispositivos nuevos en `/dev`.
- `mkfs.ext4`: crea un sistema de archivos ext4.
  - `-L BACKUP`: le pone la etiqueta `BACKUP`, útil para reconocerlo en `lsblk`.
  - `-m 1`: reserva solo el 1 % de bloques para root, en lugar del 5 % por defecto. En un disco que solo guarda respaldos, esa reserva grande es espacio desperdiciado.

**Verificación:** `lsblk "$DISCO"` muestra la partición `sdX1`, y `mkfs.ext4` termina con `done` en todas sus líneas.

### 2.5 Crear el punto de montaje y agregarlo a `/etc/fstab` por UUID

```bash
sudo mkdir -p /srv/backup
UUID_BACKUP=$(sudo blkid -s UUID -o value "$PART")
echo "UUID del disco de respaldo: $UUID_BACKUP"
echo "UUID=${UUID_BACKUP}  /srv/backup  ext4  defaults,nofail,x-systemd.device-timeout=10s  0  2" | sudo tee -a /etc/fstab
```

- `/srv/backup`: directorio vacío que funciona como punto de montaje. Mientras el disco no esté montado, es una carpeta más del disco raíz; esto importa mucho en la Fase 8.
- `blkid -s UUID -o value`: lee el identificador único (UUID) del sistema de archivos; `-s UUID` pide solo ese campo y `-o value` imprime solo el valor.
- Uso UUID y no `/dev/sdX1` porque los nombres `sdX` pueden cambiar de orden entre reinicios al agregar o quitar discos; el UUID no cambia.
- `tee -a`: agrega (`-a`, append) la línea al final de `/etc/fstab` sin sobrescribir el resto.

Las seis columnas de la línea:

| Columna | Valor | Significado |
|---|---|---|
| 1 | `UUID=...` | Qué dispositivo montar |
| 2 | `/srv/backup` | Dónde montarlo |
| 3 | `ext4` | Tipo de sistema de archivos |
| 4 | `defaults,nofail,x-systemd.device-timeout=10s` | Opciones de montaje |
| 5 | `0` | `dump`: herramienta histórica de respaldo; `0` la desactiva |
| 6 | `2` | Orden de `fsck` al arrancar: `1` es la raíz, `2` los demás discos, `0` no se revisa |

Las opciones de la columna 4:

- `defaults`: el conjunto estándar (`rw`, `suid`, `dev`, `exec`, `auto`, `nouser`, `async`).
- `nofail`: si el disco no está o no se puede montar, el arranque sigue. Lo explico a fondo en la Fase 3.
- `x-systemd.device-timeout=10s`: cuánto espera systemd a que aparezca el dispositivo antes de darlo por ausente. El valor por defecto es 90 segundos.

### 2.6 Validar, montar y proteger

```bash
sudo findmnt --verify
sudo systemctl daemon-reload
sudo mount /srv/backup
findmnt /srv/backup
df -hT /srv/backup
sudo chmod 0700 /srv/backup
sudo mkdir -p /srv/backup/mirror_sftp
sudo ls -la /srv/backup
```

- `findmnt --verify`: revisa la sintaxis de `/etc/fstab` y que los dispositivos existan. Si este comando marca un error, no reinicio hasta corregirlo.
- `systemctl daemon-reload`: systemd convierte cada línea de `fstab` en una unidad `.mount`. Este comando las regenera para que tome la línea nueva.
- `mount /srv/backup`: monta usando lo que dice `fstab` para ese punto de montaje. Montar desde `fstab`, y no escribiendo dispositivo y opciones a mano, prueba que la línea está bien.
- `findmnt /srv/backup`: confirma desde qué dispositivo está montado.
- `df -hT`: espacio total, usado y libre (`-h` legible) y tipo de filesystem (`-T`).
- `chmod 0700 /srv/backup`: solo root puede entrar, leer o escribir. Los respaldos contienen los archivos de todos los usuarios SFTP; nadie más necesita verlos.
- `mkdir -p /srv/backup/mirror_sftp`: carpeta del espejo de la Fase 6. La creo **después** de montar: si la creara antes, quedaría en el disco raíz, escondida debajo del montaje.
- `lost+found`: aparece en la raíz del disco nuevo. La crea `mkfs.ext4` y la usa `fsck` para dejar fragmentos recuperados. No se borra.

Como `/srv/backup` ahora tiene permisos 0700, cualquier comando que liste o use comodines dentro de él necesita `sudo`, incluido el comodín: tu shell intentaría expandir `/srv/backup/*` con tu usuario y fallaría. Por eso, más adelante, uso `sudo sh -c '...'` cuando hay comodines dentro de `/srv/backup`.

**Verificación:** `findmnt --verify` no reporta errores; `findmnt /srv/backup` muestra la partición nueva; `df -hT` muestra ext4 con unos 19 GB libres; `ls -la` muestra `lost+found` y `mirror_sftp` con dueño root.

---

## Fase 3: `nofail` en `/srv/sftp` y prueba controlada de arranque

**Objetivo:** que ningún disco de datos pueda dejar al servidor en modo de emergencia al arrancar, y comprobarlo con un reinicio real, no con fe.

Sin `nofail`, systemd considera cada disco de `fstab` como **requisito** para llegar a `local-fs.target`. Si un disco no aparece, ese objetivo falla y el arranque cae en modo de emergencia: sin red, sin SSH, solo consola. En un servidor remoto o en la nube eso significa ir a buscar la consola del hipervisor. Con `nofail`, el disco pasa a ser **deseado** pero no requerido: si está, se monta; si no está, el sistema arranca igual y el fallo queda registrado.

La raíz `/` nunca lleva `nofail`: sin ella no hay sistema que arrancar.

### 3.1 Agregar `nofail` a la línea de `/srv/sftp`

```bash
grep -n "/srv/sftp" /etc/fstab
sudo nano /etc/fstab
```

- `grep -n`: busca el texto y muestra el número de línea (`-n`).
- `nano`: editor de texto en terminal.

En la línea de `/srv/sftp`, agrega `nofail` y `x-systemd.device-timeout=10s` al final de la columna de opciones, separados por coma y **sin espacios**. Debe quedar parecida a esto (tu UUID será otro):

```text
UUID=TU-UUID-AQUI  /srv/sftp  ext4  defaults,usrquota,grpquota,nofail,x-systemd.device-timeout=10s  0  2
```

Guarda con `Ctrl + O` y `Enter`, sal con `Ctrl + X`.

Un espacio dentro de la columna de opciones la parte en dos y desplaza todas las columnas siguientes; `fstab` separa columnas por espacios.

### 3.2 Validar y entender dónde se ve `nofail`

```bash
sudo findmnt --verify
sudo systemctl daemon-reload
findmnt -no OPTIONS /srv/sftp
findmnt -s -no OPTIONS /srv/sftp
findmnt -s -no OPTIONS /srv/backup
```

- `findmnt -no OPTIONS /srv/sftp`: sin encabezado (`-n`), solo la columna de opciones (`-o OPTIONS`). Muestra las opciones **que tiene el kernel** para el montaje activo.
- `findmnt -s ...`: `-s` (o `--fstab`) lee las opciones **desde `/etc/fstab`**.

Aquí está la primera sorpresa de la clase: `nofail` **no aparece** en la primera salida y **sí aparece** en la segunda. No es un error. `nofail` no es una opción del kernel ni del sistema de archivos; es una instrucción para systemd sobre cómo tratar ese disco durante el arranque. El kernel nunca la recibe. Por eso no hace falta remontar `/srv/sftp` para aplicarla: basta con que esté en `fstab` y con `daemon-reload`.

Para ver el efecto real en systemd:

```bash
ls -l /run/systemd/generator/local-fs.target.requires/
ls -l /run/systemd/generator/local-fs.target.wants/
```

- `/run/systemd/generator/`: aquí deja sus unidades el generador que traduce `fstab` a unidades `.mount`.
- `local-fs.target.requires/`: montajes **obligatorios** para el arranque.
- `local-fs.target.wants/`: montajes **deseados**, cuyo fallo no detiene el arranque.

**Verificación:** `srv-sftp.mount` y `srv-backup.mount` aparecen en `wants/` y no en `requires/`. La segunda salida de `findmnt` incluye `nofail`.

### 3.3 Prueba controlada: un disco que no existe

Voy a agregar a `fstab` un disco que no existe, con `nofail`, y reiniciar. Si `nofail` funciona, el servidor vuelve y me puedo conectar por SSH.

```bash
sudo mkdir -p /mnt/prueba_nofail
echo "UUID=00000000-0000-0000-0000-000000000000  /mnt/prueba_nofail  ext4  defaults,nofail,x-systemd.device-timeout=10s  0  0" | sudo tee -a /etc/fstab
sudo findmnt --verify
sudo systemctl daemon-reload
systemd-escape -p --suffix=mount /mnt/prueba_nofail
```

- `/mnt/prueba_nofail`: punto de montaje desechable, solo para esta prueba.
- El UUID de ceros no corresponde a ningún disco: simula un disco dañado o desconectado.
- La última columna va en `0` para que `fsck` no intente revisar un disco inexistente.
- `findmnt --verify`: esta vez **va a advertir** que no encuentra ese UUID. Es exactamente lo que estoy simulando.
- `systemd-escape -p --suffix=mount`: convierte una ruta (`-p`) en el nombre de unidad que systemd le asigna, con el sufijo `.mount`. Me da `mnt-prueba_nofail.mount`, que uso después del reinicio.

Reinicio:

```bash
sudo reboot
```

Espera unos segundos más de lo normal (los 10 s del timeout) y vuelve a conectarte por SSH. Pega de nuevo las variables de la Fase 0.3.

```bash
systemctl is-system-running
systemctl status mnt-prueba_nofail.mount --no-pager
journalctl -b -u mnt-prueba_nofail.mount --no-pager
findmnt /srv/sftp
findmnt /srv/backup
```

- `systemctl is-system-running`: estado global. Puede responder `running` o `degraded`; `degraded` significa que alguna unidad falló, y aquí es esperable. Lo importante es que el sistema arrancó y tengo SSH.
- `systemctl status ... --no-pager`: estado de la unidad sin abrir el paginador.
- `journalctl -b -u UNIDAD`: mensajes del arranque actual (`-b`) para esa unidad (`-u`).

**Verificación:** conectaste por SSH sin pasar por la consola; la unidad de prueba figura como inactiva o fallida por dependencia (el dispositivo nunca apareció); `/srv/sftp` y `/srv/backup` están montados normalmente.

### 3.4 Retirar la prueba

```bash
sudo sed -i '/prueba_nofail/d' /etc/fstab
sudo systemctl daemon-reload
sudo systemctl reset-failed
sudo rmdir /mnt/prueba_nofail
sudo findmnt --verify
```

- `sed -i '/prueba_nofail/d'`: edita el archivo en el lugar (`-i`) y borra (`d`) toda línea que contenga `prueba_nofail`.
- `systemctl reset-failed`: limpia el estado "fallido" de las unidades para que `is-system-running` vuelva a `running`.
- `rmdir`: borra un directorio vacío.

**Verificación:** `findmnt --verify` vuelve a quedar sin advertencias y `grep prueba_nofail /etc/fstab` no devuelve nada.

Si alguien quiere ver qué pasa **sin** `nofail`, se puede repetir la prueba quitándolo, pero solo con el snapshot de la Fase 0 a mano: el servidor va a caer en modo de emergencia y habrá que entrar por la consola de VMware a quitar la línea.

---

## Fase 4: Respaldo comprimido con `tar` y verificación de integridad

**Objetivo:** generar un archivo fechado con todo `/srv/sftp`, dejar fuera lo que no corresponde y comprobar que el archivo está sano.

### 4.1 Crear el respaldo

```bash
FECHA=$(date +%F_%H%M)
ARCHIVO="/srv/backup/sftp_backup_${FECHA}.tar.gz"

sudo tar -czf "$ARCHIVO" \
  --acls --xattrs \
  --exclude='sftp/lost+found' \
  --exclude='sftp/aquota.*' \
  --exclude='*.tmp' \
  -C /srv sftp
echo "Código de salida de tar: $?"
```

- `FECHA=$(date +%F_%H%M)`: guarda fecha y hora con formato `AAAA-MM-DD_HHMM`, por ejemplo `2026-11-30_0200`. Con este formato los archivos quedan ordenados cronológicamente al listarlos alfabéticamente.
- `ARCHIVO`: ruta completa del respaldo dentro del disco de respaldo.
- `tar`: empaqueta muchos archivos en uno solo.
- `-c` (create): crea un archivo nuevo.
- `-z`: comprime con gzip mientras empaqueta.
- `-f "$ARCHIVO"`: nombre del archivo de salida. Va al final del grupo de letras porque espera un argumento justo después.
- `--acls --xattrs`: guarda también listas de control de acceso y atributos extendidos. Si no los usas en `/srv/sftp` no estorban; si los usas y no los guardas, la restauración queda incompleta.
- `--exclude='sftp/lost+found'`: excluye la carpeta de recuperación de `fsck`; no son datos de usuarios.
- `--exclude='sftp/aquota.*'`: excluye `aquota.user` y `aquota.group`, los archivos de cuotas. El sistema los mantiene y se regeneran con `quotacheck`; restaurarlos sobre un sistema vivo causa más problemas que los que resuelve.
- `--exclude='*.tmp'`: excluye archivos temporales en cualquier nivel.
- Las exclusiones van **antes** de lo que se respalda: GNU tar las aplica a los argumentos que vienen después.
- `-C /srv`: antes de empaquetar, entra a `/srv`. Así las rutas dentro del archivo empiezan con `sftp/...` y no con `/srv/sftp/...`, y al restaurar puedo elegir dónde dejarlas.
- `sftp`: lo que se respalda, relativo a `/srv`.
- `\` al final de línea: continúa el comando en la línea siguiente.
- `echo $?`: `$?` guarda el código de salida del último comando. En `tar`: `0` es éxito; `1` significa que algún archivo cambió mientras se leía (el respaldo existe, pero ese archivo puede quedar inconsistente); `2` o más es un error grave.

Sobre la opción `-p` que suele verse en `tar -czpf`: al **crear** un archivo, tar siempre guarda permisos, dueño y grupo. `-p` solo cambia algo al **extraer**, así que la uso en la Fase 5.

### 4.2 Inspeccionar el contenido sin extraerlo

```bash
sudo ls -lh "$ARCHIVO"
sudo tar -tvzf "$ARCHIVO" | head -n 20
sudo tar -tzf "$ARCHIVO" | grep -E '\.tmp$|lost\+found|aquota' || echo "Exclusiones correctas"
```

- `ls -lh`: tamaño legible del archivo.
- `tar -t` (list): lista el contenido sin extraer. `-v` agrega permisos, dueño, tamaño y fecha de cada entrada; `-z` descomprime al leer; `-f` indica el archivo.
- `grep -E 'PATRÓN1|PATRÓN2'`: busca cualquiera de los patrones (expresión regular extendida). `\.tmp$` es "termina en .tmp"; `\+` es un `+` literal.
- `|| echo ...`: si `grep` no encuentra nada (código distinto de 0), se imprime el mensaje.

**Verificación:** el archivo pesa algo más de 50 MB (los datos aleatorios no se comprimen); el listado muestra rutas `sftp/...` con sus dueños reales; aparece "Exclusiones correctas".

### 4.3 Comprobar integridad y guardar la huella

```bash
sudo gzip -t "$ARCHIVO" && echo "gzip: archivo íntegro"
sudo sha256sum "$ARCHIVO" | sudo tee "${ARCHIVO}.sha256"
sudo sha256sum -c "${ARCHIVO}.sha256"
```

- `gzip -t` (test): descomprime en memoria y comprueba la suma de control interna de gzip, sin escribir nada. Si el archivo quedó truncado o corrupto, falla.
- `&&`: ejecuta lo siguiente solo si lo anterior terminó bien.
- `sha256sum ARCHIVO`: calcula la huella SHA-256 del archivo.
- `tee "${ARCHIVO}.sha256"`: guarda esa huella junto al respaldo.
- `sha256sum -c ARCHIVO.sha256`: vuelve a calcular la huella y la compara con la guardada.

`gzip -t` me dice que el archivo está bien formado **hoy**. El `.sha256` me permite comprobar **mañana o en un mes** que nadie ni nada lo alteró, y también verificar una copia que haya movido a otro lugar. El `.sha256` guarda la ruta absoluta; si mueves el respaldo, ajusta la ruta dentro del archivo o calcula la huella desde la carpeta de destino.

**Verificación:** aparece "gzip: archivo íntegro" y `sha256sum -c` responde `OK`.

---

## Fase 5: Restaurar y comprobar contra el origen

**Objetivo:** demostrar que el respaldo sirve. Un respaldo que nunca se ha restaurado es una suposición.

Restauro siempre en una carpeta aparte, nunca encima de `/srv/sftp`. Si restauro encima y el respaldo es viejo o está mal, piso los datos buenos.

### 5.1 Ubicar el respaldo más reciente

```bash
ARCHIVO=$(sudo sh -c 'ls -1t /srv/backup/sftp_backup_*.tar.gz | head -n 1')
echo "$ARCHIVO"
```

- `sudo sh -c '...'`: abre una shell de root para que el comodín `*` se expanda con permisos de root (recuerda que `/srv/backup` es 0700).
- `ls -1t`: un archivo por línea (`-1`), ordenados por fecha de modificación, el más reciente primero (`-t`).
- `head -n 1`: me quedo con el primero.

Este bloque sirve también si cerraste la sesión y perdiste la variable `ARCHIVO`.

### 5.2 Restauración completa en una carpeta de prueba

```bash
sudo mkdir -p /var/tmp/restore_test
sudo tar -xzpf "$ARCHIVO" --acls --xattrs --numeric-owner -C /var/tmp/restore_test
sudo ls -la /var/tmp/restore_test/sftp
```

- `/var/tmp/restore_test`: carpeta de trabajo. Uso `/var/tmp` y no `/tmp` porque en algunas instalaciones `/tmp` vive en RAM (tmpfs) con tamaño limitado, y `/var/tmp` siempre está en disco.
- `-x` (extract): extrae.
- `-z`: descomprime con gzip.
- `-p`: restaura los permisos exactamente como se guardaron, sin aplicar la `umask`. Como root ya es el comportamiento por defecto, lo escribo igual para que quede explícito.
- `-f`: el archivo a extraer.
- `--acls --xattrs`: restaura ACL y atributos extendidos si se guardaron.
- `--numeric-owner`: asigna dueños por UID/GID numérico en lugar de por nombre. En este mismo servidor da igual; si restauro en otro servidor donde `alumno1` tiene otro UID, evita que los archivos queden asignados al usuario equivocado.
- `-C /var/tmp/restore_test`: extrae dentro de esa carpeta.

### 5.3 Comparar contenido y permisos con el origen

```bash
sudo diff -r --exclude='lost+found' --exclude='aquota.*' --exclude='*.tmp' \
  /srv/sftp /var/tmp/restore_test/sftp && echo "Contenido idéntico al origen"

sudo stat -c '%U:%G %a %n' "${UPLOAD_DIR}/lab07/docs/reporte_1.txt"
sudo stat -c '%U:%G %a %n' "/var/tmp/restore_test/sftp/${SFTP_USER}/upload/lab07/docs/reporte_1.txt"
```

- `diff -r`: compara dos árboles de directorios de forma recursiva. Sin diferencias, no imprime nada y termina con código 0.
- `--exclude`: aquí los patrones se comparan contra el **nombre** de cada archivo o carpeta, no contra la ruta completa.
- `stat -c FORMATO`: muestra metadatos con un formato propio: `%U` dueño, `%G` grupo, `%a` permisos en octal, `%n` nombre.

`diff` compara contenido, no permisos. Por eso agrego `stat`: un respaldo que devuelve los archivos con dueño root dejaría al usuario SFTP sin acceso a ellos.

**Verificación:** aparece "Contenido idéntico al origen" y las dos líneas de `stat` muestran el mismo dueño, grupo y permisos. Si subiste algo por SFTP después de crear el respaldo, `diff` lo va a señalar como "Solo en /srv/sftp/..."; eso es correcto.

### 5.4 Restaurar un solo archivo

Es el caso más común en la vida real: un usuario borró un archivo y lo quiere de vuelta.

```bash
sudo tar -tzf "$ARCHIVO" | grep -F "reporte_7.txt"
sudo mkdir -p /var/tmp/restore_uno
sudo tar -xzpf "$ARCHIVO" -C /var/tmp/restore_uno "sftp/${SFTP_USER}/upload/lab07/docs/reporte_7.txt"
sudo find /var/tmp/restore_uno -type f
```

- `grep -F`: busca el texto literal (`-F`), sin interpretar el punto como comodín. Me devuelve la ruta exacta dentro del archivo.
- El último argumento de `tar -x` es la ruta tal cual aparece en el listado. Tar solo extrae esa entrada.
- `find ... -type f`: lista los archivos regulares extraídos.

Para devolvérselo al usuario, se copia conservando atributos:

```bash
sudo cp -a "/var/tmp/restore_uno/sftp/${SFTP_USER}/upload/lab07/docs/reporte_7.txt" "${UPLOAD_DIR}/lab07/docs/reporte_7_restaurado.txt"
sudo ls -l "${UPLOAD_DIR}/lab07/docs/" | grep reporte_7
```

**Verificación:** `reporte_7_restaurado.txt` existe en la carpeta del usuario, con su dueño.

---

## Fase 6: Espejo con `rsync`

**Objetivo:** mantener una copia exacta y actual de `/srv/sftp`. El `.tar.gz` es una foto de un momento; el espejo es la versión de anoche lista para copiar un archivo en segundos, sin descomprimir nada.

### 6.1 Simular antes de sincronizar

```bash
sudo rsync -aHAX --delete --dry-run --itemize-changes \
  --exclude='/lost+found' \
  --exclude='/aquota.*' \
  --exclude='*.tmp' \
  /srv/sftp/ /srv/backup/mirror_sftp/ | head -n 30
```

- `rsync`: sincroniza un origen con un destino, copiando solo lo que cambió.
- `-a` (archive): equivale a `-rlptgoD`: recursivo, conserva enlaces simbólicos, permisos, fechas, grupo, dueño y archivos especiales.
- `-H`: conserva enlaces duros (hard links) como enlaces, en lugar de copiar el contenido dos veces.
- `-A`: conserva ACL.
- `-X`: conserva atributos extendidos.
- `--delete`: borra del destino lo que ya no existe en el origen. Es lo que hace que el espejo sea un espejo.
- `--dry-run` (o `-n`): simula. Muestra qué haría y no toca nada.
- `--itemize-changes` (o `-i`): muestra un código por cada cambio. `>f+++++++++` es archivo nuevo que se enviaría; `cd+++++++++` es directorio nuevo; `*deleting` es algo que se borraría en el destino.
- `--exclude='/lost+found'` y `--exclude='/aquota.*'`: la barra inicial ancla el patrón a la raíz de lo que se sincroniza, así solo se excluyen los de `/srv/sftp` y no una carpeta que un usuario llame igual más adentro.
- `--exclude='*.tmp'`: sin barra, aplica en cualquier nivel.
- `/srv/sftp/` **con barra final**: copia el **contenido** de `sftp` dentro de `mirror_sftp`. Sin la barra, rsync crearía `mirror_sftp/sftp/...`, un nivel de más.
- `/srv/backup/mirror_sftp/`: el destino.

**Verificación:** la primera vez, todo aparece como nuevo (`>f+++++++++`, `cd+++++++++`), nada aparece como `*deleting`, y no aparece ningún `.tmp`.

### 6.2 Sincronizar de verdad

```bash
sudo rsync -aHAX --delete -v \
  --exclude='/lost+found' \
  --exclude='/aquota.*' \
  --exclude='*.tmp' \
  /srv/sftp/ /srv/backup/mirror_sftp/
sudo ls -la /srv/backup/mirror_sftp/
sudo du -sh /srv/sftp /srv/backup/mirror_sftp
```

- `-v` (verbose): lista lo que copia.
- `du -sh` de ambos: el tamaño debe ser parecido. Puede diferir un poco por `lost+found`, los archivos de cuotas y los `.tmp` excluidos.

### 6.3 Ver `--delete` en acción

Borro un archivo en el origen y simulo:

```bash
sudo rm "${UPLOAD_DIR}/lab07/docs/reporte_20.txt"
sudo rsync -aHAX --delete --dry-run --itemize-changes \
  --exclude='/lost+found' --exclude='/aquota.*' --exclude='*.tmp' \
  /srv/sftp/ /srv/backup/mirror_sftp/
```

Debe aparecer una línea `*deleting` con `reporte_20.txt` y nada más. Ahora sincronizo:

```bash
sudo rsync -aHAX --delete \
  --exclude='/lost+found' --exclude='/aquota.*' --exclude='*.tmp' \
  /srv/sftp/ /srv/backup/mirror_sftp/
sudo ls "/srv/backup/mirror_sftp/${SFTP_USER}/upload/lab07/docs/" | grep -c reporte_
```

- `grep -c`: cuenta líneas que coinciden en lugar de mostrarlas.

**Verificación:** el conteo es 20 (19 originales más `reporte_7_restaurado.txt`) y `reporte_20.txt` ya no está en el espejo.

Esto deja clara la diferencia entre ambas herramientas: el espejo sigue fielmente al origen, **incluidos los borrados**. Si un usuario borra algo y el script corre esa noche, el espejo también lo pierde. Ese archivo solo se recupera desde un `.tar.gz` anterior. Por eso uso los dos.

Un detalle de `--delete` con `--exclude`: lo excluido no se sincroniza, pero tampoco se borra del destino si ya estaba ahí. Si alguna vez quieres que lo excluido se elimine del espejo, la opción es `--delete-excluded`.

---

## Fase 7: Retención con `find`

**Objetivo:** que los respaldos viejos desaparezcan solos y el disco de respaldo no se llene. Primero lo pruebo en modo de solo lectura, después borro.

### 7.1 Fabricar respaldos "viejos" para probar

Hoy solo tengo respaldos recién creados, así que no hay nada que purgar. Creo dos archivos falsos con fechas modificadas:

```bash
sudo touch -d "10 days ago" /srv/backup/sftp_backup_prueba-10dias.tar.gz
sudo touch -d "5 days ago"  /srv/backup/sftp_backup_prueba-5dias.tar.gz
sudo ls -l --time-style=long-iso /srv/backup/
```

- `touch -d "10 days ago"`: crea el archivo (vacío) y le asigna como fecha de modificación hace 10 días.
- `ls -l --time-style=long-iso`: muestra las fechas en formato `AAAA-MM-DD HH:MM`, sin ambigüedades.

### 7.2 Simular la purga

```bash
sudo find /srv/backup -maxdepth 1 -type f -name 'sftp_backup_*' -mtime +7 -ls
```

- `/srv/backup`: dónde busca.
- `-maxdepth 1`: solo el primer nivel. No entra a `mirror_sftp` ni a `lost+found`. Sin esto, un archivo de un usuario que se llame `sftp_backup_algo` dentro del espejo podría acabar borrado.
- `-type f`: solo archivos regulares.
- `-name 'sftp_backup_*'`: nombres que empiezan así. Cubre tanto los `.tar.gz` como sus `.sha256`, que tienen que irse juntos. Las comillas simples impiden que la shell expanda el `*` antes que `find`.
- `-mtime +7`: fecha de modificación de **más de 7 días completos**. `find` cuenta días enteros y descarta la fracción: un archivo de 7 días y 20 horas cuenta como 7 y **no** entra. En la práctica `+7` selecciona archivos de 8 días o más.
- `-ls`: muestra los que coinciden, sin borrar.

**Verificación:** aparece solo `sftp_backup_prueba-10dias.tar.gz`. El de 5 días y los respaldos reales de hoy no aparecen.

### 7.3 Borrar

Solo cuando la simulación muestra exactamente lo que espero:

```bash
sudo find /srv/backup -maxdepth 1 -type f -name 'sftp_backup_*' -mtime +7 -print -delete
sudo rm /srv/backup/sftp_backup_prueba-5dias.tar.gz
sudo ls -l /srv/backup/
```

- `-print`: imprime cada archivo que va a borrar.
- `-delete`: lo borra. Va siempre al **final**: `find` evalúa de izquierda a derecha, y un `-delete` puesto antes de los filtros borraría todo lo que encuentre.
- `rm ...5dias`: este no lo borra la retención (es reciente); lo quito a mano porque era solo de prueba.

**Verificación:** en `/srv/backup` quedan solo los respaldos reales con su `.sha256`, `mirror_sftp` y `lost+found`.

---

## Fase 8: El script de respaldo

**Objetivo:** juntar en un solo archivo lo que hice a mano en las fases 4, 6 y 7, agregando lo que una ejecución sin supervisión necesita: un candado, validación de montajes, control de errores y registro.

Este es el flujo que sigue el script:

```mermaid
flowchart TD
    A["Inicio: cron o ejecución manual"] --> B{"¿El candado está libre?"}
    B -- "No" --> X1["Registrar AVISO y salir con código 1"]
    B -- "Sí" --> C{"¿/srv/sftp y /srv/backup son puntos de montaje?"}
    C -- "No" --> X2["Registrar ERROR y salir con código 2"]
    C -- "Sí" --> D["tar: crear sftp_backup_FECHA.tar.gz"]
    D --> E{"Código de salida de tar"}
    E -- "2 o más" --> X3["Borrar archivo incompleto y salir con código 3"]
    E -- "0 o 1" --> F["gzip -t y sha256sum"]
    F --> G["rsync al espejo"]
    G --> H["find: retención de 7 días"]
    H --> I["Registrar fin y espacio libre"]
```

### 8.1 Escribir el script

```bash
sudo tee /usr/local/bin/sftp-backup.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
# sftp-backup.sh - Respaldo diario de /srv/sftp (Clase 07)
set -euo pipefail

SRC_PARENT="/srv"
SRC_NAME="sftp"
SRC_DIR="${SRC_PARENT}/${SRC_NAME}"
BACKUP_DIR="/srv/backup"
MIRROR_DIR="${BACKUP_DIR}/mirror_sftp"
LOG_FILE="/var/log/sftp-backup.log"
LOCK_FILE="/run/sftp-backup.lock"
RETENTION_DAYS=7
FECHA="$(date +%F_%H%M)"
ARCHIVE_FILE="${BACKUP_DIR}/sftp_backup_${FECHA}.tar.gz"

log() {
    echo "[$(date '+%F %T')] $*" >> "$LOG_FILE"
}

trap 'log "ERROR: fallo en la linea $LINENO (codigo $?). Respaldo incompleto."' ERR

# 1. Una sola ejecucion a la vez
exec 9>"$LOCK_FILE"
if ! flock -n 9; then
    log "AVISO: ya hay una ejecucion en curso. Salgo sin hacer nada."
    exit 1
fi

# 2. Origen y destino deben ser puntos de montaje reales
for punto in "$SRC_DIR" "$BACKUP_DIR"; do
    if ! mountpoint -q "$punto"; then
        log "ERROR: $punto no esta montado. Aborto."
        exit 2
    fi
done

mkdir -p "$MIRROR_DIR"
log "Inicio del respaldo de $SRC_DIR"

# 3. Archivo comprimido
TAR_RC=0
tar -czf "$ARCHIVE_FILE" --acls --xattrs \
    --exclude="${SRC_NAME}/lost+found" \
    --exclude="${SRC_NAME}/aquota.*" \
    --exclude='*.tmp' \
    -C "$SRC_PARENT" "$SRC_NAME" >> "$LOG_FILE" 2>&1 || TAR_RC=$?

if [ "$TAR_RC" -gt 1 ]; then
    log "ERROR: tar termino con codigo $TAR_RC. Borro el archivo incompleto."
    rm -f "$ARCHIVE_FILE"
    exit 3
fi
if [ "$TAR_RC" -eq 1 ]; then
    log "AVISO: tar reporto archivos que cambiaron durante la lectura (codigo 1)."
fi

# 4. Integridad
gzip -t "$ARCHIVE_FILE"
sha256sum "$ARCHIVE_FILE" > "${ARCHIVE_FILE}.sha256"
log "Archivo verificado: $ARCHIVE_FILE ($(du -h "$ARCHIVE_FILE" | cut -f1))"

# 5. Espejo
rsync -aHAX --delete \
    --exclude='/lost+found' \
    --exclude='/aquota.*' \
    --exclude='*.tmp' \
    "${SRC_DIR}/" "${MIRROR_DIR}/" >> "$LOG_FILE" 2>&1
log "Espejo sincronizado en $MIRROR_DIR"

# 6. Retencion
find "$BACKUP_DIR" -maxdepth 1 -type f -name 'sftp_backup_*' \
    -mtime +"$RETENTION_DAYS" -print -delete >> "$LOG_FILE"

log "Respaldo completado. Libre en destino: $(df -h "$BACKUP_DIR" | awk 'NR==2 {print $4}')"
EOF
```

- `sudo tee ARCHIVO >/dev/null <<'EOF' ... EOF`: escribe como root todo lo que hay entre las dos marcas `EOF` (un "here document"). Las comillas en `'EOF'` impiden que tu shell expanda `$VARIABLES` y `$(comandos)` al escribir; quedan literales en el script y se evalúan cuando el script corre.
- `/usr/local/bin/`: lugar estándar para programas instalados por el administrador, fuera de lo que gestiona `apt`.

Qué hace cada parte del script:

| Línea o bloque | Qué hace |
|---|---|
| `#!/usr/bin/env bash` | Indica que el archivo se ejecuta con Bash, buscándolo en el `PATH` |
| `set -e` | Si un comando falla, el script termina ahí y no sigue con datos a medias |
| `set -u` | Usar una variable no definida es un error, no una cadena vacía. Un `rm -rf "$DIR/"` con `DIR` vacío es la clase de accidente que esto evita |
| `set -o pipefail` | En una tubería `a \| b`, si `a` falla, toda la tubería falla. Sin esto solo cuenta el último comando |
| Variables en mayúsculas | Toda la configuración arriba, en un solo lugar. Para cambiar la retención, se cambia `RETENTION_DAYS` y nada más |
| `log()` | Función que antepone fecha y hora y agrega (`>>`) una línea al log |
| `trap '...' ERR` | Si un comando falla y `set -e` va a cortar el script, antes escribe en el log en qué línea (`$LINENO`) y con qué código (`$?`). Sin esto, el script moriría en silencio |
| `exec 9>"$LOCK_FILE"` | Abre el archivo de candado en el descriptor 9, que queda abierto mientras viva el script |
| `flock -n 9` | Intenta tomar un bloqueo exclusivo sobre ese descriptor; `-n` no espera: si otro proceso ya lo tiene, falla al instante. Evita que dos ejecuciones escriban al mismo tiempo, por ejemplo si un respaldo largo todavía corre cuando alguien lo lanza a mano. El bloqueo se libera solo cuando el script termina |
| `/run/sftp-backup.lock` | `/run` es un tmpfs que se vacía en cada arranque; un candado nunca queda "pegado" después de reiniciar |
| `mountpoint -q` | Comprueba sin imprimir nada (`-q`) si la ruta es un punto de montaje |
| `mkdir -p "$MIRROR_DIR"` | Asegura que existe el destino del espejo |
| `TAR_RC=0` y `\|\| TAR_RC=$?` | Si `tar` termina con un código distinto de 0, lo guarda en `TAR_RC`. El `\|\|` hace que ese fallo no active `set -e` ni el `trap`, porque quiero decidir yo qué hacer con cada código |
| `>> "$LOG_FILE" 2>&1` | Manda la salida normal y la de errores (`2>&1`) de `tar` y `rsync` al log |
| `TAR_RC -gt 1` | Código 2 o más: error grave. Borro el archivo para no dejar un respaldo a medias que parezca válido |
| `TAR_RC -eq 1` | Algún archivo cambió mientras se leía (un usuario subiendo algo a las 02:00). El respaldo es útil y lo dejo, pero lo registro |
| `gzip -t` | Verifica el archivo recién creado. Si falla, el `trap` lo registra y el script termina |
| `sha256sum ... > ....sha256` | Guarda la huella junto al respaldo |
| `du -h ... \| cut -f1` | Tamaño del archivo; `cut -f1` toma la primera columna separada por tabulador |
| `rsync -aHAX --delete ...` | Lo mismo de la Fase 6, sin `-v` para no llenar el log con cada archivo |
| `find ... -print -delete >> "$LOG_FILE"` | Lo mismo de la Fase 7; `-print` deja en el log el nombre de cada respaldo borrado |
| `df -h ... \| awk 'NR==2 {print $4}'` | Espacio libre del disco de respaldo: `awk` toma la segunda línea (`NR==2`) y su cuarta columna (`$4`) |

La validación `mountpoint` merece una conversación aparte, porque conecta esta fase con la Fase 3. Con `nofail`, si el disco de respaldo falla, el servidor arranca igual y `/srv/backup` queda como una carpeta vacía **en el disco raíz**. Sin la validación, el script escribiría ahí el respaldo de todo `/srv/sftp` y podría llenar `/`, tumbando el sistema completo. El caso del origen es peor: si `/srv/sftp` no está montado, se ve vacío, y `rsync --delete` interpretaría que todos los archivos fueron borrados y vaciaría el espejo. `nofail` y `mountpoint` van siempre juntos.

### 8.2 Permisos, revisión de sintaxis y primera ejecución

```bash
sudo chown root:root /usr/local/bin/sftp-backup.sh
sudo chmod 0750 /usr/local/bin/sftp-backup.sh
sudo bash -n /usr/local/bin/sftp-backup.sh && echo "Sintaxis correcta"
sudo /usr/local/bin/sftp-backup.sh; echo "Código de salida: $?"
sudo tail -n 15 /var/log/sftp-backup.log
sudo ls -lh /srv/backup/
```

- `chown root:root`: el script corre como root, así que solo root debe poder modificarlo. Si otro usuario pudiera editarlo, podría ejecutar cualquier cosa como root a las 02:00.
- `chmod 0750`: dueño `rwx` (7), grupo `r-x` (5), otros nada (0).
- `bash -n`: lee el script y revisa la sintaxis sin ejecutarlo.
- `; echo $?`: `;` ejecuta lo siguiente pase lo que pase; muestra el código con que terminó el script.
- `tail -n 15`: últimas 15 líneas del log.

**Verificación:** código de salida `0`; el log muestra "Inicio del respaldo", "Archivo verificado" con un tamaño, "Espejo sincronizado" y "Respaldo completado" con el espacio libre; en `/srv/backup` hay un `.tar.gz` y un `.sha256` nuevos.

### 8.3 Probar las protecciones

Disco de respaldo ausente:

```bash
sudo umount /srv/backup
sudo /usr/local/bin/sftp-backup.sh; echo "Código de salida: $?"
sudo tail -n 2 /var/log/sftp-backup.log
sudo ls -A /srv/backup
sudo mount /srv/backup
findmnt /srv/backup
```

- `umount /srv/backup`: desmonta el disco; simula que no montó al arrancar.
- `ls -A`: lista todo salvo `.` y `..`. Con el disco desmontado, la carpeta del disco raíz debe estar vacía: el script no escribió nada ahí.
- `mount /srv/backup`: lo vuelvo a montar desde `fstab`.

**Verificación:** código `2`, el log dice "ERROR: /srv/backup no esta montado. Aborto.", `ls -A` no muestra nada y, después de montar, `findmnt` vuelve a mostrar el disco.

Ejecución simultánea:

```bash
sudo flock /run/sftp-backup.lock sleep 30 &
sleep 1
sudo /usr/local/bin/sftp-backup.sh; echo "Código de salida: $?"
sudo tail -n 1 /var/log/sftp-backup.log
wait
```

- `flock ARCHIVO sleep 30 &`: toma el candado y lo mantiene 30 segundos en segundo plano (`&`), imitando una ejecución larga en curso.
- `sleep 1`: da un segundo para que el candado quede tomado.
- `wait`: espera a que termine el proceso en segundo plano.

**Verificación:** código `1` y el log dice "AVISO: ya hay una ejecucion en curso".

---

## Fase 9: Automatización con `cron` y rotación del log con `logrotate`

**Objetivo:** que el respaldo corra todas las noches sin intervención, comprobar que cron realmente lo dispara y evitar que el log crezca sin límite.

### 9.1 Confirmar la zona horaria

```bash
timedatectl
```

- `timedatectl`: muestra hora local, zona horaria y si el reloj está sincronizado por NTP.

cron usa la hora local del servidor. Si la zona está en UTC y tú estás en otra, "las 02:00" no son tus 02:00. Lo confirmo antes de programar.

**Verificación:** `Time zone` es la que esperas y `System clock synchronized: yes`.

### 9.2 Crear la tarea programada

```bash
sudo tee /etc/cron.d/sftp-backup >/dev/null <<'EOF'
# Clase 07 - Respaldo diario de /srv/sftp
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=""

0 2 * * * root /usr/local/bin/sftp-backup.sh
EOF
sudo chown root:root /etc/cron.d/sftp-backup
sudo chmod 0644 /etc/cron.d/sftp-backup
cat /etc/cron.d/sftp-backup
```

- `/etc/cron.d/`: directorio para tareas del sistema, una por archivo. Prefiero esto a `crontab -e` porque la tarea queda como un archivo visible, versionable y fácil de borrar.
- Nombre del archivo: en `/etc/cron.d/` cron ignora los archivos cuyo nombre tiene puntos, así que nada de `sftp-backup.cron`.
- `SHELL=/bin/bash`: la shell con la que cron ejecuta la línea.
- `PATH=...`: cron arranca con un `PATH` mínimo; lo defino completo para que encuentre `tar`, `rsync`, `flock` y el resto.
- `MAILTO=""`: cron intenta enviar por correo cualquier salida de la tarea. Sin servidor de correo, esa salida se pierde o genera errores; la vacío porque el script ya escribe todo en su log.
- `0 2 * * * root COMANDO`: los cinco campos de tiempo son minuto (`0`), hora (`2`), día del mes (`*`, todos), mes (`*`, todos) y día de la semana (`*`, todos). En `/etc/cron.d/` hay un sexto campo, el usuario que ejecuta (`root`), que no existe en el `crontab` personal.
- El archivo tiene que terminar con un salto de línea; el here document ya lo deja.
- `chmod 0644`: legible por todos, escribible solo por root. cron ignora archivos de `/etc/cron.d/` que sean escribibles por grupo u otros.

### 9.3 Probar que cron dispara

No voy a esperar a las 02:00. Creo una tarea de prueba para dos minutos más tarde:

```bash
M=$(date -d '+2 min' +%M)
H=$(date -d '+2 min' +%H)
echo "$M $H * * * root /usr/local/bin/sftp-backup.sh" | sudo tee /etc/cron.d/sftp-backup-test
sudo chmod 0644 /etc/cron.d/sftp-backup-test
sudo journalctl -u cron -f
```

- `date -d '+2 min' +%M`: minuto de dentro de dos minutos; `+%H`, la hora.
- `sftp-backup-test`: archivo aparte, para no tocar el definitivo.
- `journalctl -u cron -f`: sigue en vivo (`-f`) los mensajes del servicio cron.

Cuando aparezca una línea con `CMD (/usr/local/bin/sftp-backup.sh)`, corta con `Ctrl + C` y revisa:

```bash
sudo tail -n 6 /var/log/sftp-backup.log
sudo rm /etc/cron.d/sftp-backup-test
```

**Verificación:** el log muestra una ejecución completa con la hora de la prueba, y el archivo de prueba quedó borrado.

### 9.4 Rotar el log

```bash
sudo tee /etc/logrotate.d/sftp-backup >/dev/null <<'EOF'
/var/log/sftp-backup.log {
    weekly
    rotate 8
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root adm
}
EOF
sudo logrotate --debug /etc/logrotate.d/sftp-backup
```

- `/etc/logrotate.d/`: configuraciones adicionales que `logrotate` lee en su ejecución diaria.
- `weekly`: rota una vez por semana.
- `rotate 8`: conserva 8 rotaciones (unos dos meses de historia).
- `compress`: comprime los logs rotados.
- `delaycompress`: deja sin comprimir el más reciente, para poder leerlo directo con `less`.
- `missingok`: si el log no existe, no es error.
- `notifempty`: si está vacío, no lo rota.
- `create 0640 root adm`: después de rotar, crea un log nuevo con esos permisos, dueño y grupo. El grupo `adm` es el que en Ubuntu tiene lectura de logs.
- `logrotate --debug`: simula la rotación e imprime qué haría, sin tocar nada.

**Verificación:** la salida de `--debug` menciona `/var/log/sftp-backup.log` sin errores de sintaxis.

---

## Fase 10: Auditoría de espacio y "espacio fantasma"

**Objetivo:** entender por qué `du` y `df` pueden no coincidir, provocar a propósito el caso más común en producción y resolverlo sin reiniciar el servidor.

### 10.1 `du` y `df` miden cosas distintas

```bash
sudo du -sh /srv/sftp/*
sudo du -h --max-depth=1 /srv/backup
df -hT /srv/sftp /srv/backup
```

- `du`: recorre el árbol de directorios y suma el tamaño de cada archivo que **encuentra por su nombre**.
- `du -h --max-depth=1`: muestra cada subcarpeta del primer nivel y el total. Lo uso en `/srv/backup` porque ahí el comodín necesitaría `sudo sh -c`.
- `df`: pregunta directamente al sistema de archivos cuántos bloques tiene ocupados, **tengan nombre o no**.

Normalmente coinciden bastante. Si `df` dice mucho más que `du`, hay bloques ocupados por algo que ya no tiene nombre en ningún directorio.

### 10.2 Provocar espacio fantasma

```bash
sudo -v
sudo fallocate -l 500M /srv/sftp/fantasma.bin
df -h /srv/sftp
sudo sh -c 'exec 3< /srv/sftp/fantasma.bin; exec sleep 3600' &
sleep 1
sudo rm /srv/sftp/fantasma.bin
df -h /srv/sftp
sudo du -sh /srv/sftp
```

- `sudo -v`: renueva tu credencial de sudo para que el comando en segundo plano no se quede esperando contraseña.
- `fallocate -l 500M`: reserva 500 MB de bloques para el archivo de forma instantánea, sin escribirlos uno a uno.
- `sh -c 'exec 3< ARCHIVO; exec sleep 3600' &`: abre el archivo para lectura en el descriptor 3 y luego se reemplaza por `sleep 3600`, que hereda ese descriptor abierto. Representa a un proceso que tiene un archivo abierto: un servidor que escribe un log, una transferencia a medias, un proceso de compresión. El `&` lo deja en segundo plano.
- `rm`: borra el **nombre** del archivo. En Linux, los bloques solo se liberan cuando el archivo no tiene nombres **y** ningún proceso lo tiene abierto. Aquí todavía hay un proceso.

**Verificación:** después del `rm`, `df` sigue mostrando los 500 MB ocupados, pero `du` ya no los cuenta. Ese es el espacio fantasma.

### 10.3 Encontrarlo con `lsof +L1`

```bash
sudo lsof +L1 | grep -E 'COMMAND|/srv/sftp'
```

- `lsof`: lista archivos abiertos por procesos.
- `+L1`: muestra solo archivos con contador de enlaces (nombres en directorios) **menor que 1**, es decir, cero: archivos borrados que siguen abiertos.
- `grep -E 'COMMAND|/srv/sftp'`: deja el encabezado y las líneas de este filesystem.

Cómo leer la línea:

| Columna | Ejemplo | Significado |
|---|---|---|
| `COMMAND` | `sleep` | Programa que tiene el archivo abierto |
| `PID` | `4321` | Identificador del proceso |
| `USER` | `root` | Usuario dueño del proceso |
| `FD` | `3r` | Descriptor 3, abierto en lectura (`r`) |
| `SIZE/OFF` | `524288000` | Tamaño del archivo en bytes |
| `NLINK` | `0` | Cero nombres en disco: está borrado |
| `NAME` | `/srv/sftp/fantasma.bin (deleted)` | Ruta que tenía antes de borrarse |

### 10.4 Liberar el espacio

Tengo dos caminos. El primero sirve cuando no puedo detener el proceso (por ejemplo, un servicio en horario productivo): vaciar el archivo a través del propio descriptor.

```bash
PID=$(pgrep -f 'sleep 3600')
echo "PID: $PID"
sudo ls -l /proc/${PID}/fd/
sudo truncate -s 0 /proc/${PID}/fd/3
df -h /srv/sftp
```

- `pgrep -f 'sleep 3600'`: busca el PID comparando con la línea de comando completa (`-f`).
- `/proc/PID/fd/`: el kernel expone ahí cada descriptor abierto del proceso como un enlace. El 3 apunta a `fantasma.bin (deleted)`.
- `truncate -s 0`: deja el archivo en 0 bytes. Como lo hago a través del descriptor, alcanza al archivo borrado y los bloques se liberan aunque el proceso siga vivo.

El segundo camino es el definitivo: terminar o reiniciar el proceso que lo retiene. En un servicio real sería `systemctl restart SERVICIO`; aquí termino el `sleep`:

```bash
sudo kill "$PID"
sudo lsof +L1 | grep /srv/sftp || echo "Sin archivos borrados retenidos en /srv/sftp"
df -h /srv/sftp
sudo du -sh /srv/sftp
```

- `kill PID`: envía la señal de terminación (SIGTERM) al proceso.

**Verificación:** después de `truncate`, `df` ya recuperó los 500 MB; después de `kill`, `lsof +L1` no muestra nada en `/srv/sftp` y `df` y `du` vuelven a ser coherentes.

En producción, el caso típico es alguien que borra un log gigante con `rm` mientras el servicio sigue escribiéndolo. La forma correcta de vaciar un log activo es `truncate -s 0 ARCHIVO` sobre el archivo, nunca `rm`.

---

## Fase 11: Cierre y verificación integral

**Objetivo:** revisar de una vez que todo lo construido está en su lugar y dejar un punto de restauración del estado final.

```bash
findmnt -s -o TARGET,OPTIONS | grep -E '/srv/(sftp|backup)'
findmnt /srv/sftp; findmnt /srv/backup
sudo ls -lh /srv/backup/
ULTIMO=$(sudo sh -c 'ls -1t /srv/backup/sftp_backup_*.tar.gz | head -n 1')
sudo sha256sum -c "${ULTIMO}.sha256"
sudo ls -l /usr/local/bin/sftp-backup.sh /etc/cron.d/sftp-backup /etc/logrotate.d/sftp-backup
sudo tail -n 10 /var/log/sftp-backup.log
sudo lsof +L1 | grep -E '/srv/(sftp|backup)' || echo "Sin espacio fantasma"
df -hT /srv/sftp /srv/backup
```

- `findmnt -s -o TARGET,OPTIONS`: desde `fstab`, punto de montaje y opciones; `grep` filtra los dos discos de la clase.
- El resto repite verificaciones de fases anteriores en una sola pasada.

Lista de control:

| Comprobación | Resultado esperado |
|---|---|
| `nofail` en `fstab` | Presente en `/srv/sftp` y `/srv/backup` |
| Montajes activos | Ambos discos montados |
| Respaldo más reciente | `.tar.gz` y `.sha256` presentes; `sha256sum -c` responde `OK` |
| Espejo | `mirror_sftp` con el contenido de `/srv/sftp` |
| Script | Dueño `root:root`, permisos `-rwxr-x---` |
| cron | `/etc/cron.d/sftp-backup` con permisos `-rw-r--r--` y la línea `0 2 * * * root ...` |
| logrotate | `/etc/logrotate.d/sftp-backup` presente |
| Log | Última ejecución terminada en "Respaldo completado" |
| Espacio fantasma | Ninguno en `/srv/sftp` ni en `/srv/backup` |

Con todo en verde, apago la VM (`sudo poweroff`) y tomo un segundo snapshot en VMware llamado `clase07-final`. Con `antes-clase07` y `clase07-final` puedo volver al punto de partida para repetir la clase o al estado terminado para continuar con la siguiente.

Para destruir el laboratorio y reproducirlo desde cero, el procedimiento completo está en la sección "Destruir y volver a reproducir el laboratorio" del `README.md`.

