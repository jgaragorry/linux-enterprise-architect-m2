# Clase 06: Cuotas de disco por usuario y por grupo en un servidor SFTP multiusuario

![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![OpenSSH](https://img.shields.io/badge/OpenSSH-internal--sftp%20%2B%20Chroot-0A66C2?style=for-the-badge&logo=openbsd&logoColor=white)
![Filesystem](https://img.shields.io/badge/Filesystem-ext4-4B5563?style=for-the-badge&logo=linux&logoColor=white)
![Quota](https://img.shields.io/badge/quota--tools-usrquota%20%7C%20grpquota-2EA44F?style=for-the-badge)
![Shell](https://img.shields.io/badge/Shell-Bash-121011?style=for-the-badge&logo=gnubash&logoColor=white)
![Hipervisor](https://img.shields.io/badge/Hipervisor-VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Nivel](https://img.shields.io/badge/Nivel-Intermedio-F59E0B?style=for-the-badge)
![Duracion](https://img.shields.io/badge/Duraci%C3%B3n-90%20a%20120%20min-7C3AED?style=for-the-badge)

---

## 1. Qué es este laboratorio y para qué sirve

Esta clase continúa el laboratorio del servidor SFTP seguro. En las clases anteriores separamos los datos en un disco propio (`/dev/sdb`, 4 GB, `ext4`, montado en `/srv/sftp`) y enjaulamos a un usuario con `ChrootDirectory`. Ahora pasamos a un escenario que se parece mucho más a producción: varias cuentas compartiendo el mismo disco.

El problema que resolvemos es concreto. Si seis clientes suben archivos al mismo filesystem y no hay límites, basta con que uno suba un respaldo enorme para llenar el disco y dejar al resto sin servicio. Lo controlo en dos niveles:

| Nivel | Qué limita | Comando | Valores del laboratorio |
|---|---|---|---|
| Usuario | Lo que puede ocupar cada cuenta (`sftpuser01` a `sftpuser06`) | `setquota -u` | soft 300 MB / hard 400 MB |
| Grupo | Lo que ocupan, sumados, todos los archivos del grupo `sftpusers` | `setquota -g` | soft 1,5 GB / hard 2 GB |

Hago la cuenta en voz alta con ustedes: 6 usuarios por 400 MB da 2,4 GB. Eso es más que el techo del grupo (2 GB). Lo diseñé así a propósito: el límite por usuario protege a cada cliente de los demás, y el límite de grupo protege al disco completo aunque todos lleguen a su tope al mismo tiempo. En la última fase lo comprobamos en vivo.

Al terminar, cada estudiante debería poder:

1. Verificar el estado de un disco de datos y su filesystem antes de tocarlo.
2. Activar `usrquota` y `grpquota` en `/etc/fstab` y aplicarlas sin reiniciar.
3. Crear las bases de datos de cuota con `quotacheck` y encender el control con `quotaon`.
4. Aprovisionar 6 cuentas SFTP enjauladas, sin shell, con un directorio `upload` que usa `setgid`.
5. Configurar OpenSSH para que el grupo `sftpusers` solo pueda usar SFTP dentro de su jaula.
6. Asignar límites blandos, duros y períodos de gracia, y auditarlos con `repquota` y `quota`.
7. Demostrar el límite blando, el límite duro por usuario y el límite duro del grupo.

---

## 2. Prerequisites

![VM](https://img.shields.io/badge/VM-2%20vCPU%20%7C%202%20GB%20RAM-374151?style=flat-square)
![Disco SO](https://img.shields.io/badge/%2Fdev%2Fsda-Sistema%20operativo-374151?style=flat-square)
![Disco datos](https://img.shields.io/badge/%2Fdev%2Fsdb-4%20GB%20ext4-374151?style=flat-square)
![Acceso](https://img.shields.io/badge/Acceso-sudo-374151?style=flat-square)
![Red](https://img.shields.io/badge/Red-salida%20a%20repos%20Ubuntu-374151?style=flat-square)

Antes de empezar reviso esto con cada estudiante:

- Una VM en VMware con Ubuntu Server 26.04 LTS instalada en `/dev/sda`.
- Un segundo disco virtual de 4 GB conectado como `/dev/sdb`. Si viene de la clase anterior, ya está formateado en `ext4` y montado en `/srv/sftp`. Si no, el runbook incluye el paso para prepararlo.
- Un usuario con permisos `sudo`.
- Salida a internet hacia los repositorios de Ubuntu (para `apt`).
- Al menos 1 GB libre en `/tmp` (el disco del sistema), porque ahí generamos los archivos de prueba.
- Un snapshot de la VM tomado antes de la Fase 1. Es la forma más rápida de volver atrás si algo sale mal (ver sección 6).

Conocimientos previos que asumo: moverse por la terminal, editar con `nano`, leer permisos en formato `rwx` y octal.

---

## 3. Estructura del repositorio

```text
clase-06-sftp-cuotas/
├── README.md     Contexto, prerequisites, flujo general, cómo usar el runbook y cómo destruir/reproducir
└── runbook.md    Guía de ejecución fase por fase: comando, archivo, directorio, explicación y verificación
```

No dejé scripts aparte a propósito: quiero que cada comando se escriba y se entienda en el runbook. Lo que el laboratorio crea o modifica en el servidor queda así:

```text
/
├── etc/
│   ├── fstab                                 Se le agregan usrquota,grpquota a la línea de /srv/sftp
│   ├── fstab.bak.AAAA-MM-DD                  Respaldo que tomamos antes de editar
│   └── ssh/sshd_config.d/
│       └── 60-sftpusers.conf                 Bloque Match Group sftpusers (chroot + internal-sftp)
└── srv/
    └── sftp/                                 Punto de montaje de /dev/sdb (root:root 0755)
        ├── aquota.user                       Base de datos de cuotas por usuario
        ├── aquota.group                      Base de datos de cuotas por grupo
        ├── lost+found/                       Creado por mkfs.ext4, no se toca
        ├── sftpuser01/                       Raíz de la jaula (root:root 0755)
        │   └── upload/                       Única carpeta escribible (sftpuser01:sftpusers 2770)
        ├── ...
        └── sftpuser06/
            └── upload/
```

---

## 4. Vista general del flujo

### 4.1 Arquitectura

```mermaid
flowchart TB
    subgraph VM["VM VMware - Ubuntu 26.04 LTS"]
        direction TB
        SDA["/dev/sda<br/>Sistema operativo"]
        SSHD["sshd (OpenSSH)<br/>Match Group sftpusers<br/>ChrootDirectory %h<br/>ForceCommand internal-sftp"]
        subgraph SDB["/dev/sdb 4 GB - ext4 - /srv/sftp<br/>defaults,usrquota,grpquota"]
            direction TB
            GQ["Cuota del grupo sftpusers<br/>soft 1,5 GB / hard 2 GB"]
            U1["sftpuser01/upload<br/>soft 300 MB / hard 400 MB"]
            U2["sftpuser02/upload<br/>soft 300 MB / hard 400 MB"]
            UN["sftpuser03 .. 06/upload<br/>soft 300 MB / hard 400 MB"]
            GQ --- U1
            GQ --- U2
            GQ --- UN
        end
    end
    CLIENTE["Cliente SFTP"] -->|"puerto 22"| SSHD
    SSHD -->|"escritura en la jaula"| SDB
```

### 4.2 Orden de las fases

```mermaid
flowchart LR
    F0["Fase 0<br/>Snapshot y<br/>convenciones"] --> F1["Fase 1<br/>Verificar<br/>disco"]
    F1 --> F2["Fase 2<br/>Paquetes y<br/>módulos"]
    F2 --> F3["Fase 3<br/>fstab con<br/>usrquota/grpquota"]
    F3 --> F4["Fase 4<br/>quotacheck<br/>quotaon"]
    F4 --> F5["Fase 5<br/>Grupo, usuarios<br/>y jaulas"]
    F5 --> F6["Fase 6<br/>sshd chroot"]
    F6 --> F7["Fase 7<br/>Probar acceso"]
    F7 --> F8["Fase 8<br/>Asignar<br/>cuotas"]
    F8 --> F9["Fase 9<br/>Auditar"]
    F9 --> F10["Fase 10<br/>Pruebas soft,<br/>hard y grupo"]
```

El orden no es caprichoso. Las cuotas se activan sobre el filesystem antes de crear usuarios porque así `quotacheck` parte de un disco casi vacío. Las cuentas se crean antes de configurar `sshd` porque el bloque `Match Group` necesita que el grupo exista. Y las cuotas se asignan después de probar el acceso, para que, si algo falla, sepamos si es un problema de SSH o de cuotas, no de ambos mezclados.

---

## 5. Cómo se usa el runbook.md

Así lo trabajo en clase:

1. **Una fase a la vez.** Cada fase termina con un bloque de verificación. No paso a la siguiente hasta que la verificación da lo esperado en todas las máquinas del grupo.
2. **Cada fase tiene la misma estructura:** qué vamos a hacer y por qué, el comando exacto, la explicación de cada opción, archivo y directorio, y la verificación con la salida esperada.
3. **Los comandos se copian tal cual.** Donde hay algo que cada estudiante debe reemplazar (por ejemplo el UUID), lo marco con `<MAYUSCULAS_ENTRE_ANGULOS>`.
4. **Los recuadros "Si falla"** tienen el error más común de ese paso y cómo salir de él. Al final del runbook hay una tabla de diagnóstico más completa.
5. **Todo se ejecuta en la misma terminal** con un usuario que tenga `sudo`. En la Fase 0 definimos una variable (`PASS`) que se usa más adelante; si se cierra la terminal, hay que volver a definirla.

Para el instructor: las fases 1 a 4 son las que más fallan por detalles (una coma de más en `fstab`, un módulo de kernel ausente). Conviene recorrer el aula después de la Fase 3.

---

## 6. Cómo destruir y volver a reproducir el laboratorio

Hay dos caminos. Uso el primero cuando el tiempo apremia y el segundo cuando quiero que practiquen la reversión, que también es un contenido de la clase.

### 6.1 Camino rápido: snapshot de VMware

En VMware: `VM > Snapshot > Revert to Snapshot` y elijo el snapshot tomado en la Fase 0. La VM vuelve exactamente al estado previo y el runbook se puede ejecutar de nuevo desde la Fase 1.

### 6.2 Camino manual: revertir paso a paso

Se ejecuta en este orden. El orden importa: primero se apagan las cuotas, después se borran sus archivos y recién al final se quita la opción de montaje.

```bash
# 1. Apagar el control de cuotas de usuario y grupo en /srv/sftp
sudo quotaoff -uvg /srv/sftp

# 2. Quitar la configuración SFTP del grupo y validar sshd antes de reiniciarlo
sudo rm -f /etc/ssh/sshd_config.d/60-sftpusers.conf
sudo sshd -t && sudo systemctl restart ssh

# 3. Borrar las 6 cuentas (userdel también elimina su grupo privado) y el grupo compartido
for u in sftpuser01 sftpuser02 sftpuser03 sftpuser04 sftpuser05 sftpuser06; do
  sudo userdel "$u"
done
sudo groupdel sftpusers

# 4. Borrar las jaulas y las bases de datos de cuota
#    Revisar dos veces la ruta antes de dar Enter: rm -rf no pide confirmación.
sudo rm -rf /srv/sftp/sftpuser0{1..6}
sudo rm -f /srv/sftp/aquota.user /srv/sftp/aquota.group

# 5. Restaurar fstab desde el respaldo (reemplazar la fecha por la del archivo que muestra ls)
ls -l /etc/fstab.bak.*
sudo cp /etc/fstab.bak.<AAAA-MM-DD> /etc/fstab
sudo findmnt --verify
sudo systemctl daemon-reload
sudo mount -o remount /srv/sftp

# 6. Comprobar que el sistema quedó limpio
findmnt -no OPTIONS /srv/sftp        # ya no debe aparecer usrquota ni grpquota
getent group sftpusers               # no debe devolver nada
ls -la /srv/sftp                     # solo debe quedar lost+found (y lo que existía antes)
```

Qué hace cada bloque:

- `quotaoff -uvg`: apaga (`off`) el control de cuotas de usuario (`-u`) y grupo (`-g`) mostrando el detalle (`-v`). Si borro `aquota.*` con las cuotas encendidas, el kernel sigue usando esos archivos y queda un estado inconsistente.
- `sshd -t && systemctl restart ssh`: `-t` valida la sintaxis de la configuración; el `&&` hace que el reinicio ocurra solo si la validación pasó. Así nunca dejo `sshd` caído por un error de configuración.
- `userdel "$u"`: elimina la cuenta de `/etc/passwd`, `/etc/shadow` y su grupo privado. No borra la jaula porque esta pertenece a `root`; por eso la borro aparte en el paso 4.
- `sftpuser0{1..6}`: expansión de llaves de Bash; se convierte en `sftpuser01 sftpuser02 ... sftpuser06`.
- `cp /etc/fstab.bak.<fecha> /etc/fstab` seguido de `findmnt --verify`: restauro y valido antes de remontar. Un `fstab` roto puede dejar la VM sin arrancar.

Con eso el sistema queda igual que al inicio de la Fase 3 (los paquetes instalados se mantienen, no estorban). Para reproducir, se vuelve a ejecutar el runbook desde la Fase 3. Si también quiero practicar la instalación, agrego `sudo apt purge -y quota sshpass` y parto desde la Fase 2.

