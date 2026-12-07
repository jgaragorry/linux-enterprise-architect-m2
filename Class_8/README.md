# Laboratorio: almacenamiento compartido con NFSv4.2

![Ubuntu Server](https://img.shields.io/badge/Ubuntu%20Server-26.04%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![NFS](https://img.shields.io/badge/NFS-4.2%20only-0B7285?style=for-the-badge)
![XFS](https://img.shields.io/badge/Filesystem-XFS-5F3DC4?style=for-the-badge)
![Nginx](https://img.shields.io/badge/Nginx-HTTP%208080-009639?style=for-the-badge&logo=nginx&logoColor=white)
![VMware Fusion](https://img.shields.io/badge/VMware%20Fusion-arm64-607078?style=for-the-badge&logo=vmware&logoColor=white)

![Nivel](https://img.shields.io/badge/Nivel-intermedio-F59F00?style=flat-square)
![Nodos](https://img.shields.io/badge/Nodos-2%20VMs-1971C2?style=flat-square)
![Estado](https://img.shields.io/badge/Estado-material%20de%20clase-2F9E44?style=flat-square)

## Qué vamos a construir

En este laboratorio separo los archivos de la máquina que los usa. Un servidor (`nfs-srv`) guarda los datos en un disco propio, y un cliente (`srv-admin`) los monta por red y los publica con Nginx.

El problema que resolvemos es concreto: si las cargas de usuarios o los archivos estáticos viven en el disco local de un servidor web, no puedes agregar un segundo servidor web sin copiar archivos entre ambos, y si pierdes esa máquina pierdes los datos.

Es el mismo patrón que encontrarás en Amazon EFS, Azure Files con NFS, Google Cloud Filestore o en un volumen `ReadWriteMany` de Kubernetes. Aquí lo armas a mano para entender qué hace cada pieza.

Al terminar deberías poder:

1. Preparar un disco dedicado con XFS y montarlo de forma persistente.
2. Exportarlo únicamente con NFSv4.2, por un solo puerto (TCP 2049).
3. Controlar quién escribe mediante UID, GID, SGID, ACL por defecto y `root_squash`.
4. Montarlo en un cliente para que sobreviva a reinicios.
5. Provocar una caída del servidor y explicar lo que observas.

## Arquitectura

```mermaid
flowchart LR
    MAC["Mac anfitrión<br/>navegador y curl"]

    subgraph NET["Red NAT vmnet8 · 172.16.235.0/24"]
        direction LR
        subgraph CLI["srv-admin · 172.16.235.129"]
            NGX["Nginx :8080"]
            MNT["/mnt/shared_assets"]
            NGX --> MNT
        end
        subgraph SRV["nfs-srv · 172.16.235.130"]
            NFSD["Servidor NFS<br/>UFW: 2049 solo desde .129"]
            DIR["/srv/nfs_share/assets"]
            DISK[("Disco 4 GB · XFS")]
            NFSD --> DIR --> DISK
        end
    end

    MAC -- "HTTP 8080" --> NGX
    MNT == "NFSv4.2 · TCP 2049" ==> NFSD

    classDef host fill:#e7f5ff,stroke:#1971c2,color:#0b3d66
    classDef client fill:#ebfbee,stroke:#2f9e44,color:#14532d
    classDef server fill:#f3f0ff,stroke:#6741d9,color:#2e1a6b
    classDef storage fill:#fff4e6,stroke:#e8590c,color:#7a2e0e
    class MAC host
    class NGX,MNT client
    class NFSD,DIR server
    class DISK storage
```

| Nodo | Rol | IP | Datos |
| --- | --- | --- | --- |
| `nfs-srv` | Servidor de almacenamiento | `172.16.235.130` | Disco secundario de 4 GB en `/srv/nfs_share` |
| `srv-admin` | Cliente y servidor web | `172.16.235.129` | Montaje remoto en `/mnt/shared_assets` |

## Requisitos previos

**En el Mac**

- Apple Silicon con VMware Fusion instalado.
- Red NAT de Fusion en `172.16.235.0/24`, con puerta de enlace `172.16.235.2`. Si la tuya usa otro rango, cambia las IP en todo el runbook.
- Espacio libre para una segunda VM y un disco de 4 GB.

**En las máquinas virtuales**

- Una VM `srv-admin` con Ubuntu Server 26.04 LTS (`aarch64`).
- Una VM base del mismo sistema para clonar como `nfs-srv`.
- Un usuario con `sudo`, con UID `1000` en ambos nodos.
- Acceso a Internet para instalar paquetes con `apt`.

**Conocimientos**

- Moverte por la terminal y editar archivos.
- Entender usuarios, grupos y permisos (`rwx`).
- Saber qué es una dirección IP y un puerto.

## Estructura del repositorio

```text
.
├── README.md     Contexto, arquitectura y forma de trabajo
└── runbook.md    Procedimiento completo, fase por fase
```

Los archivos de configuración no se versionan aparte: el runbook los crea dentro de las VMs. Estos son los que vas a tocar.

| Nodo | Ruta | Para qué sirve |
| --- | --- | --- |
| Ambos | `/etc/netplan/01-netcfg.yaml` | IP estática |
| Ambos | `/etc/fstab` | Montajes persistentes |
| `nfs-srv` | `/etc/nfs.conf.d/99-lab-nfsv42.conf` | Versiones del protocolo |
| `nfs-srv` | `/etc/exports` | Qué se comparte, con quién y cómo |
| `nfs-srv` | `/srv/nfs_share/assets` | Datos compartidos |
| `srv-admin` | `/mnt/shared_assets` | Punto de montaje |
| `srv-admin` | `/etc/nginx/sites-available/shared-assets` | Publicación por HTTP |

## Flujo general

El orden importa. Cada fase se apoya en la anterior, así que no avances hasta que la verificación salga bien.

```mermaid
flowchart TD
    F0["0 · Preparar"] --> F1["1 · VMs y red"]
    F1 --> F2["2 · Disco XFS"]
    F2 --> F3["3 · Levantar servidor NFS"]
    F3 --> F4["4 · Montar en el cliente"]
    F4 --> F5["5 · Cargar contenido"]
    F5 --> F6["6 · Acceder por HTTP"]
    F6 --> F7["7 · Validar y romper"]
    F7 --> F8["8 · Observar y diagnosticar"]
    F8 --> F9["9 · Destruir"]
    F9 -. "repetir" .-> F1

    classDef base fill:#e7f5ff,stroke:#1971c2,color:#0b3d66
    classDef build fill:#f3f0ff,stroke:#6741d9,color:#2e1a6b
    classDef use fill:#ebfbee,stroke:#2f9e44,color:#14532d
    classDef test fill:#fff4e6,stroke:#e8590c,color:#7a2e0e
    class F0,F1,F2 base
    class F3,F4 build
    class F5,F6 use
    class F7,F8,F9 test
```

## Cómo usar el runbook

Abre [`runbook.md`](./runbook.md) y síguelo de arriba hacia abajo.

- Cada bloque indica **en qué nodo** se ejecuta. Mira el prompt antes de pegar.
- Después de los comandos explico qué hace cada opción. Léelo antes de ejecutar, sobre todo en la fase del disco.
- Cada fase termina con un **punto de control**. Si no obtienes ese resultado, detente y revisa la fase 8.
- Trabaja por SSH desde el Mac para copiar y pegar. La configuración de red hazla desde la consola de VMware, porque la sesión SSH se corta al cambiar la IP.

Si das la clase, mi sugerencia es que antes de cada prueba de la fase 7 pidas a los alumnos que digan qué creen que va a pasar. La prueba de `root_squash` y la caída del servidor generan las mejores discusiones.

## Decisiones de diseño

| Decisión | Motivo | Costo |
| --- | --- | --- |
| Solo NFSv4.2 | Un único puerto TCP, sin `rpcbind` | Los clientes antiguos no pueden montar |
| Servidor en su propia VM | Un problema de disco o de carga no arrastra a la web | Una máquina más que administrar |
| Una sola exportación como pseudo-raíz (`fsid=0`) | El cliente ve rutas relativas y los permisos limitan la escritura a `assets` | La ruta de montaje no coincide con la del servidor |
| `root_squash` | El `root` del cliente no es `root` en el servidor | Algunas tareas se hacen en el servidor |
| Montaje `hard` | Las escrituras esperan en lugar de fallar a medias | Los procesos quedan bloqueados durante una caída |
| `sync` en cliente y servidor | Prioriza durabilidad | Menor rendimiento |
| `_netdev` y `nofail` | Montar después de la red y arrancar aunque el servidor no responda | Debes comprobar que el montaje esté activo |

**Límites que conviene decir en voz alta.** Hay un solo servidor, así que es un punto único de fallo. Con `sec=sys` el servidor confía en la IP y en el UID que envía el cliente, y el tráfico viaja sin cifrar. En producción se evalúa Kerberos (`sec=krb5p`), alta disponibilidad y respaldos. NFS comparte archivos, no los respalda.

## Destruir y volver a reproducir

Tienes dos caminos.

**Con snapshots (el más rápido para clase)**

1. Antes de la fase 1, apaga la VM base y `srv-admin`.
2. En VMware Fusion crea en `srv-admin` un snapshot llamado `base-limpia`.
3. Al terminar, apaga ambas VMs.
4. Restaura `base-limpia` en `srv-admin`.
5. Elimina la VM `nfs-srv` junto con sus discos.
6. En el Mac, borra la huella SSH anterior: `ssh-keygen -R 172.16.235.130`.
7. Vuelve a empezar desde la fase 0.

**Con comandos (para entender qué dejó cada paso)**

Sigue la [fase 9 del runbook](./runbook.md#fase-9-destruir-el-laboratorio). Desmonta primero en el cliente y después desmantela el servidor. Si lo haces al revés, el cliente puede quedarse colgado intentando desmontar.

El laboratorio está bien reproducido cuando la fase 7 completa pasa sin que hayas improvisado ningún comando.

## Notas del instructor

Cosas que suelen fallar y que ya dejé resueltas en el runbook. Vale la pena explicarlas.

- **Grupos suplementarios.** Ubuntu trae `manage-gids` activo: el servidor calcula los grupos del usuario con sus propios archivos. Por eso la membresía en `shared_apps` se configura también en `nfs-srv`.
- **`root` no puede escribir en `assets`.** Con permisos `2775`, el usuario `nobody` solo puede leer. `Permission denied` es el resultado correcto.
- **Netplan combina archivos.** Un YAML heredado del clon puede reactivar DHCP o sumar una segunda IP.
- **`noatime` en el cliente.** Lo uso en el volumen XFS del servidor. En el montaje NFS no lo incluyo porque el cliente Linux gestiona `atime` a su manera y la opción no aporta lo que sugiere.
- **IP fijas y DHCP.** En Fusion, el rango DHCP suele empezar en `.128`. Antes de asignar `.129` y `.130`, confirma que ninguna otra VM las tenga.
