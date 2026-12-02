# Laboratorio integral de repaso: disco dedicado, Nginx, SFTP enjaulado y cuotas

![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-VM_con_2_discos-607078?style=flat-square&logo=vmware&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-servidor_web-009639?style=flat-square&logo=nginx&logoColor=white)
![OpenSSH](https://img.shields.io/badge/OpenSSH-internal--sftp_%2B_chroot-0A66C2?style=flat-square&logo=openssh&logoColor=white)
![ext4](https://img.shields.io/badge/ext4-usrquota_%2B_grpquota-4B5563?style=flat-square)
![Disco](https://img.shields.io/badge/Disco_adicional-4_GB-7C3AED?style=flat-square)

Este laboratorio junta en un solo ejercicio lo que vimos de la clase 1 a la clase 6. Partimos de una máquina virtual con dos discos y terminamos con un servidor web que sirve desde un disco propio, dos usuarios que publican archivos por SFTP sin poder salir de su carpeta, y cuotas que impiden que cualquiera de ellos llene el disco.

Lo armé para dictarlo yo y para que, si lo vuelvo a abrir dentro de unos meses, pueda seguirlo sin acordarme de nada. Cada paso del `runbook.md` explica qué hace cada comando y por qué va en ese orden.

## Qué se aprende y en qué fase aparece

Voy de lo más simple a lo más complejo. Cada fase se apoya en la anterior, así que no conviene saltarse ninguna.

| Fase | Tema | Idea central |
|------|------|--------------|
| 0 | Preparar la VM | Snapshot de seguridad y disco adicional |
| 1 | Diagnóstico | Saber qué disco es el del sistema antes de tocar nada |
| 2 | Paquetes | Instalar lo que se va a usar |
| 3 | Partición, ext4 y montaje | Del disco crudo a un directorio usable que sobrevive al reinicio |
| 4 | Nginx | Servir contenido desde el disco nuevo |
| 5 | SFTP enjaulado | Usuarios que solo transfieren archivos |
| 6 | Cuotas | Límites por usuario y por grupo |
| 7 | Pruebas y inodos | Comprobar que todo se comporta como se diseñó |
| 8 | Destrucción | Dejar la VM limpia para repetir |

## Prerequisites

| Requisito | Detalle |
|-----------|---------|
| Hipervisor | VMware Workstation o Fusion, con permiso para editar la VM |
| Sistema | Ubuntu Server o Desktop 24.04 LTS dentro de la VM |
| Discos | Disco del sistema (por ejemplo `/dev/sda`) y un disco adicional vacío de 4 GB (por ejemplo `/dev/sdb`) |
| Usuario | Una cuenta con `sudo` |
| Red | Salida a internet para `apt`, y que el anfitrión alcance la VM (NAT o puente) |
| Conocimientos | Moverse por la terminal, editar un archivo con `nano` y entender la diferencia entre disco, partición y sistema de archivos |

Una advertencia que repito en el runbook: todos los comandos de disco asumen que el disco vacío es `/dev/sdb`. Si en tu VM aparece con otro nombre, lo cambias en cada comando. Nunca se trabaja sobre el disco que contiene `/`.

## Estructura del repositorio

```text
.
├── README.md      Este documento: contexto, requisitos, flujo y cómo repetir el laboratorio
└── runbook.md     Guía de ejecución fase por fase, con cada comando explicado
```

## Estructura que queda en la VM al terminar

Es el resultado del laboratorio, no parte del repositorio. Sirve para comprobar que llegaste al estado correcto.

```text
/srv/webdata                      Punto de montaje del disco adicional (ext4, label WEBDATA)
├── lost+found                    Lo crea mkfs.ext4 para recuperar fragmentos tras un fsck
├── aquota.user                   Base de datos de cuotas de usuario
├── aquota.group                  Base de datos de cuotas de grupo
├── html                          Document root de Nginx
│   ├── index.html
│   └── version.txt               Con atributo append-only (chattr +a)
└── chroot                        Raíz de las jaulas SFTP
    ├── webpub01                  Jaula del usuario 1 (root:root, 0755)
    │   └── releases              Única carpeta escribible (root:webeditors, 2770)
    └── webpub02                  Jaula del usuario 2
        └── releases
```

## Arquitectura

```mermaid
flowchart TD
    VM["VM Ubuntu 24.04 en VMware"] --> SDA["Disco del sistema<br/>/dev/sda montado en /"]
    VM --> SDB["Disco adicional 4 GB<br/>/dev/sdb1 ext4 WEBDATA<br/>montado en /srv/webdata"]
    SDB --> HTML["/srv/webdata/html<br/>Document root de Nginx"]
    SDB --> CH["/srv/webdata/chroot<br/>Jaulas SFTP"]
    HTML --> NGX["Nginx<br/>puerto 80"]
    CH --> U1["webpub01<br/>cuota 400 MB / 500 MB"]
    CH --> U2["webpub02<br/>cuota 400 MB / 500 MB"]
    U1 --> G["Grupo webeditors<br/>cuota 1.5 GB / 2 GB"]
    U2 --> G
```

La idea de fondo: todo lo que puede crecer (contenido web y subidas) vive en `/srv/webdata`. Si ese disco se llena, el sistema operativo sigue funcionando.

## Orden de las fases

```mermaid
flowchart LR
    F0["0. Preparar VM"] --> F1["1. Diagnóstico"]
    F1 --> F2["2. Paquetes"]
    F2 --> F3["3. Partición,<br/>ext4 y fstab"]
    F3 --> F4["4. Nginx"]
    F4 --> F5["5. Usuarios SFTP<br/>y sshd"]
    F5 --> F6["6. Cuotas"]
    F6 --> F7["7. Pruebas"]
    F7 --> F8["8. Destrucción"]
```

El orden no es arbitrario. Nginx y los usuarios SFTP necesitan que el disco ya esté montado. Las cuotas necesitan que existan los usuarios y que el montaje tenga las opciones `usrquota` y `grpquota`. Las pruebas necesitan todo lo anterior.

## Cómo se usa el runbook

1. Abro `runbook.md` y lo sigo de arriba hacia abajo, sin saltar fases.
2. Cada fase tiene el mismo formato: objetivo, comandos exactos, explicación de cada comando y opción, y una verificación al final.
3. No avanzo a la fase siguiente hasta que la verificación de la actual da el resultado esperado. Si algo falla, lo resuelvo ahí; arrastrar un error hasta la fase 6 vuelve el diagnóstico mucho más difícil.
4. Los bloques de código se ejecutan en la VM, con una sesión con `sudo`. Los comandos que modifican archivos de configuración hacen primero una copia de respaldo con sufijo `.bak.lab`, y esas copias se usan en la fase 8.
5. Para dictarlo en clase, uso la fase 1 para que los alumnos entiendan el estado inicial, y dejo las pruebas de la fase 7 para que sean ellos quienes provoquen el error de cuota.

## Cómo destruir y volver a reproducir el laboratorio

Hay dos caminos. Elijo según el tiempo y lo que quiero enseñar.

```mermaid
flowchart TD
    Q{"Qué necesito"} -->|"Repetir rápido, sin explicar la limpieza"| S["Revertir el snapshot<br/>creado en la fase 0"]
    Q -->|"Enseñar el desmontaje ordenado"| M["Ejecutar la fase 8<br/>del runbook"]
    S --> R["VM en estado inicial<br/>con el disco de 4 GB vacío"]
    M --> R
    R --> N["Empezar de nuevo en la fase 1"]
```

**Camino rápido: revertir el snapshot.** En la fase 0 creo un snapshot de la VM antes de tocar nada. Revertirlo devuelve el sistema operativo a su estado original. Si el disco adicional se agregó después del snapshot, queda fuera de él, así que dejo el disco agregado antes de tomar el snapshot.

**Camino didáctico: fase 8 del runbook.** Deshace los cambios en orden inverso al que se hicieron: quita atributos de inodo, restaura Nginx y sshd, borra usuarios y grupo, apaga las cuotas, desmonta, limpia `/etc/fstab` y borra la firma del disco. Al terminar, `lsblk` muestra `/dev/sdb` sin particiones y se puede empezar de nuevo desde la fase 1.

Las dos opciones llevan al mismo punto de partida. Lo que cambia es que la fase 8 repasa todo lo aprendido, pero al revés.

## Archivos del laboratorio

* `README.md`: contexto, requisitos, estructura, arquitectura y cómo repetir el laboratorio.
* `runbook.md`: ejecución completa fase por fase, con explicación de cada comando.
