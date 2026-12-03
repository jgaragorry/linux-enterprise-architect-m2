# Runbook: servidor web con disco de datos dedicado

![Versión](https://img.shields.io/badge/versi%C3%B3n-1.0.0-1e6fb8)
![Fases](https://img.shields.io/badge/fases-0%20a%208-6f42c1)
![Nivel](https://img.shields.io/badge/nivel-principiante-15803d)
![Operación destructiva](https://img.shields.io/badge/fase%201-borra%20el%20disco-b91c1c)

Este es el procedimiento que sigo en clase. Ejecuta las fases en orden y no pases a la siguiente hasta que la verificación coincida. Los requisitos están en el [README](README.md).

| Fase | Tema | Etapa | Tiempo aproximado |
|---|---|---|---|
| 0 | Diagnóstico | Preparación | 2 min |
| 1 | Preparar el disco | Preparación | 5 min |
| 2 | Montaje persistente | Preparación | 4 min |
| 3 | Estructura del sitio | Preparación | 2 min |
| 4 | Instalar Nginx | Levantar | 3 min |
| 5 | Cargar el contenido | Cargar | 6 min |
| 6 | Configurar el sitio | Levantar | 4 min |
| 7 | Verificación y acceso | Acceder | 2 min |
| 8 | Reinicio y cierre | Comprobar | 3 min |

## Cómo leer los comandos

- `sudo` ejecuta el comando con privilegios de administrador.
- Lo que va después de `#` es un comentario y no se ejecuta.
- `|` entrega la salida de un comando como entrada del siguiente.
- `$(comando)` se reemplaza por el resultado de ese comando.
- `/dev` es el directorio donde Linux expone los dispositivos. `/dev/sdb` es un disco completo y `/dev/sdb1` es su primera partición.

---

## Fase 0. Diagnóstico

**Objetivo:** saber con qué usuario trabajas, qué sistema tienes y cuál es cada disco. Antes de tocar un disco, hay que identificarlo.

```bash
whoami
id
sudo -l
cat /etc/os-release
lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL,MOUNTPOINT,MODEL
findmnt /
```

| Comando | Qué hace |
|---|---|
| `whoami` | Muestra el usuario actual |
| `id` | Muestra tu UID, tu GID y los grupos a los que perteneces |
| `sudo -l` | Lista lo que puedes ejecutar con `sudo`. La opción es una ele minúscula (de *list*) |
| `cat /etc/os-release` | Muestra la distribución y su versión. `/etc/os-release` es un archivo de texto presente en las distribuciones actuales |
| `lsblk` | Lista discos y particiones. Con `-o` elijo las columnas: nombre, tamaño, tipo, sistema de archivos, etiqueta, punto de montaje y modelo |
| `findmnt /` | Indica qué dispositivo contiene el sistema operativo. Ese disco no se toca |

**Verificación**

- Ves un disco `sdb` de unos 4 GB.
- `findmnt /` apunta a otro dispositivo (por ejemplo `/dev/sda1` o `/dev/nvme0n1p1`).
- Ninguna parte de `sdb` contiene datos que quieras conservar.

Si tu disco secundario tiene otro nombre, sustitúyelo en todo el runbook. En los discos NVMe las particiones llevan una `p`: `/dev/nvme1n1` y `/dev/nvme1n1p1`.

---

## Fase 1. Preparar el disco

**Objetivo:** dejar `sdb` limpio, con una sola partición formateada en ext4.

> [!CAUTION]
> Desde aquí se destruyen datos. Vuelve a ejecutar `lsblk` y confirma el nombre y el tamaño del disco.

### 1.1 Desmontar lo que esté en uso

```bash
sudo umount /dev/sdb* 2>/dev/null || true
lsblk /dev/sdb
```

| Parte | Qué hace |
|---|---|
| `umount` | Desmonta un sistema de archivos |
| `/dev/sdb*` | El asterisco incluye el disco y sus particiones |
| `2>/dev/null` | Descarta los mensajes de error. `/dev/null` es un destino que no guarda nada |
| `\|\| true` | Si el comando anterior falla, el resultado se considera correcto igualmente |

Como los errores quedan ocultos, compruebo con `lsblk`: la columna de puntos de montaje debe estar vacía.

### 1.2 Borrar firmas anteriores

```bash
for particion in /dev/sdb[0-9]*; do
  [ -b "$particion" ] && sudo wipefs -a "$particion"
done
sudo wipefs -a /dev/sdb
sudo partprobe /dev/sdb 2>/dev/null || true
```

| Parte | Qué hace |
|---|---|
| `for ... do ... done` | Repite la acción por cada partición existente |
| `[ -b "$particion" ]` | Comprueba que sea un dispositivo de bloques. Si no hay particiones, no se hace nada |
| `wipefs` | Administra las firmas que identifican sistemas de archivos y tablas de particiones |
| `-a` | Borra todas las firmas que encuentre en el dispositivo indicado |
| `partprobe` | Pide al kernel que vuelva a leer la tabla de particiones |

Primero limpio las particiones y después el disco. Si solo se limpia el disco, un sistema de archivos antiguo puede reaparecer al crear la partición en la misma posición. Borrar firmas no es un borrado seguro: los datos podrían recuperarse con herramientas forenses.

### 1.3 Crear la partición

```bash
sudo fdisk /dev/sdb
```

`fdisk` es un editor interactivo de particiones. Escribe esto, una entrada por línea:

| Entrada | Qué hace |
|---|---|
| `n` | Crea una partición nueva |
| `p` | De tipo primaria |
| `1` | Le asigna el número 1, así que se llamará `sdb1` |
| Enter | Acepta el primer sector propuesto |
| Enter | Acepta el último sector, con lo que usa todo el disco |
| `w` | Escribe los cambios y sale |

Hasta que pulsas `w` no se modifica nada. Si te equivocas, sal con `q`. Como el disco quedó sin tabla, `fdisk` crea una de tipo DOS (MBR), suficiente para este tamaño.

### 1.4 Formatear

```bash
sudo partprobe /dev/sdb
lsblk /dev/sdb
sudo mkfs.ext4 -L WebData /dev/sdb1
```

| Parte | Qué hace |
|---|---|
| `partprobe /dev/sdb` | Hace que el kernel reconozca la partición recién creada |
| `lsblk /dev/sdb` | Confirma que `sdb1` existe antes de formatear |
| `mkfs.ext4` | Crea un sistema de archivos ext4, estable y habitual en Linux |
| `-L WebData` | Le pone la etiqueta `WebData`, para reconocerlo a simple vista |
| `/dev/sdb1` | Se formatea la partición, no el disco completo |

**Verificación**

```bash
lsblk -f /dev/sdb
```

`-f` muestra los sistemas de archivos. Debes ver `sdb1`, tipo `ext4`, etiqueta `WebData`.

---

## Fase 2. Montaje persistente

**Objetivo:** montar `sdb1` en `/srv/webdata` y que siga montado después de reiniciar.

Montar es conectar un sistema de archivos a un directorio. `/srv` es el directorio previsto en Linux para datos que ofrecen los servicios; `webdata` será nuestro punto de montaje.

### 2.1 Crear el punto de montaje y leer el UUID

```bash
sudo mkdir -p /srv/webdata
sudo blkid /dev/sdb1
```

| Parte | Qué hace |
|---|---|
| `mkdir` | Crea un directorio |
| `-p` | Crea también los directorios intermedios y no falla si ya existe |
| `blkid` | Muestra el UUID, la etiqueta y el tipo del sistema de archivos |

El nombre `sdb` depende del orden en que el sistema detecta los discos y puede cambiar. El UUID pertenece al sistema de archivos y se mantiene mientras no vuelvas a formatear.

### 2.2 Respaldar fstab

```bash
sudo cp /etc/fstab /etc/fstab.back.$(date +%F)
ls -l /etc/fstab*
```

`/etc/fstab` es la tabla de sistemas de archivos que se montan al arrancar. `cp` la copia y `date +%F` agrega la fecha en formato año-mes-día. `ls -l` confirma que la copia existe. Anota ese nombre: lo necesitarás si tienes que restaurar. Si repites el comando el mismo día, la copia anterior se sobrescribe.

### 2.3 Agregar la entrada

```bash
UUID_WEB=$(sudo blkid -s UUID -o value /dev/sdb1)
echo "$UUID_WEB"
```

`-s UUID` pide solo ese dato y `-o value` lo entrega sin nombre ni comillas. Lo guardo en la variable `UUID_WEB` para no copiarlo a mano. El `echo` debe imprimir un identificador; **si sale vacío, no continúes**.

```bash
grep /srv/webdata /etc/fstab
```

`grep` busca texto en un archivo. No debe devolver nada. Si ya hay una línea para `/srv/webdata`, edítala con `sudo nano /etc/fstab` en lugar de agregar otra.

```bash
echo "UUID=$UUID_WEB  /srv/webdata  ext4  defaults,nofail  0  2" | sudo tee -a /etc/fstab
```

`tee` escribe en un archivo lo que recibe y `-a` agrega al final sin borrar el contenido. Uso `sudo tee` porque con `sudo echo ... >> archivo` la redirección la haría tu usuario, sin privilegios.

| Campo | Valor | Significado |
|---|---|---|
| Dispositivo | `UUID=...` | Qué sistema de archivos montar |
| Punto de montaje | `/srv/webdata` | Dónde aparecerá |
| Tipo | `ext4` | Sistema de archivos |
| Opciones | `defaults,nofail` | Opciones estándar de lectura y escritura. `nofail` permite que el sistema arranque aunque el disco no esté |
| Dump | `0` | La herramienta `dump` no lo respalda |
| Pass | `2` | Se revisa al arrancar, después del disco raíz |

### 2.4 Aplicar

```bash
sudo findmnt --verify
sudo systemctl daemon-reload
sudo mount -a
```

| Comando | Qué hace |
|---|---|
| `findmnt --verify` | Revisa que fstab no tenga errores |
| `systemctl daemon-reload` | Hace que systemd lea la versión nueva de fstab |
| `mount -a` | Monta todo lo declarado en fstab que aún no esté montado |

**Verificación**

```bash
df -h /srv/webdata
lsblk -f /dev/sdb
```

`df` muestra el espacio de un sistema de archivos y `-h` usa unidades legibles. Debes ver `/dev/sdb1`, algo menos de 4 GB, montado en `/srv/webdata`.

Si `mount -a` da un error, corrígelo ahora. No reinicies con un fstab defectuoso.

---

## Fase 3. Estructura del sitio

**Objetivo:** crear los directorios del sitio dentro del disco de datos.

```bash
findmnt /srv/webdata
sudo mkdir -p /srv/webdata/handyman/css
sudo mkdir -p /srv/webdata/handyman/img
sudo chown -R www-data:www-data /srv/webdata/handyman
sudo chmod -R 755 /srv/webdata/handyman
```

| Elemento | Qué es o qué hace |
|---|---|
| `findmnt /srv/webdata` | Confirma el montaje. Sin él, los archivos quedarían en el disco del sistema |
| `handyman/` | Raíz del sitio |
| `handyman/css/` | Hojas de estilo |
| `handyman/img/` | Imágenes. En este laboratorio queda vacío |
| `chown` | Cambia propietario y grupo |
| `-R` | Aplica el cambio a todo lo que hay dentro |
| `www-data:www-data` | Usuario y grupo con los que Nginx atiende las peticiones en Ubuntu y Debian |
| `chmod 755` | El propietario lee, escribe y entra; los demás leen y entran |

Una precisión para la clase: Nginx solo necesita **leer** el sitio. Hacer a `www-data` propietario simplifica el ejercicio, pero también le permite modificar los archivos. En producción yo dejaría el contenido a nombre de `root` o de un usuario de despliegue, legible para `www-data`.

**Verificación**

```bash
ls -ld /srv/webdata/handyman
```

`-l` muestra el detalle y `-d` describe el directorio en lugar de listar su contenido. Esperado: `drwxr-xr-x` con propietario y grupo `www-data`.

---

## Fase 4. Instalar Nginx

**Objetivo:** instalar el servidor web desde los repositorios de la distribución y dejarlo activo en cada arranque.

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
sudo systemctl status nginx --no-pager
```

| Parte | Qué hace |
|---|---|
| `apt update` | Actualiza la lista de paquetes disponibles. No instala nada |
| `apt install -y nginx` | Instala Nginx. `-y` responde que sí a la confirmación |
| `systemctl enable --now` | `enable` lo activa en cada arranque y `--now` lo inicia en este momento |
| `systemctl status` | Muestra el estado del servicio |
| `--no-pager` | Imprime la salida sin abrir un paginador |

Los directorios que vamos a usar:

| Ruta | Para qué sirve |
|---|---|
| `/etc/nginx/nginx.conf` | Configuración principal. No la modificamos |
| `/etc/nginx/sites-available/` | Sitios definidos, activos o no |
| `/etc/nginx/sites-enabled/` | Enlaces a los sitios que Nginx carga |
| `/var/log/nginx/` | Registros de acceso y de errores |

**Verificación:** el estado indica `active (running)`.

---

## Fase 5. Cargar el contenido

**Objetivo:** crear la página y sus estilos en el disco de datos.

Uso `sudo tee archivo > /dev/null <<'EOF'` para escribir archivos largos desde la terminal:

| Parte | Qué hace |
|---|---|
| `<<'EOF'` | Entrega como entrada todas las líneas siguientes hasta una que diga solo `EOF`. Las comillas impiden que el shell interprete `$` u otros símbolos |
| `sudo tee archivo` | Escribe esa entrada en el archivo con privilegios. Reemplaza el contenido si ya existía |
| `> /dev/null` | Evita que el texto se repita en pantalla |

Copia cada bloque completo, incluida la línea final `EOF`.

### 5.1 Página: index.html

```bash
sudo tee /srv/webdata/handyman/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Handyman Pro | Servicios del hogar</title>
  <link rel="stylesheet" href="css/styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <a href="#" class="logo">Handyman Pro</a>
      <nav class="nav">
        <a href="#servicios">Servicios</a>
        <a href="#nosotros">Nosotros</a>
        <a href="#contacto">Contacto</a>
      </nav>
    </div>
  </header>

  <section class="hero">
    <div class="container">
      <h1>Tu hogar en buenas manos</h1>
      <p>Reparaciones, instalaciones y mantenimiento con profesionales de confianza.</p>
      <a href="#contacto" class="btn">Solicitar presupuesto</a>
    </div>
  </section>

  <section id="servicios" class="services">
    <div class="container">
      <h2>Nuestros servicios</h2>
      <div class="grid">
        <article class="card"><h3>Plomería</h3><p>Fugas, grifería, instalaciones y destapes.</p></article>
        <article class="card"><h3>Electricidad</h3><p>Tableros, tomacorrientes e iluminación.</p></article>
        <article class="card"><h3>Pintura</h3><p>Interiores, exteriores y acabados finos.</p></article>
        <article class="card"><h3>Carpintería</h3><p>Muebles a medida, puertas y ajustes.</p></article>
        <article class="card"><h3>Albañilería</h3><p>Reparaciones menores y remodelaciones.</p></article>
        <article class="card"><h3>Aire acondicionado</h3><p>Instalación y mantenimiento preventivo.</p></article>
      </div>
    </div>
  </section>

  <section id="nosotros" class="about">
    <div class="container">
      <h2>¿Por qué elegirnos?</h2>
      <ul class="features">
        <li>Técnicos certificados</li>
        <li>Presupuesto sin compromiso</li>
        <li>Garantía de 90 días</li>
        <li>Atención en 24 h</li>
      </ul>
    </div>
  </section>

  <section id="contacto" class="contact">
    <div class="container">
      <h2>Contáctanos</h2>
      <p>Cuéntanos qué necesitas y te enviamos el presupuesto.</p>
      <a href="https://wa.me/123456789" class="btn btn-wa">Escribir por WhatsApp</a>
    </div>
  </section>

  <footer class="site-footer">
    <div class="container">
      <p>© 2026 Handyman Pro · Sitio de práctica para el laboratorio</p>
    </div>
  </footer>
</body>
</html>
EOF
```

| Sección del archivo | Qué contiene |
|---|---|
| `<head>` | Codificación, adaptación a móviles, título y enlace a los estilos |
| `<header>` | Nombre y menú de navegación |
| `.hero` | Mensaje principal y botón de presupuesto |
| `#servicios` | Seis tarjetas de servicios |
| `#nosotros` | Razones para elegir el negocio |
| `#contacto` | Enlace a WhatsApp con un número de ejemplo |
| `<footer>` | Pie de página |

La ruta `css/styles.css` es relativa: el navegador la busca a partir de la ubicación de la página.

### 5.2 Estilos: css/styles.css

```bash
sudo tee /srv/webdata/handyman/css/styles.css > /dev/null <<'EOF'
:root {
  --primary: #1e6fb8;
  --primary-dark: #14528a;
  --accent: #f59e0b;
  --text: #1f2937;
  --muted: #6b7280;
  --bg: #f9fafb;
  --white: #ffffff;
  --radius: 12px;
}

* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  color: var(--text);
  background: var(--bg);
  line-height: 1.6;
}

.container { max-width: 1100px; margin: 0 auto; padding: 0 1.25rem; }

.site-header {
  background: var(--white);
  border-bottom: 1px solid #e5e7eb;
  position: sticky; top: 0; z-index: 10;
}

.header-inner {
  display: flex; align-items: center; justify-content: space-between;
  padding: 1rem 1.25rem;
}

.logo { font-weight: 700; font-size: 1.15rem; color: var(--primary); text-decoration: none; }

.nav a { color: var(--text); text-decoration: none; margin-left: 1.25rem; font-weight: 500; }
.nav a:hover { color: var(--primary); }

.hero {
  background: linear-gradient(135deg, var(--primary), var(--primary-dark));
  color: var(--white); padding: 5rem 0; text-align: center;
}
.hero h1 { font-size: 2.5rem; margin-bottom: 1rem; }
.hero p { font-size: 1.15rem; opacity: 0.9; margin-bottom: 2rem; }

.btn {
  display: inline-block; background: var(--accent); color: #1f2937;
  padding: 0.85rem 1.75rem; border-radius: var(--radius);
  text-decoration: none; font-weight: 600; transition: transform 0.15s;
}
.btn:hover { transform: translateY(-2px); }
.btn-wa { background: #25d366; color: var(--white); }

.services, .about, .contact { padding: 4rem 0; }
.services h2, .about h2, .contact h2 {
  text-align: center; margin-bottom: 2.5rem; font-size: 2rem;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.25rem;
}

.card {
  background: var(--white); padding: 1.75rem;
  border-radius: var(--radius);
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
  transition: transform 0.15s, box-shadow 0.15s;
}
.card:hover { transform: translateY(-4px); box-shadow: 0 8px 20px rgba(0,0,0,0.08); }
.card h3 { margin-bottom: 0.5rem; font-size: 1.15rem; }
.card p { color: var(--muted); font-size: 0.95rem; }

.about { background: var(--white); }
.features {
  list-style: none;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem; max-width: 720px; margin: 0 auto;
}
.features li { background: var(--bg); padding: 1rem 1.25rem; border-radius: var(--radius); font-weight: 500; }

.contact { text-align: center; }
.contact p { margin-bottom: 2rem; color: var(--muted); }

.site-footer { background: #111827; color: #9ca3af; text-align: center; padding: 1.5rem 0; font-size: 0.9rem; }

@media (max-width: 640px) {
  .hero h1 { font-size: 1.9rem; }
  .nav a { margin-left: 0.75rem; font-size: 0.9rem; }
}
EOF
```

| Bloque | Qué controla |
|---|---|
| `:root` | Variables de color y radio de bordes, definidas en un solo lugar |
| `*` y `body` | Reinicio de márgenes y tipografía base |
| `.container` | Ancho máximo y centrado |
| `.site-header`, `.nav` | Cabecera fija y menú |
| `.hero`, `.btn` | Portada y botones |
| `.grid`, `.card` | Rejilla adaptable de servicios |
| `.about`, `.features`, `.contact`, `.site-footer` | Resto de las secciones |
| `@media` | Ajustes para pantallas de hasta 640 px |

### 5.3 Propietario y permisos

```bash
sudo chown -R www-data:www-data /srv/webdata/handyman
sudo find /srv/webdata/handyman -type d -exec chmod 755 {} +
sudo find /srv/webdata/handyman -type f -exec chmod 644 {} +
```

`tee` creó los archivos a nombre de `root`, así que los devuelvo a `www-data`. `find` recorre el árbol: `-type d` selecciona directorios y `-type f` archivos; `-exec ... {} +` ejecuta el comando sobre lo encontrado. Los directorios necesitan `755` para poder entrar en ellos. A los archivos les basta `644`: no son programas y no necesitan permiso de ejecución.

**Verificación**

```bash
ls -lR /srv/webdata/handyman
```

`-R` lista también los subdirectorios. Deben aparecer `index.html` y `css/styles.css`, ambos de `www-data`.

---

## Fase 6. Configurar el sitio

**Objetivo:** indicar a Nginx que sirva el contenido desde el disco de datos.

### 6.1 Respaldar el sitio original

```bash
sudo cp /etc/nginx/sites-available/default \
        /etc/nginx/sites-available/default.back.$(date +%F)
```

La barra invertida `\` continúa el comando en la línea siguiente.

### 6.2 Crear la configuración

```bash
sudo tee /etc/nginx/sites-available/handyman > /dev/null <<'EOF'
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    root /srv/webdata/handyman;
    index index.html;

    server_name _;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
```

| Directiva | Qué hace |
|---|---|
| `server { }` | Define un sitio |
| `listen 80` | Atiende HTTP por IPv4 en el puerto 80 |
| `listen [::]:80` | Lo mismo por IPv6 |
| `default_server` | Responde cuando ningún otro sitio coincide con el nombre pedido |
| `root` | Directorio desde el que se leen los archivos. Aquí apuntamos al disco de datos |
| `index` | Archivo que se entrega al pedir un directorio |
| `server_name _` | Nombre comodín por convención: no corresponde a ningún dominio real |
| `location /` | Reglas para todas las rutas |
| `try_files $uri $uri/ =404` | Busca el archivo, luego el directorio y, si no existen, responde 404 |

### 6.3 Activar el sitio

```bash
sudo ln -sfn /etc/nginx/sites-available/handyman /etc/nginx/sites-enabled/handyman
sudo rm -f /etc/nginx/sites-enabled/default
ls -l /etc/nginx/sites-enabled/
```

| Parte | Qué hace |
|---|---|
| `ln -s` | Crea un enlace simbólico, un acceso al archivo original sin duplicarlo |
| `-f` y `-n` | Reemplazan un enlace anterior, de modo que el comando se pueda repetir |
| `rm -f .../default` | Quita el enlace del sitio original. El archivo sigue en `sites-available` |

Hay que quitar `default` porque dos sitios no pueden ser `default_server` en el mismo puerto.

### 6.4 Validar y aplicar

```bash
sudo nginx -t
```

`-t` revisa la configuración sin aplicarla. Debe indicar `syntax is ok` y `test is successful`. Solo entonces:

```bash
sudo systemctl reload nginx
```

`reload` aplica la configuración nueva sin cortar las conexiones en curso. `restart` detiene y vuelve a iniciar el servicio.

---

## Fase 7. Verificación y acceso

**Objetivo:** demostrar con evidencia que el sitio responde y que sus archivos están en `sdb1`.

### 7.1 Desde la propia VM

```bash
curl -I http://localhost
curl -s http://localhost | head -n 5
curl -I http://localhost/css/styles.css
curl -I http://localhost/no-existe
```

| Comando | Resultado esperado |
|---|---|
| `curl -I` | Pide solo las cabeceras. Debe responder `200 OK` |
| `curl -s ... \| head -n 5` | `-s` oculta el progreso y `head -n 5` muestra cinco líneas. Deben empezar con `<!DOCTYPE html>` |
| `curl -I .../styles.css` | `200 OK`: los estilos se están entregando |
| `curl -I .../no-existe` | `404 Not Found`: `try_files` funciona |

Si no tienes `curl`, instálalo con `sudo apt install -y curl`.

### 7.2 Origen de los archivos

```bash
df -h /srv/webdata
findmnt -T /srv/webdata/handyman
sudo nginx -T | grep "root "
```

`findmnt -T` indica en qué sistema de archivos está una ruta; debe mostrar `/dev/sdb1`. `nginx -T` imprime la configuración completa que Nginx lee y `grep` filtra la línea `root`. Juntas, estas salidas son la evidencia que pido a cada alumno.

### 7.3 Desde el navegador

```bash
hostname -I
```

Muestra las direcciones IP de la VM. En una red local usa la dirección privada. En un proveedor de nube usa la IP pública que aparece en su panel. Abre `http://TU_IP` en el navegador, con `http` y no `https`: no configuramos certificados.

Si no carga, revisa el firewall:

```bash
sudo ufw status
sudo ufw allow 'Nginx HTTP'
```

`ufw status` indica si el firewall está activo. La segunda orden abre solo el puerto 80 y hace falta únicamente si está activo. En la nube, revisa además las reglas de entrada del proveedor. No actives `ufw` por SSH sin haber permitido antes tu conexión.

**Verificación:** ves la página de Handyman Pro con sus colores y `findmnt` señala `/dev/sdb1`.

---

## Fase 8. Reinicio y cierre

**Objetivo:** comprobar que todo vuelve solo después de reiniciar. Hasta que no se reinicia, la persistencia está sin probar.

```bash
sudo reboot
```

Tu sesión se cerrará. Espera un momento, vuelve a conectarte y ejecuta:

```bash
findmnt /srv/webdata
lsblk -f
systemctl is-active nginx
curl -I http://localhost
```

`systemctl is-active` responde `active` si el servicio está funcionando. El disco debe seguir montado, aunque su nombre haya cambiado, y `curl` debe responder `200 OK`.

Ten presente el efecto de `nofail`: si el disco faltara, el sistema arrancaría igual, pero el sitio no tendría archivos y Nginx respondería con error.

### Ejercicio opcional: cambiar el contenido

```bash
sudo nano /srv/webdata/handyman/index.html
```

`nano` es un editor de texto. Cambia `https://wa.me/123456789` por tu número con código de país, sin `+` ni espacios. Guarda con Ctrl+O y Enter; sal con Ctrl+X. Recarga el navegador con Ctrl+Shift+R. No hace falta recargar Nginx porque el cambio es en el contenido, no en su configuración.

### Lista de revisión

- [ ] Identifiqué el disco antes de borrarlo.
- [ ] `sdb1` es ext4 con etiqueta `WebData`.
- [ ] fstab usa UUID y `nofail`, y tiene copia previa.
- [ ] El sitio está en `/srv/webdata/handyman`.
- [ ] Validé con `nginx -t` antes de recargar.
- [ ] Comprobé el acceso con `curl` y con el navegador.
- [ ] El montaje y el servicio sobrevivieron al reinicio.

Para borrar todo y repetirlo, sigue la sección correspondiente del [README](README.md#destruir-y-volver-a-reproducir-el-laboratorio).

---

## Solución de problemas

### Diagnóstico

```bash
sudo nginx -t
sudo tail -n 30 /var/log/nginx/error.log
sudo systemctl status nginx --no-pager
findmnt /srv/webdata
lsblk -f
df -h /srv/webdata
```

`tail -n 30` muestra las últimas treinta líneas del registro de errores.

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `403 Forbidden` | Permisos, o falta `index.html` | `namei -l /srv/webdata/handyman/index.html` muestra los permisos de cada nivel |
| `404 Not Found` en la portada | Disco sin montar o `root` mal escrito | `findmnt /srv/webdata` y fase 6.2 |
| Aparece la página de bienvenida de Nginx | Sigue activo `default` o no recargaste | Fases 6.3 y 6.4 |
| `duplicate default server` | Dos sitios con `default_server` | Deja un solo enlace en `sites-enabled` |
| Página sin colores | Falta el CSS o la ruta está mal | Fase 5.2 |
| Responde en la VM pero no desde fuera | Firewall o red | Fase 7.3 |
| `Device or resource busy` al formatear | El disco está en uso | Fase 1.1 |

### Volver al sitio original de Nginx

```bash
sudo rm -f /etc/nginx/sites-enabled/handyman
sudo ln -sfn /etc/nginx/sites-available/default /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

`&&` ejecuta la recarga solo si la validación termina bien.

### Restaurar fstab

```bash
ls -l /etc/fstab.back.*
sudo cp /etc/fstab.back.FECHA /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
```

Reemplaza `FECHA` por la de tu copia. Restaurar no desmonta lo que ya está montado; para eso usa `sudo umount /srv/webdata`.
