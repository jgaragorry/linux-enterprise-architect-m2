# Laboratorio: servidor web con disco de datos dedicado

![Versión](https://img.shields.io/badge/versi%C3%B3n-1.0.0-1e6fb8)
![Sistema](https://img.shields.io/badge/SO-Ubuntu%20%7C%20Debian-E95420?logo=ubuntu&logoColor=white)
![Nginx](https://img.shields.io/badge/web-Nginx-009639?logo=nginx&logoColor=white)
![Sistema de archivos](https://img.shields.io/badge/filesystem-ext4-6f42c1)
![Shell](https://img.shields.io/badge/shell-Bash-4EAA25?logo=gnubash&logoColor=white)
![Requisito de disco](https://img.shields.io/badge/disco%20secundario-4%20GB-f59e0b)
![Privilegios](https://img.shields.io/badge/privilegios-sudo-b91c1c)
![Duración](https://img.shields.io/badge/duraci%C3%B3n-25%20a%2030%20min-374151)

## Qué es este laboratorio

En este laboratorio vas a publicar la página de un negocio ficticio, Handyman Pro, con Nginx. La particularidad es dónde vive el contenido: no en el disco del sistema operativo, sino en un segundo disco que tú mismo vas a particionar, formatear y montar.

Lo uso para enseñar dos cosas que en el trabajo real casi siempre van juntas: administrar almacenamiento y administrar un servicio. Separar los datos del sistema permite respaldarlos por su cuenta, evita que el contenido llene el disco raíz y deja más claro qué se puede reconstruir y qué hay que conservar.

Al terminar tendrás:

- La página disponible en `http://TU_IP`.
- Los archivos del sitio en `/dev/sdb1`, montado en `/srv/webdata`.
- Un montaje que se mantiene después de reiniciar.

Y deberías poder explicar:

- La diferencia entre disco, partición, sistema de archivos y punto de montaje.
- Por qué en `/etc/fstab` usamos el UUID y no el nombre `sdb`.
- Cómo activa Nginx un sitio y cómo validar su configuración antes de aplicarla.

## Prerequisites

| Requisito | Detalle | Cómo comprobarlo |
|---|---|---|
| Máquina virtual | Ubuntu o Debian con systemd. Usa una VM de práctica, nunca un servidor con datos reales | `cat /etc/os-release` |
| Privilegios | Usuario con `sudo` | `sudo -l` |
| Disco secundario | 4 GB, sin datos que quieras conservar. En esta guía es `/dev/sdb` | `lsblk` |
| Red | Salida a los repositorios de paquetes | `sudo apt update` |
| Acceso web | Puerto 80/TCP abierto hacia la VM (firewall local y, en la nube, reglas del proveedor) | Se comprueba en la fase 7 |
| Conocimientos | Moverte por la terminal y editar un archivo | |

> [!WARNING]
> El laboratorio borra por completo el disco secundario. Si en tu máquina ese disco no se llama `sdb`, cambia el nombre en **todos** los comandos. Si tienes dudas sobre cuál es, detente y pregúntame antes de seguir.

## Estructura del repositorio

El repositorio tiene solo la documentación. El sitio y su configuración se crean dentro de la VM mientras sigues el runbook, porque escribirlos forma parte del ejercicio.

```text
.
├── README.md       Presentación del laboratorio, requisitos y reinicio desde cero
└── runbook.md      Procedimiento completo, fase por fase
```

Esto es lo que habrá en la VM cuando termines:

```text
/
├── etc/
│   ├── fstab                         Montajes persistentes (se agrega una línea)
│   ├── fstab.back.FECHA              Copia previa a la modificación
│   └── nginx/
│       ├── sites-available/
│       │   ├── default               Sitio original, se conserva
│       │   ├── default.back.FECHA    Copia del sitio original
│       │   └── handyman              Configuración del laboratorio
│       └── sites-enabled/
│           └── handyman              Enlace simbólico que activa el sitio
└── srv/
    └── webdata/                      Punto de montaje de /dev/sdb1
        └── handyman/
            ├── index.html
            ├── css/
            │   └── styles.css
            └── img/                  Vacío, reservado para imágenes
```

## Vista general del flujo

### Arquitectura

```mermaid
flowchart LR
    U([Navegador]) -->|HTTP 80| N

    subgraph VM[Máquina virtual Ubuntu o Debian]
        subgraph OS[Disco del sistema]
            N[Nginx]
            C["/etc/nginx y /etc/fstab"]
        end
        subgraph DATA[Disco de datos sdb]
            P[(sdb1 ext4 WebData)]
            S["/srv/webdata/handyman"]
        end
    end

    C -.configura.-> N
    P -->|montado en /srv/webdata| S
    N -->|lee archivos| S

    classDef cliente fill:#fef3c7,stroke:#f59e0b,color:#1f2937
    classDef sistema fill:#dbeafe,stroke:#1e6fb8,color:#1f2937
    classDef datos fill:#dcfce7,stroke:#15803d,color:#1f2937
    class U cliente
    class N,C sistema
    class P,S datos
```

### Orden de las fases

Cada fase depende de la anterior. Si una verificación falla, se corrige ahí mismo antes de avanzar.

```mermaid
flowchart TB
    subgraph A[Preparación]
        F0[0. Diagnóstico] --> F1[1. Preparar el disco] --> F2[2. Montaje persistente] --> F3[3. Estructura del sitio]
    end
    subgraph B[Levantar y cargar]
        F4[4. Instalar Nginx] --> F5[5. Cargar el contenido] --> F6[6. Configurar el sitio]
    end
    subgraph C[Acceder y comprobar]
        F7[7. Verificación y acceso] --> F8[8. Prueba de reinicio y cierre]
    end
    F3 --> F4
    F6 --> F7

    classDef prep fill:#dbeafe,stroke:#1e6fb8,color:#1f2937
    classDef run fill:#fef3c7,stroke:#f59e0b,color:#1f2937
    classDef check fill:#dcfce7,stroke:#15803d,color:#1f2937
    class F0,F1,F2,F3 prep
    class F4,F5,F6 run
    class F7,F8 check
```

## Cómo usar el runbook

Abre [runbook.md](runbook.md) y síguelo de arriba hacia abajo. Cada fase tiene la misma forma:

1. **Objetivo**: qué vas a lograr y por qué.
2. **Comandos**: en el orden en que se ejecutan.
3. **Explicación**: qué hace cada comando, opción, archivo y directorio.
4. **Verificación**: lo que debes ver antes de pasar a la siguiente fase.

Mis recomendaciones para trabajarlo:

- Copia un bloque a la vez y lee la salida antes de seguir.
- No cierres la sesión SSH entre la fase 2 y la verificación del montaje. Un error en `/etc/fstab` se corrige mucho más fácil con la sesión abierta.
- Los valores como `TU_IP` o `TUNUMERO` son marcadores que debes reemplazar.

Si estás guiando la clase, haz una pausa grupal en dos puntos: antes de `wipefs` (fase 1), para que cada persona confirme su disco, y después de `mount -a` (fase 2).

## Destruir y volver a reproducir el laboratorio

> [!CAUTION]
> Estos pasos eliminan el sitio y todo el contenido de `/dev/sdb`. Si cambiaste algo que quieras conservar, cópialo antes a otro lugar.

El orden es el inverso al de construcción: primero se detiene quien usa los datos, luego se desmonta y al final se borra el disco.

### 1. Desactivar el sitio y detener Nginx

```bash
sudo rm -f /etc/nginx/sites-enabled/handyman
sudo rm -f /etc/nginx/sites-available/handyman
sudo ln -sfn /etc/nginx/sites-available/default /etc/nginx/sites-enabled/default
sudo systemctl stop nginx
```

`rm -f` borra sin preguntar y no falla si el archivo ya no existe. `ln -sfn` vuelve a crear el enlace del sitio original, reemplazando uno anterior si lo hubiera. `systemctl stop` detiene el servicio.

### 2. Desmontar el disco

```bash
sudo umount /srv/webdata
findmnt /srv/webdata
```

`findmnt` no debe mostrar nada. Si `umount` responde `target is busy`, sal del directorio con `cd ~`, revisa quién lo usa con `sudo lsof +f -- /srv/webdata` y repite. No sigas mientras el disco continúe montado.

### 3. Quitar la entrada de fstab

```bash
sudo cp /etc/fstab /etc/fstab.back.$(date +%F-%H%M%S)
sudo sed -i '\|[[:space:]]/srv/webdata[[:space:]]|d' /etc/fstab
sudo systemctl daemon-reload
grep webdata /etc/fstab
```

Primero se hace una copia. `sed -i` edita el archivo directamente y elimina (`d`) la línea cuyo punto de montaje es `/srv/webdata`. `daemon-reload` hace que systemd vuelva a leer fstab. El último `grep` no debe devolver nada.

### 4. Borrar el disco

```bash
lsblk -f /dev/sdb
sudo wipefs -a /dev/sdb1
sudo wipefs -a /dev/sdb
sudo partprobe /dev/sdb
lsblk -f /dev/sdb
```

Se borra primero la firma del sistema de archivos (`sdb1`) y después la tabla de particiones (`sdb`). Si solo se borra la tabla, la firma ext4 antigua reaparece al crear la misma partición. Al final debe verse `sdb` sin particiones.

### 5. Eliminar el punto de montaje

```bash
sudo rmdir /srv/webdata
```

`rmdir` solo borra directorios vacíos, así que funciona como protección adicional.

### 6. Opcional: desinstalar Nginx

Hazlo solo si la VM no usa Nginx para otra cosa y quieres repetir también la instalación.

```bash
sudo apt purge -y nginx nginx-common
sudo apt autoremove -y
```

`purge` elimina el paquete y su configuración. `autoremove` retira dependencias que ya nadie usa; revisa la lista que muestra.

### Volver a construirlo

Empieza otra vez por la fase 0 del [runbook](runbook.md). No saltes el diagnóstico: después de un reinicio los nombres de los discos pueden haber cambiado.
