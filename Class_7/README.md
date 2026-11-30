# Clase 07 — Respaldos, retención y resiliencia de montajes en un servidor SFTP

![Ubuntu Server](https://img.shields.io/badge/Ubuntu_Server-26.04_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-Workstation_%7C_ESXi-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-scripting-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![GNU tar](https://img.shields.io/badge/GNU_tar-gzip_%2B_sha256-A42E2B?style=for-the-badge&logo=gnu&logoColor=white)
![rsync](https://img.shields.io/badge/rsync-espejo_--delete-0A66C2?style=for-the-badge)
![cron](https://img.shields.io/badge/cron-diario_02%3A00-6E40C9?style=for-the-badge)
![systemd](https://img.shields.io/badge/systemd-fstab_nofail-2EA44F?style=for-the-badge)
![lsof](https://img.shields.io/badge/lsof-%2BL1-F2994A?style=for-the-badge)

![Requiere](https://img.shields.io/badge/Requiere-SFTP_con_chroot_operativo-informational?style=flat-square)
![Requiere](https://img.shields.io/badge/Requiere-%2Fsrv%2Fsftp_en_disco_dedicado_con_cuotas-informational?style=flat-square)
![Acceso](https://img.shields.io/badge/Acceso-SSH_%2B_sudo-lightgrey?style=flat-square)
![Disco extra](https://img.shields.io/badge/Disco_extra-%E2%89%A5_20_GB-orange?style=flat-square)

---

## Qué es este laboratorio

En las clases anteriores dejamos funcionando un servidor SFTP con usuarios enjaulados (chroot), un disco dedicado montado en `/srv/sftp` y cuotas por usuario y grupo. Ese servidor ya recibe archivos. Esta clase trata de lo que viene después, que es justamente lo que más horas consume cuando uno opera un servidor así en una empresa:

1. Que un disco secundario dañado o ausente no deje al servidor colgado en el arranque.
2. Que los datos de `/srv/sftp` tengan respaldo fechado, verificado y restaurable.
3. Que exista además un espejo actualizado para recuperar un archivo en segundos.
4. Que los respaldos viejos se borren solos antes de que llenen el disco.
5. Que todo eso corra sin que nadie tenga que acordarse de ejecutarlo.
6. Que, cuando `df` diga que el disco está lleno y `du` diga que no, sepas exactamente dónde mirar.

Al terminar, el servidor queda con un segundo disco para respaldos, una tarea nocturna que genera, verifica, sincroniza y purga, y tú con el criterio para diagnosticar los incidentes de almacenamiento más comunes.

## Por qué estos temas y no otros

Los tickets de almacenamiento que más veo en servidores de transferencia de archivos se repiten casi siempre:

| Incidente | Causa típica | Lo que practicamos |
|---|---|---|
| El servidor no arranca después de un reinicio | Un disco de datos falló y `/etc/fstab` lo exige para bootear | `nofail` y `x-systemd.device-timeout` |
| Un usuario borró algo y no hay cómo recuperarlo | No había respaldo, o había uno que nunca se probó | `tar` fechado, `gzip -t`, `sha256sum`, restauración real |
| El disco de respaldo llegó al 100 % | Respaldos diarios sin política de retención | `find -mtime +7 -delete` dentro de un script |
| El respaldo de anoche no se ejecutó | Dependía de que alguien lo lanzara a mano | `cron` + log + `logrotate` |
| Se borró un archivo enorme y el espacio no se liberó | Un proceso sigue teniendo abierto el archivo borrado | `du` vs `df`, `lsof +L1`, `/proc/PID/fd` |

## Qué vas a practicar

- Agregar un disco virtual en VMware, particionarlo, formatearlo y montarlo de forma persistente por UUID.
- Usar `nofail` en `/etc/fstab`, verificar que realmente quedó aplicado y probarlo con un reinicio controlado.
- Crear respaldos comprimidos con `tar`, excluir lo que no corresponde respaldar y comprobar su integridad.
- Restaurar un respaldo completo y un archivo puntual, y compararlos contra el origen.
- Mantener un espejo con `rsync`, entender la barra final y usar `--delete` sin miedo gracias a `--dry-run`.
- Escribir un script de respaldo con bloqueo, validación de montajes, control de errores y log.
- Programarlo con `cron`, probar que dispara y rotar su log con `logrotate`.
- Provocar a propósito un caso de "espacio fantasma" y resolverlo sin reiniciar el servidor.

## Prerequisites

| Tipo | Requisito | Cómo lo compruebo |
|---|---|---|
| Hipervisor | VMware Workstation, Fusion o ESXi con permiso para agregar discos a la VM | Abrir la configuración de la VM |
| Sistema | Ubuntu Server 26.04 LTS | `lsb_release -a` |
| Estado previo | `/srv/sftp` montado desde un disco dedicado, con `usrquota,grpquota` | `findmnt /srv/sftp` |
| Estado previo | Al menos un usuario SFTP enjaulado con un subdirectorio escribible (en el curso usamos `upload/`) | `ls -l /srv/sftp` |
| Acceso | Usuario administrador con `sudo` y acceso SSH a la VM | `sudo -v` |
| Almacenamiento | Espacio libre en el host para un disco virtual nuevo de 20 GB o más | Ver el datastore o la carpeta de la VM |
| Paquetes | `tar`, `gzip`, `rsync`, `lsof`, `parted`, `cron`, `logrotate` | Se instalan en la Fase 0 del runbook |
| Conocimientos | Navegar por la terminal, editar con `nano`, entender permisos y dueños en Linux | — |

Si alguno de los requisitos de "estado previo" no se cumple, no conviene empezar esta clase: varias verificaciones del runbook asumen que el servidor SFTP ya funciona.

## Estructura del repositorio

```text
clase-07-respaldos-sftp/
├── README.md     Este archivo: contexto, alcance, prerequisites y cómo reproducir el laboratorio
└── runbook.md    Guía de ejecución fase por fase, con cada comando y cada opción explicados
```

El repositorio solo contiene documentación. Todo lo que se crea durante la clase vive en el servidor, y queda así:

```text
/etc/
├── fstab                        Se modifica: disco de respaldo nuevo y nofail en /srv/sftp
├── fstab.antes-clase07          Copia de fstab tomada antes de tocar nada (sirve para revertir)
├── cron.d/sftp-backup           Programación diaria del respaldo
└── logrotate.d/sftp-backup      Rotación semanal del log del respaldo
/usr/local/bin/
└── sftp-backup.sh               Script de respaldo, verificación, espejo y retención
/var/log/
└── sftp-backup.log              Registro de cada ejecución del script
/run/
└── sftp-backup.lock             Candado que impide dos ejecuciones simultáneas
/srv/
├── sftp/                        Disco de datos (ya existía): jaulas de los usuarios SFTP
└── backup/                      Disco de respaldo nuevo (se crea en esta clase), permisos 0700
    ├── sftp_backup_AAAA-MM-DD_HHMM.tar.gz
    ├── sftp_backup_AAAA-MM-DD_HHMM.tar.gz.sha256
    └── mirror_sftp/             Espejo sincronizado de /srv/sftp
/var/tmp/
├── restore_test/                Restauración completa de prueba (se borra al final)
└── restore_uno/                 Restauración de un solo archivo (se borra al final)
```

## Vista general

Esta es la arquitectura que queda montada al terminar. Hay dos discos virtuales con roles distintos: el de datos recibe lo que suben los usuarios y el de respaldo recibe lo que genera el script. Ambos están en `/etc/fstab` con `nofail`, así que la falla de cualquiera de ellos no impide que el sistema arranque, y el script se niega a trabajar si alguno no está montado.

```mermaid
flowchart LR
    CLIENTE["Cliente SFTP"] -->|"sftp, puerto 22, chroot"| SFTP

    subgraph VM["VM Ubuntu Server 26.04 LTS en VMware"]
        direction LR
        CRON["cron<br/>/etc/cron.d/sftp-backup<br/>todos los días 02:00"] --> SCRIPT["/usr/local/bin/sftp-backup.sh"]

        subgraph DISCO_DATOS["Disco de datos (nofail)"]
            SFTP[("/srv/sftp")]
        end

        subgraph DISCO_RESPALDO["Disco de respaldo (nofail)"]
            TAR["sftp_backup_FECHA.tar.gz<br/>+ archivo .sha256"]
            MIRROR["mirror_sftp/"]
        end

        SFTP -.->|"lectura"| SCRIPT
        SCRIPT -->|"tar + gzip -t + sha256sum"| TAR
        SCRIPT -->|"rsync -aHAX --delete"| MIRROR
        SCRIPT -->|"find -mtime +7 -delete"| TAR
        SCRIPT -->|"registro"| LOG["/var/log/sftp-backup.log"]
    end
```

El laboratorio avanza de lo simple a lo compuesto. Primero preparo el terreno, después practico cada herramienta por separado y a mano, y recién al final las junto en un script automatizado. Así, cuando el script falle algún día, el alumno sabe ejecutar cada pieza suelta para encontrar cuál se rompió.

```mermaid
flowchart TB
    subgraph P1["Bloque 1: Preparación"]
        direction LR
        F0["Fase 0<br/>Acceso, paquetes y snapshot"] --> F1["Fase 1<br/>Datos de prueba y acceso SFTP"] --> F2["Fase 2<br/>Disco de respaldo"] --> F3["Fase 3<br/>nofail y prueba de arranque"]
    end
    subgraph P2["Bloque 2: Herramientas a mano"]
        direction LR
        F4["Fase 4<br/>Respaldo con tar"] --> F5["Fase 5<br/>Restauración"] --> F6["Fase 6<br/>Espejo con rsync"] --> F7["Fase 7<br/>Retención con find"]
    end
    subgraph P3["Bloque 3: Automatización y operación"]
        direction LR
        F8["Fase 8<br/>Script de respaldo"] --> F9["Fase 9<br/>cron y logrotate"] --> F10["Fase 10<br/>Espacio fantasma"] --> F11["Fase 11<br/>Cierre y verificación"]
    end
    P1 --> P2 --> P3
```

## Cómo usar el runbook.md

El `runbook.md` está escrito para seguirse de arriba hacia abajo, sin saltarse fases. Cada fase tiene la misma forma:

1. **Objetivo**: qué voy a conseguir y por qué va en ese lugar del orden.
2. **Comandos**: bloques listos para copiar. Cada bloque se ejecuta completo antes de pasar al siguiente.
3. **Qué hace cada parte**: comando por comando, opción por opción, y qué es cada archivo y directorio que aparece.
4. **Verificación**: lo que tiene que verse en pantalla. Si no se ve, no se avanza.

Convenciones que uso en todo el documento:

- Lo que aparece en `MAYÚSCULAS` dentro de un comando (`IP_DEL_SERVIDOR`, `alumno1`, `/dev/sdX`) es un valor que tú reemplazas por el de tu máquina.
- Los comandos se ejecutan en la VM conectado por SSH con el usuario administrador, salvo que el runbook diga explícitamente "en tu equipo" o "en VMware".
- Uso `sudo` comando por comando en lugar de abrir una shell de root. Es más lento de escribir, pero obliga a pensar qué necesita privilegios y deja cada acción registrada.
- Al inicio de la Fase 0 defino dos variables de sesión (`SFTP_USER` y `UPLOAD_DIR`). Cada vez que abras una sesión SSH nueva, o después de un reinicio, vuelve a pegar ese bloque.
- Las fases 4 a 7 se hacen a mano a propósito. El script de la Fase 8 repite esos mismos pasos, y la idea es que el alumno reconozca cada línea del script porque ya la ejecutó antes.

Puntos donde detengo al grupo para conversar antes de seguir:

- Después de la Fase 3: por qué `nofail` no aparece en `findmnt` normal y sí en `findmnt -s`.
- Después de la Fase 5: un respaldo que no se ha restaurado nunca es una suposición, no un respaldo.
- Después de la Fase 6: qué pasa si el origen de un `rsync --delete` está vacío.
- Después de la Fase 8: la relación entre `nofail` y la validación `mountpoint` del script.

## Qué queda fuera de esta clase

Para no mezclar temas, esta clase no cubre: copias fuera del servidor (offsite), cifrado de respaldos, snapshots a nivel de LVM o del hipervisor como estrategia de respaldo, ni monitoreo con alertas. El script queda preparado para crecer hacia eso, y lo retomamos en clases posteriores.

## Destruir y volver a reproducir el laboratorio

Hay dos formas. La primera es la que uso en clase porque deja la VM exactamente como estaba; la segunda sirve para entender qué se modificó y para cuando no hay snapshot.

### Opción A: revertir el snapshot de VMware (recomendada)

En la Fase 0 se toma un snapshot llamado `antes-clase07`.

1. Apaga la VM.
2. En VMware, abre el administrador de snapshots de la VM y revierte a `antes-clase07`.
3. Si el disco de respaldo se agregó después del snapshot, VMware lo deja fuera de la configuración pero el archivo `.vmdk` puede seguir en la carpeta de la VM. Bórralo desde la carpeta o el datastore si ya no lo necesitas.
4. Enciende la VM y comprueba que `/etc/fstab` no tiene la línea de `/srv/backup`:

```bash
grep -n "/srv/backup" /etc/fstab || echo "Sin rastros de la clase 07 en fstab"
```

### Opción B: desmontaje manual, paso a paso

Ejecuta en este orden. Antes de empezar, vuelve a definir las variables de sesión y la variable del disco con el valor que usaste en la Fase 2:

```bash
export SFTP_USER="alumno1"
export UPLOAD_DIR="/srv/sftp/${SFTP_USER}/upload"
DISCO="/dev/sdX"
PART="${DISCO}1"
```

1. Quitar la automatización, el script y sus rastros:

```bash
sudo rm -f /etc/cron.d/sftp-backup /etc/cron.d/sftp-backup-test
sudo rm -f /etc/logrotate.d/sftp-backup
sudo rm -f /usr/local/bin/sftp-backup.sh
sudo rm -f /var/log/sftp-backup.log*
sudo rm -f /run/sftp-backup.lock
```

2. Borrar los datos de prueba y las restauraciones temporales:

```bash
sudo rm -rf "${UPLOAD_DIR}/lab07"
sudo rm -rf /var/tmp/restore_test /var/tmp/restore_uno
sudo rmdir /mnt/prueba_nofail 2>/dev/null || true
```

3. Desmontar el disco de respaldo y devolver `/etc/fstab` a su estado original:

```bash
sudo umount /srv/backup
sudo cp /etc/fstab.antes-clase07 /etc/fstab
sudo systemctl daemon-reload
sudo findmnt --verify
```

Restaurar la copia también quita `nofail` de `/srv/sftp`, que es justamente el estado con el que empezó la clase.

4. Borrar las firmas del disco de respaldo y el punto de montaje. Antes de `wipefs`, confirma con `lsblk` que `DISCO` apunta al disco de 20 GB y no al de datos:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL,MOUNTPOINTS
sudo wipefs -a "$PART"
sudo wipefs -a "$DISCO"
sudo rmdir /srv/backup
```

5. En VMware, con la VM apagada, quita el disco virtual de respaldo de la configuración y elimina su archivo `.vmdk`.

6. Comprobación final:

```bash
findmnt /srv/sftp
ls /etc/cron.d/ /usr/local/bin/
ls -d /srv/backup 2>/dev/null || echo "/srv/backup ya no existe"
```

### Volver a reproducir

Con la VM en el estado inicial, se abre `runbook.md` y se empieza otra vez desde la Fase 0. El laboratorio está pensado para repetirse completo; los nombres de archivo llevan fecha y hora, así que no hay choques entre una ejecución y la siguiente.

