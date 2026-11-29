# Runbook: Cuotas de disco por usuario y por grupo en SFTP (Ubuntu 26.04 LTS)

![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04%20LTS-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![OpenSSH](https://img.shields.io/badge/OpenSSH-internal--sftp-0A66C2?style=flat-square&logo=openbsd&logoColor=white)
![ext4](https://img.shields.io/badge/ext4-%2Fdev%2Fsdb%20en%20%2Fsrv%2Fsftp-4B5563?style=flat-square&logo=linux&logoColor=white)
![quota](https://img.shields.io/badge/quota--tools-vfsv0%20%7C%20vfsv1-2EA44F?style=flat-square)

Este runbook se ejecuta de arriba hacia abajo, sin saltarse fases. Cada fase tiene cuatro partes: qué hacemos y por qué, el comando, la explicación de cada pieza y la verificación. Si la verificación no da lo esperado, me detengo ahí y lo resuelvo antes de seguir.

Valores que usamos en todo el laboratorio:

| Elemento | Valor |
|---|---|
| Disco de datos | `/dev/sdb` (4 GB) |
| Filesystem | `ext4` |
| Punto de montaje | `/srv/sftp` |
| Grupo compartido | `sftpusers` |
| Usuarios | `sftpuser01` a `sftpuser06` |
| Cuota por usuario | soft 300 MB (`307200` KiB) / hard 400 MB (`409600` KiB) |
| Cuota del grupo | soft 1,5 GB (`1572864` KiB) / hard 2 GB (`2097152` KiB) |
| Período de gracia | 3 días (`259200` segundos) |

---

## Fase 0: Preparación de la sesión

### 0.1 Tomar un snapshot de la VM

Antes de escribir un solo comando, en VMware: `VM > Snapshot > Take Snapshot`, con el nombre `antes-clase-06`. Vamos a editar `/etc/fstab`, y un error ahí puede impedir que la VM arranque. Con el snapshot, volver atrás toma segundos.

### 0.2 Abrir una terminal con sudo y definir la contraseña del laboratorio

```bash
sudo -v
PASS='LabSftp-2026'
echo "$PASS"
```

- `sudo -v`: pide la contraseña de sudo una vez y la deja en caché unos minutos. Lo hago al inicio para que los bucles de más adelante no se queden esperando una contraseña a mitad de camino.
- `PASS='LabSftp-2026'`: guardo en una variable de la terminal la contraseña que tendrán las 6 cuentas. Uso comillas simples para que Bash no interprete ningún carácter especial. Evito el signo `!` a propósito: en una terminal interactiva Bash lo usa para el historial y puede alterar el texto.
- `echo "$PASS"`: confirmo que la variable quedó bien.

Esta variable vive solo en esta terminal. Si la cierro, vuelvo a ejecutar la línea `PASS=...`.

Esta contraseña es para el laboratorio. En producción usaría autenticación por clave pública y contraseñas únicas por cuenta.

---

## Fase 1: Verificar el disco de datos

Lo primero es mirar, no tocar. Quiero confirmar que `/dev/sdb` existe, que tiene `ext4` y que está montado en `/srv/sftp`.

### 1.1 Revisar discos y montajes

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
df -hT /srv/sftp
findmnt /srv/sftp
```

- `lsblk`: lista los dispositivos de bloque (discos y particiones).
  - `-o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS`: muestra solo esas columnas: nombre, tamaño, tipo (`disk` o `part`), filesystem y dónde está montado.
- `df -hT /srv/sftp`: muestra el espacio usado y libre del filesystem que contiene `/srv/sftp`.
  - `-h`: tamaños legibles (`G`, `M`) en vez de bloques.
  - `-T`: agrega la columna con el tipo de filesystem.
- `findmnt /srv/sftp`: muestra qué dispositivo está montado en `/srv/sftp` y con qué opciones.

**Verificación.** Espero ver algo así:

```text
NAME   SIZE TYPE FSTYPE MOUNTPOINTS
sda     25G disk
├─sda1   1M part
└─sda2  25G part ext4   /
sdb      4G disk ext4   /srv/sftp
```

`sdb` tiene que aparecer con `FSTYPE` igual a `ext4` y `MOUNTPOINTS` igual a `/srv/sftp`. Si es así, salto directo a la Fase 2.

### 1.2 Solo si `/dev/sdb` no está preparado

Este paso es para quien no viene de la clase anterior. **`mkfs.ext4` borra todo el contenido del disco.** Antes de ejecutarlo confirmo con `lsblk` que `sdb` es el disco de 4 GB vacío y no el del sistema.

```bash
sudo mkfs.ext4 -L sftpdata /dev/sdb
sudo mkdir -p /srv/sftp
sudo blkid /dev/sdb
```

- `mkfs.ext4 -L sftpdata /dev/sdb`: crea un filesystem `ext4` en el disco completo. `-L sftpdata` le pone una etiqueta legible.
- `mkdir -p /srv/sftp`: crea el directorio que servirá de punto de montaje. `-p` crea también `/srv` si no existiera y no da error si ya existe.
- `blkid /dev/sdb`: muestra el `UUID` del filesystem recién creado. Lo copio, lo necesito en la línea siguiente.

Agrego la línea de montaje al final de `/etc/fstab` (reemplazando el UUID):

```bash
echo 'UUID=<UUID_DE_SDB>  /srv/sftp  ext4  defaults  0  2' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount /srv/sftp
```

- `sudo tee -a /etc/fstab`: `tee` escribe en el archivo lo que recibe por la tubería; `-a` agrega al final en vez de sobrescribir. Uso `tee` porque `sudo echo ... >> /etc/fstab` no funciona: la redirección `>>` la hace mi usuario, no root.
- `systemctl daemon-reload`: systemd genera unidades de montaje a partir de `/etc/fstab`; esto las regenera.
- `mount /srv/sftp`: monta usando lo que dice `fstab` para ese punto.

Vuelvo a ejecutar el paso 1.1 y confirmo que todo coincide.

---

## Fase 2: Instalar paquetes y comprobar el soporte del kernel

Necesito tres cosas: las herramientas de cuota, el servidor SSH y `sshpass` (solo para automatizar las pruebas de la Fase 10).

### 2.1 Instalar los paquetes

```bash
sudo apt update
sudo apt install -y quota openssh-server sshpass
quota --version
```

- `apt update`: descarga el índice actualizado de paquetes desde los repositorios configurados en `/etc/apt/sources.list.d/`.
- `apt install -y quota openssh-server sshpass`:
  - `quota`: trae `quotacheck`, `quotaon`, `quotaoff`, `setquota`, `edquota`, `repquota` y `quota`.
  - `openssh-server`: el demonio `sshd`, que también sirve SFTP. Si ya estaba instalado, `apt` lo indica y no hace nada.
  - `sshpass`: permite pasarle una contraseña a `sftp` de forma no interactiva. Lo uso solo en el laboratorio para probar las 6 cuentas en un bucle.
  - `-y`: responde "sí" automáticamente a la confirmación.
- `quota --version`: confirma que las herramientas quedaron instaladas.

### 2.2 Comprobar que el kernel tiene los módulos de cuota

```bash
find /lib/modules/"$(uname -r)" -type f -name 'quota_v*'
sudo modprobe quota_v2
lsmod | grep quota
```

- `uname -r`: devuelve la versión del kernel en ejecución, por ejemplo `7.0.0-15-generic`. `$(...)` reemplaza el comando por su salida.
- `find /lib/modules/<version> -type f -name 'quota_v*'`: busca, dentro de los módulos de ese kernel, archivos (`-type f`) cuyo nombre empiece con `quota_v`. Me interesa `quota_v2`, que implementa el formato de cuotas que vamos a usar.
- `modprobe quota_v2`: carga el módulo y sus dependencias (`quota_tree`). Normalmente el kernel lo carga solo cuando hace falta; lo hago a mano para detectar el problema ahora y no en la Fase 4.
- `lsmod | grep quota`: lista los módulos cargados y filtra los que contienen `quota`.

**Verificación.** `lsmod` muestra `quota_v2` y `quota_tree`.

**Si falla** (`find` no encuentra nada o `modprobe` dice `Module quota_v2 not found`): algunos kernels de Ubuntu para máquinas virtuales vienen con un set reducido de módulos. Se corrige así y se repite el paso:

```bash
sudo apt install -y linux-modules-extra-"$(uname -r)"
```

---

## Fase 3: Activar `usrquota` y `grpquota` en `/etc/fstab`

Las cuotas son una propiedad del montaje. Le digo al kernel, en el momento de montar `/srv/sftp`, que lleve la cuenta del espacio por usuario y por grupo.

### 3.1 Respaldar `/etc/fstab`

```bash
sudo cp /etc/fstab /etc/fstab.bak.$(date +%F)
ls -l /etc/fstab*
```

- `cp origen destino`: copia el archivo.
- `$(date +%F)`: se reemplaza por la fecha actual en formato `AAAA-MM-DD`. El respaldo queda como `/etc/fstab.bak.2026-11-29`, por ejemplo.
- `ls -l /etc/fstab*`: lista en formato largo todos los archivos que empiezan con `/etc/fstab`.

**Verificación.** Aparecen `/etc/fstab` y `/etc/fstab.bak.<fecha>` con el mismo tamaño.

### 3.2 Editar la línea de `/srv/sftp`

```bash
sudo nano /etc/fstab
```

Busco la línea que monta `/srv/sftp`. Cada línea de `fstab` tiene seis columnas separadas por espacios:

| Columna | Ejemplo | Significado |
|---|---|---|
| 1 | `UUID=...` | Qué se monta (identifico el filesystem por UUID, no por `/dev/sdb`, porque el nombre puede cambiar si se agregan discos) |
| 2 | `/srv/sftp` | Dónde se monta |
| 3 | `ext4` | Tipo de filesystem |
| 4 | `defaults` | Opciones de montaje |
| 5 | `0` | `dump`: respaldo con la herramienta `dump` (0 = no) |
| 6 | `2` | Orden de `fsck` al arrancar (1 = raíz, 2 = resto, 0 = nunca) |

Solo cambio la cuarta columna, agregando `usrquota,grpquota` separadas por coma y **sin espacios**:

```text
UUID=<UUID_DE_SDB>  /srv/sftp  ext4  defaults,usrquota,grpquota  0  2
```

- `usrquota`: el kernel contabiliza bloques e inodos por usuario propietario de cada archivo.
- `grpquota`: lo mismo, por grupo propietario de cada archivo.

Guardo con `Ctrl+O`, `Enter`, y salgo con `Ctrl+X`.

### 3.3 Validar la sintaxis antes de aplicar

```bash
sudo findmnt --verify --verbose
```

- `findmnt --verify`: lee `/etc/fstab` y revisa que cada línea sea válida: que el UUID exista, que el directorio exista, que el tipo de filesystem sea conocido.
- `--verbose`: muestra el detalle de lo que revisó en cada línea.

**Verificación.** Termina con `0 parse errors, 0 errors`. Puede haber advertencias (`warnings`) sobre otras líneas; lo que no puede haber es errores.

**Si falla:** casi siempre es un espacio después de la coma (`defaults, usrquota`). Lo corrijo en `nano`. Si no encuentro el problema, restauro el respaldo con `sudo cp /etc/fstab.bak.<fecha> /etc/fstab` y repito el 3.2.

### 3.4 Aplicar las opciones sin reiniciar

```bash
sudo systemctl daemon-reload
sudo mount -o remount /srv/sftp
findmnt -no OPTIONS /srv/sftp
```

- `systemctl daemon-reload`: regenera las unidades de montaje de systemd con el `fstab` nuevo. Si no lo hago, systemd puede seguir usando las opciones viejas y mostrar un aviso.
- `mount -o remount /srv/sftp`: vuelve a montar el filesystem con las opciones que ahora tiene `fstab`, sin desmontarlo. Los archivos abiertos no se ven afectados.
- `findmnt -no OPTIONS /srv/sftp`:
  - `-n`: sin encabezado.
  - `-o OPTIONS`: solo la columna de opciones.

**Verificación.** La salida contiene `usrquota` y `grpquota`, por ejemplo:

```text
rw,relatime,quota,usrquota,grpquota
```

---

## Fase 4: Crear las bases de datos de cuota y encender el control

Que el montaje tenga `usrquota` no basta. El kernel necesita dos archivos donde guardar, por cada usuario y grupo, cuánto llevan usado y cuáles son sus límites. Esos archivos los crea `quotacheck`.

### 4.1 Generar `aquota.user` y `aquota.group`

```bash
sudo quotacheck -cugmv /srv/sftp
ls -l /srv/sftp/aquota.*
```

- `quotacheck`: recorre todo el filesystem, suma cuánto ocupa cada usuario y cada grupo, y escribe el resultado.
  - `-c`: crea los archivos de cuota desde cero.
  - `-u`: calcula y guarda el uso por usuario (`aquota.user`).
  - `-g`: calcula y guarda el uso por grupo (`aquota.group`).
  - `-m`: no intenta remontar el filesystem como solo lectura durante el recorrido. Sin esta opción `quotacheck` se niega a trabajar sobre un filesystem montado y en uso.
  - `-v`: muestra lo que va haciendo.
- `ls -l /srv/sftp/aquota.*`: lista los dos archivos creados en la raíz del filesystem.

**Verificación.** Existen `/srv/sftp/aquota.user` y `/srv/sftp/aquota.group`, propiedad de `root`, con permisos `-rw-------`.

`quotacheck` puede mostrar una advertencia sobre "journaled quota". Es informativa: ext4 recomienda las cuotas con journal, pero el formato que usamos funciona correctamente y es el que mejor muestra cómo trabajan las cuotas por dentro.

### 4.2 Encender las cuotas

```bash
sudo quotaon -uvg /srv/sftp
sudo quotaon -pa
```

- `quotaon -uvg /srv/sftp`: activa el control. A partir de aquí el kernel revisa los límites en cada escritura.
  - `-u`: cuotas de usuario.
  - `-g`: cuotas de grupo.
  - `-v`: confirma en pantalla lo que activó.
- `quotaon -pa`:
  - `-p`: solo imprime el estado, no cambia nada.
  - `-a`: para todos los filesystems con cuotas en `fstab`.

**Verificación.**

```text
group quota on /srv/sftp (/dev/sdb) is on
user quota on /srv/sftp (/dev/sdb) is on
```

**Si falla** con `No such process` o `Quota format not supported in kernel`: falta el módulo `quota_v2`. Vuelvo a la Fase 2.2.

---

## Fase 5: Crear el grupo, los 6 usuarios y sus jaulas

### Cómo tiene que quedar cada jaula

OpenSSH es estricto con `ChrootDirectory`: el directorio raíz de la jaula, **y todos los directorios que están por encima de él**, deben pertenecer a `root` y no pueden tener permiso de escritura para el grupo ni para otros. Si no se cumple, `sshd` corta la conexión. Por eso el usuario no puede escribir en `/srv/sftp/sftpuser01`; le doy una subcarpeta `upload` donde sí puede.

| Ruta | Propietario | Permisos | Por qué |
|---|---|---|---|
| `/srv` | `root:root` | `0755` | Ancestro de la jaula |
| `/srv/sftp` | `root:root` | `0755` | Ancestro de la jaula |
| `/srv/sftp/sftpuser01` | `root:root` | `0755` | Raíz de la jaula, el usuario la ve como `/` |
| `/srv/sftp/sftpuser01/upload` | `sftpuser01:sftpusers` | `2770` | Única carpeta escribible |

### Por qué el `setgid` en `upload` es clave para la cuota de grupo

La cuota de grupo cuenta los archivos según **el grupo propietario del archivo**. Cuando `useradd` crea `sftpuser01`, también crea un grupo privado llamado `sftpuser01`, que es su grupo primario. Sin `setgid`, cada archivo subido quedaría con grupo `sftpuser01` y la cuota del grupo `sftpusers` nunca lo vería.

El bit `setgid` (el `2` de `2770`) en un directorio obliga a que todo lo que se cree dentro herede el grupo del directorio, es decir `sftpusers`. Así cada archivo suma a la vez a la cuota de su usuario y a la cuota del grupo.

```mermaid
flowchart LR
    A["sftpuser01 sube<br/>archivo.bin"] --> B["upload/ tiene setgid<br/>grupo sftpusers"]
    B --> C["archivo.bin queda<br/>sftpuser01:sftpusers"]
    C --> D{"Kernel revisa<br/>ambas cuotas"}
    D --> E["Usuario sftpuser01<br/>hard 400 MB"]
    D --> F["Grupo sftpusers<br/>hard 2 GB"]
    E --> G{"¿Alguna<br/>superada?"}
    F --> G
    G -->|"No"| H["Escritura aceptada"]
    G -->|"Sí"| I["EDQUOT:<br/>Disk quota exceeded"]
```

### 5.1 Asegurar los permisos de los directorios padre

```bash
sudo chown root:root /srv /srv/sftp
sudo chmod 0755 /srv /srv/sftp
ls -ld /srv /srv/sftp
```

- `chown root:root`: cambia propietario (`root`) y grupo (`root`).
- `chmod 0755`: `rwx` para el dueño, `r-x` para grupo y otros. Nadie salvo root puede escribir.
- `ls -ld`: muestra los datos del directorio en sí (`-d`), no su contenido, en formato largo (`-l`).

**Verificación.** Ambos muestran `drwxr-xr-x root root`.

### 5.2 Crear el grupo compartido

```bash
sudo groupadd -f sftpusers
getent group sftpusers
```

- `groupadd -f sftpusers`: crea el grupo. `-f` hace que no dé error si ya existe (útil si repito el laboratorio).
- `getent group sftpusers`: consulta la base de grupos del sistema (`/etc/group`).

**Verificación.** Devuelve una línea como `sftpusers:x:1001:` (el número puede variar).

### 5.3 Crear las 6 cuentas y sus jaulas

```bash
for u in sftpuser01 sftpuser02 sftpuser03 sftpuser04 sftpuser05 sftpuser06; do
  id "$u" &>/dev/null || sudo useradd -M -d "/srv/sftp/$u" -s /usr/sbin/nologin -G sftpusers -c "Cuenta SFTP laboratorio" "$u"
  echo "$u:$PASS" | sudo chpasswd
  sudo install -d -o root -g root -m 0755 "/srv/sftp/$u"
  sudo install -d -o "$u" -g sftpusers -m 2770 "/srv/sftp/$u/upload"
done
```

El bucle `for u in ...; do ... done` repite el bloque una vez por cada nombre, guardándolo en la variable `u`.

- `id "$u" &>/dev/null || ...`: `id` consulta si el usuario existe. `&>/dev/null` descarta su salida. `||` ejecuta lo que sigue solo si `id` falló, es decir, solo si el usuario no existe. Así el bucle se puede repetir sin errores.
- `useradd`:
  - `-M`: no crea el directorio home ni copia los archivos de `/etc/skel`. Lo creo yo con los permisos exactos que exige el chroot.
  - `-d "/srv/sftp/$u"`: define el home. `sshd` lo usará como raíz de la jaula gracias a `%h` (Fase 6).
  - `-s /usr/sbin/nologin`: shell que rechaza cualquier sesión interactiva.
  - `-G sftpusers`: agrega el usuario al grupo `sftpusers` como grupo secundario. Su grupo primario sigue siendo el privado (`sftpuser01`).
  - `-c "..."`: comentario descriptivo que queda en `/etc/passwd`.
- `echo "$u:$PASS" | sudo chpasswd`: `chpasswd` lee líneas `usuario:contraseña` y las guarda cifradas en `/etc/shadow`.
- `install -d -o root -g root -m 0755 "/srv/sftp/$u"`: `install -d` crea un directorio y en el mismo paso fija propietario (`-o`), grupo (`-g`) y modo (`-m`). Reemplaza a `mkdir` + `chown` + `chmod` y además corrige los permisos si el directorio ya existía.
- `install -d -o "$u" -g sftpusers -m 2770 "/srv/sftp/$u/upload"`:
  - `2`: bit `setgid`.
  - `7`: `rwx` para el dueño (el usuario).
  - `7`: `rwx` para el grupo `sftpusers`.
  - `0`: nada para otros.

### 5.4 Verificar cuentas y permisos

```bash
getent group sftpusers
for u in sftpuser0{1..6}; do id "$u"; done
getent passwd sftpuser01
ls -ld /srv/sftp/sftpuser01 /srv/sftp/sftpuser01/upload
```

- `sftpuser0{1..6}`: Bash expande las llaves a `sftpuser01 ... sftpuser06`.
- `id "$u"`: muestra UID, grupo primario y grupos secundarios.
- `getent passwd sftpuser01`: muestra la línea de `/etc/passwd` con home y shell.

**Verificación.**

```text
sftpusers:x:1001:sftpuser01,sftpuser02,sftpuser03,sftpuser04,sftpuser05,sftpuser06
uid=1002(sftpuser01) gid=1002(sftpuser01) groups=1002(sftpuser01),1001(sftpusers)
...
sftpuser01:x:1002:1002:Cuenta SFTP laboratorio:/srv/sftp/sftpuser01:/usr/sbin/nologin
drwxr-xr-x  2 root       root      4096 ... /srv/sftp/sftpuser01
drwxrws---  2 sftpuser01 sftpusers 4096 ... /srv/sftp/sftpuser01/upload
```

La `s` en `rws` de la carpeta `upload` es el `setgid`. Si en su lugar aparece `x`, el bit no quedó puesto.

---

## Fase 6: Configurar OpenSSH para el grupo `sftpusers`

Hasta ahora las cuentas existen, pero nada impide que `sshd` les ofrezca algo más que SFTP. En esta fase defino que cualquier miembro de `sftpusers` entra solo por SFTP y encerrado en su home.

### 6.1 Crear el archivo de configuración

Ubuntu carga automáticamente todo archivo `*.conf` del directorio `/etc/ssh/sshd_config.d/`. Prefiero un archivo propio antes que editar `/etc/ssh/sshd_config`: queda aislado, es fácil de revisar y para revertir basta con borrarlo.

```bash
sudo nano /etc/ssh/sshd_config.d/60-sftpusers.conf
```

Contenido:

```text
# Clase 06 - Cuentas SFTP enjauladas con cuota
Match Group sftpusers
    ChrootDirectory %h
    ForceCommand internal-sftp -u 0007
    PasswordAuthentication yes
    AllowTcpForwarding no
    AllowAgentForwarding no
    PermitTunnel no
    X11Forwarding no
```

Línea por línea:

- `60-` en el nombre: los archivos se leen en orden alfabético; el número me permite controlar el orden si hay otros archivos en el directorio.
- `Match Group sftpusers`: todo lo que sigue aplica solo a usuarios que pertenecen al grupo `sftpusers`, aunque sea como grupo secundario.
- `ChrootDirectory %h`: `%h` se reemplaza por el home del usuario (`/srv/sftp/sftpuser01`). Ese directorio pasa a ser su `/`.
- `ForceCommand internal-sftp -u 0007`: ignora cualquier comando que pida el cliente y ejecuta el servidor SFTP integrado en `sshd`. Uso `internal-sftp` porque dentro de la jaula no existe `/usr/lib/openssh/sftp-server`. `-u 0007` fija la máscara de permisos: los archivos subidos quedan accesibles para dueño y grupo, y cerrados para otros.
- `PasswordAuthentication yes`: permite contraseña para este grupo. Lo dejo explícito porque algunas imágenes de Ubuntu la desactivan por defecto.
- `AllowTcpForwarding no`, `AllowAgentForwarding no`, `PermitTunnel no`, `X11Forwarding no`: cierran los usos de SSH que no son transferencia de archivos (túneles, reenvío de puertos, del agente y gráfico).

Guardo y salgo (`Ctrl+O`, `Enter`, `Ctrl+X`).

### 6.2 Validar y aplicar

```bash
sudo sshd -t
sudo sshd -T -C user=sftpuser01,host=localhost,addr=127.0.0.1 | grep -Ei 'chrootdirectory|forcecommand|passwordauthentication'
sudo systemctl restart ssh
systemctl status ssh --no-pager
```

- `sshd -t`: modo prueba. Lee toda la configuración y reporta errores sin tocar el servicio. Si no imprime nada, está bien.
- `sshd -T -C user=...,host=...,addr=...`: `-T` imprime la configuración efectiva; `-C` simula una conexión con esos datos, de modo que veo qué valores le aplicarán a `sftpuser01` después de resolver el bloque `Match`.
- `grep -Ei '...'`: filtra esas tres directivas. `-E` habilita la alternativa con `|`; `-i` ignora mayúsculas.
- `systemctl restart ssh`: reinicia el servicio para que lea la configuración nueva. En Ubuntu el servicio se llama `ssh`, no `sshd`.
- `systemctl status ssh --no-pager`: muestra el estado sin abrir el paginador.

**Verificación.**

```text
passwordauthentication yes
chrootdirectory /srv/sftp/sftpuser01
forcecommand internal-sftp -u 0007
```

Y el servicio aparece `active (running)`.

**Si falla** con `Missing privilege separation directory: /run/sshd`: el directorio se crea cuando el servicio arranca. Ejecuto `sudo systemctl start ssh` y repito `sshd -t`.

---

## Fase 7: Probar el acceso antes de poner límites

Pruebo el acceso ahora, con las cuotas encendidas pero sin límites asignados. Si algo falla aquí, sé que es SSH y no las cuotas.

### 7.1 Confirmar que SSH interactivo está bloqueado

```bash
ssh sftpuser01@localhost
```

La primera vez pregunta si confío en la clave del servidor: respondo `yes`. Ingreso la contraseña del laboratorio.

**Verificación.** La conexión se cierra con un mensaje como `This service allows sftp connections only.` No hay shell. Eso es lo que quiero.

### 7.2 Entrar por SFTP y recorrer la jaula

```bash
sftp sftpuser01@localhost
```

Dentro del prompt `sftp>`:

```text
pwd
ls -la
cd upload
put /etc/hostname prueba.txt
ls -l
cd /
cd ..
pwd
bye
```

- `pwd`: muestra el directorio remoto actual. Debe ser `/`, que en realidad es `/srv/sftp/sftpuser01`.
- `ls -la`: solo se ve `upload`. El usuario no ve el resto del servidor.
- `cd upload` y `put /etc/hostname prueba.txt`: sube un archivo local (`/etc/hostname`) con el nombre `prueba.txt`.
- `cd /` seguido de `cd ..` y `pwd`: intento salir de la jaula. Sigo en `/`.
- `bye`: cierra la sesión.

### 7.3 Confirmar propietario y grupo del archivo subido

```bash
ls -l /srv/sftp/sftpuser01/upload/
sudo rm -f /srv/sftp/sftpuser01/upload/prueba.txt
```

**Verificación.** El archivo aparece como `-rw-rw---- sftpuser01 sftpusers`. El grupo es `sftpusers` gracias al `setgid`. Si apareciera `sftpuser01 sftpuser01`, la cuota de grupo no funcionaría: hay que revisar la Fase 5.3. Después borro el archivo de prueba.

---

## Fase 8: Asignar los límites

### Conceptos que uso en esta fase

- **Límite blando (soft):** se puede superar. Desde ese momento corre un período de gracia. Si el usuario no baja del límite antes de que termine, el blando pasa a comportarse como duro y no puede escribir más.
- **Límite duro (hard):** no se puede superar nunca. La escritura que lo cruzaría falla con `Disk quota exceeded`.
- **Bloques:** las herramientas de cuota cuentan el espacio en bloques de 1 KiB. Por eso 300 MB se escribe `307200` (300 x 1024) y 2 GB se escribe `2097152` (2 x 1024 x 1024).
- **Inodos:** cantidad de archivos y directorios. `0` significa sin límite.

### 8.1 Cuota individual para cada usuario

```bash
for u in sftpuser0{1..6}; do
  sudo setquota -u "$u" 307200 409600 0 0 /srv/sftp
done
```

`setquota` recibe los argumentos en un orden fijo:

| Posición | Valor | Significado |
|---|---|---|
| `-u "$u"` | `sftpuser01` ... | Aplica a ese usuario |
| 1 | `307200` | Límite blando de bloques (300 MB) |
| 2 | `409600` | Límite duro de bloques (400 MB) |
| 3 | `0` | Límite blando de inodos (sin límite) |
| 4 | `0` | Límite duro de inodos (sin límite) |
| 5 | `/srv/sftp` | Filesystem donde se aplica |

Las versiones actuales de `setquota` aceptan también sufijos (`300M 400M`). Uso KiB para que se entienda qué guarda realmente el sistema.

Alternativa interactiva para un usuario: `sudo edquota -u sftpuser01` abre un editor con los mismos campos.

### 8.2 Cuota del grupo `sftpusers`

```bash
sudo setquota -g sftpusers 1572864 2097152 0 0 /srv/sftp
```

- `-g sftpusers`: aplica al grupo.
- `1572864`: límite blando, 1,5 GB.
- `2097152`: límite duro, 2 GB.
- `0 0`: sin límite de inodos.
- `/srv/sftp`: filesystem.

Alternativa interactiva: `sudo edquota -g sftpusers`.

### 8.3 Período de gracia

```bash
sudo setquota -t -u 259200 259200 /srv/sftp
sudo setquota -t -g 259200 259200 /srv/sftp
```

- `-t`: modo "tiempo de gracia". Fija el valor para todo el filesystem, no para una cuenta en particular.
- `-u` / `-g`: período para cuotas de usuario y de grupo.
- Primer `259200`: gracia para bloques, 3 días en segundos (3 x 24 x 3600).
- Segundo `259200`: gracia para inodos.

Alternativa interactiva: `sudo edquota -t` (usuarios) y `sudo edquota -g -t` (grupos).

---

## Fase 9: Auditar la configuración

```bash
sudo repquota -us /srv/sftp
sudo repquota -gs /srv/sftp
sudo quota -vs sftpuser01
sudo quota -gvs sftpusers
```

- `repquota`: reporte de todas las cuentas de un filesystem.
  - `-u`: usuarios. `-g`: grupos.
  - `-s`: tamaños legibles (`M`, `G`) en lugar de KiB.
- `quota -vs sftpuser01`: reporte de una sola cuenta.
  - `-v`: muestra el filesystem aunque el uso sea cero.
  - `-s`: tamaños legibles.
- `quota -gvs sftpusers`: lo mismo para el grupo (`-g`).

**Verificación.** En `repquota -us` aparecen las 6 cuentas con `300M` en la columna `soft` y `400M` en `hard`. En `repquota -gs` aparece `sftpusers` con `1536M` y `2048M`. Las columnas son:

| Columna | Significado |
|---|---|
| `--` / `+-` | Primer signo: bloques; segundo: inodos. `+` indica que se superó el blando |
| `used` | Espacio usado |
| `soft` / `hard` | Límites |
| `grace` | Tiempo restante de gracia (vacío si no se superó el blando) |

---

## Fase 10: Pruebas de los límites

Hago tres pruebas, de menor a mayor complejidad: el blando de un usuario, el duro de un usuario y el duro del grupo.

### 10.1 Superar el límite blando (sftpuser01, 320 MB)

```bash
dd if=/dev/zero of=/tmp/prueba_320m.bin bs=1M count=320 status=progress
sftp sftpuser01@localhost
```

- `dd`: copia datos en bloques.
  - `if=/dev/zero`: lee de un dispositivo que entrega ceros sin fin.
  - `of=/tmp/prueba_320m.bin`: archivo de salida, en `/tmp` (disco del sistema, fuera de las cuotas).
  - `bs=1M`: bloques de 1 MiB.
  - `count=320`: 320 bloques, 320 MiB.
  - `status=progress`: muestra el avance.

Dentro de `sftp>`:

```text
put /tmp/prueba_320m.bin upload/prueba_320m.bin
bye
```

```bash
sudo quota -vs sftpuser01
```

**Verificación.** La subida termina bien (320 MB está por debajo del duro). En `quota` aparece un `*` junto al uso, que indica que superó el blando, y en la columna `grace` aparece `3days` o `71:59` contando hacia atrás.

Limpio antes de seguir:

```bash
sudo rm -f /srv/sftp/sftpuser01/upload/prueba_320m.bin /tmp/prueba_320m.bin
```

### 10.2 Chocar con el límite duro de un usuario (sftpuser01, 450 MB)

```bash
dd if=/dev/zero of=/tmp/prueba_450m.bin bs=1M count=450 status=progress
sftp sftpuser01@localhost
```

Dentro de `sftp>`:

```text
cd upload
put /tmp/prueba_450m.bin
ls -l
bye
```

**Verificación por SFTP.** La transferencia se corta cerca del 88 % (400 de 450 MB) con un error de escritura del lado remoto. El protocolo SFTP no tiene un código específico para cuota, así que el cliente muestra un mensaje genérico (`Failure` o `Couldn't write to remote file`). En `ls -l` queda un archivo parcial de unos 400 MB.

Para ver el error exacto del kernel, repito la escritura localmente como ese usuario:

```bash
sudo rm -f /srv/sftp/sftpuser01/upload/prueba_450m.bin
sudo -u sftpuser01 dd if=/dev/zero of=/srv/sftp/sftpuser01/upload/directo.bin bs=1M count=450
sudo quota -vs sftpuser01
```

- `sudo -u sftpuser01`: ejecuta el comando con la identidad de `sftpuser01`. Funciona aunque su shell sea `nologin`, porque no abre una shell, ejecuta `dd` directamente.

**Verificación.**

```text
dd: error writing '/srv/sftp/sftpuser01/upload/directo.bin': Disk quota exceeded
```

`quota` muestra el uso en `400M`, exactamente el duro.

Limpio:

```bash
sudo rm -f /srv/sftp/sftpuser01/upload/directo.bin /tmp/prueba_450m.bin
```

El archivo parcial siempre hay que borrarlo: aunque la subida falló, el espacio que alcanzó a escribir sigue contando para la cuota.

### 10.3 Chocar con el límite duro del grupo (6 usuarios, 380 MB cada uno)

Cada usuario por separado está bajo su límite (380 < 400 MB). Pero sumados dan 2280 MB y el grupo tiene un duro de 2048 MB. El que sube al final se queda sin espacio aunque su cuota personal tenga margen.

```bash
dd if=/dev/zero of=/tmp/prueba_380m.bin bs=1M count=380 status=progress
for u in sftpuser0{1..6}; do
  echo "== $u =="
  echo 'put /tmp/prueba_380m.bin upload/prueba_380m.bin' | \
    sshpass -p "$PASS" sftp -o BatchMode=no -o StrictHostKeyChecking=accept-new -o PubkeyAuthentication=no -b - "$u"@localhost
  sudo repquota -gs /srv/sftp | grep sftpusers
done
```

- `echo 'put ...' |`: envía el comando SFTP por la tubería.
- `sshpass -p "$PASS"`: entrega la contraseña cuando `sftp` la pide.
- `sftp -b -`: modo lote; lee los comandos desde la entrada estándar (`-`) y termina con error si alguno falla.
- `-o BatchMode=no`: el modo lote desactiva por defecto las preguntas de contraseña; esta opción las vuelve a permitir para que `sshpass` pueda responder. Tiene que ir antes de `-b`.
- `-o StrictHostKeyChecking=accept-new`: acepta la clave del servidor si es la primera vez, sin preguntar.
- `-o PubkeyAuthentication=no`: no intenta claves, va directo a contraseña.
- `\` al final de la línea: continúa el comando en la línea siguiente.
- `repquota -gs ... | grep sftpusers`: después de cada subida muestro cómo crece el uso del grupo.

**Verificación.**

| Usuario | Uso acumulado del grupo | Resultado esperado |
|---|---|---|
| sftpuser01 | ~380 MB | OK |
| sftpuser02 | ~760 MB | OK |
| sftpuser03 | ~1140 MB | OK |
| sftpuser04 | ~1520 MB | OK |
| sftpuser05 | ~1900 MB | OK, el grupo supera el blando (1536 MB): aparece `+-` y corre la gracia |
| sftpuser06 | ~2048 MB | Falla a mitad de camino: el grupo llega a su duro |

Lo confirmo con:

```bash
sudo repquota -us /srv/sftp
sudo repquota -gs /srv/sftp
```

`sftpuser06` aparece con unos 148 MB (bajo su límite personal) y el grupo `sftpusers` aparece en `2048M`, su duro. Esta es la prueba de que el límite de grupo protege el disco aunque ningún usuario haya pasado su límite individual.

### 10.4 Limpieza final de las pruebas

```bash
sudo rm -f /srv/sftp/sftpuser0{1..6}/upload/prueba_380m.bin
rm -f /tmp/prueba_380m.bin
sudo repquota -us /srv/sftp
sudo repquota -gs /srv/sftp
```

**Verificación.** Todos los usuarios y el grupo vuelven a uso cercano a cero, con las marcas `--` y sin tiempo de gracia corriendo. Los límites siguen configurados.

---

## Diagnóstico de problemas frecuentes

| Síntoma | Causa probable | Qué hago |
|---|---|---|
| `findmnt --verify` muestra errores | Espacio o coma de más en la columna de opciones | Corregir la línea o restaurar `/etc/fstab.bak.<fecha>` |
| `findmnt -no OPTIONS` no muestra `usrquota` | Faltó `daemon-reload` o el `remount` | Repetir Fase 3.4 |
| `quotaon`: `Quota format not supported in kernel` | Falta el módulo `quota_v2` | `sudo apt install -y linux-modules-extra-$(uname -r)` y `sudo modprobe quota_v2` |
| `quotacheck` se niega a ejecutar | Faltó la opción `-m` | Usar `quotacheck -cugmv` |
| SFTP cierra la conexión justo después de la contraseña | La jaula o algún directorio padre no es `root:root 0755` | Revisar con `ls -ld /srv /srv/sftp /srv/sftp/<usuario>` y ver `sudo journalctl -u ssh -n 30` |
| `Permission denied` al hacer `put` | `upload` sin permisos de escritura para el usuario | Repetir Fase 5.3 |
| Archivos subidos con grupo `sftpuserXX` | Falta el `setgid` en `upload` | `sudo chmod 2770 /srv/sftp/<usuario>/upload` y `sudo chgrp sftpusers` de los archivos existentes |
| `repquota` muestra uso que no cuadra | Se borraron o movieron archivos con las cuotas apagadas | `sudo quotaoff -uvg /srv/sftp`, `sudo quotacheck -ugmv /srv/sftp`, `sudo quotaon -uvg /srv/sftp` |
| `sshpass` se queda colgado | Falta `-o BatchMode=no` o va después de `-b` | Ordenar las opciones como en 10.3 |

---

## Checklist de cierre

- [ ] `/srv/sftp` montado con `usrquota,grpquota` (`findmnt -no OPTIONS /srv/sftp`).
- [ ] `aquota.user` y `aquota.group` presentes y cuotas activas (`quotaon -pa`).
- [ ] 6 usuarios en `sftpusers`, shell `nologin`, jaula `root:root 0755`, `upload` `2770`.
- [ ] `sshd` aplica chroot e `internal-sftp` al grupo (`sshd -T -C ...`).
- [ ] SSH interactivo rechazado, SFTP funcionando y encerrado en la jaula.
- [ ] Límites asignados y visibles en `repquota -us` y `repquota -gs`.
- [ ] Prueba de blando: aparece gracia.
- [ ] Prueba de duro por usuario: `Disk quota exceeded`.
- [ ] Prueba de duro por grupo: el sexto usuario bloqueado con su cuota personal disponible.
- [ ] Archivos de prueba borrados de `/srv/sftp` y de `/tmp`.

Para desmontar el laboratorio y volver a empezar, la sección 6 del `README.md` tiene el procedimiento completo.

