<!-- ===================== BANNER ===================== -->
<p align="center">
  <img src="https://raw.githubusercontent.com/NanoHtz/Assets/main/inception/banner.svg" alt="Inception banner">
</p>

<p align="center"><i>🐳 Inception (42 Cursus) — Infraestructura web completa con Docker Compose dentro de una máquina virtual: NGINX con TLS, WordPress con PHP-FPM y MariaDB, cada servicio en su propio contenedor y cada imagen escrita a mano.</i></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/NanoHtz/Assets/main/125.png" alt="Inception nota" height="120">
</p>

## Índice
- [Resumen](#resumen)
- [¿Para qué?](#para-que)
- [Explicación](#explicacion)
- [Instalación y uso](#compilacion)
- [Comandos del Makefile](#uso)
- [Documentación](#docs)

---

<a id="resumen"></a>
## ✅ Resumen del proyecto

**Inception** levanta desde cero una pequeña infraestructura web con **Docker** y **Docker Compose**, dentro de una máquina virtual dedicada. El resultado es una web **WordPress servida por HTTPS**, con cada pieza aislada en su propio contenedor y **todas las imágenes construidas con Dockerfiles propios** sobre **Debian 12 (bookworm)**, sin descargar imágenes ya hechas de Docker Hub.

**Parte obligatoria**, 3 servicios:
- 🌐 **NGINX**: la única puerta de entrada, por el puerto **443** con **TLS**.
- 📝 **WordPress + PHP-FPM**: sin servidor web propio, recibe las peticiones de NGINX.
- 🗄️ **MariaDB**: la base de datos, solo accesible desde dentro de la red de Docker.

**Bonus** (nota 125), 5 servicios más:
- ⚡ **Redis** como caché de consultas para WordPress.
- 🧭 **Adminer** para gestionar la base de datos desde el navegador.
- 📄 Una **web estática** servida por su propio NGINX.
- 📂 Un servidor **FTP** (pure-ftpd) con acceso a los ficheros de WordPress.
- 💾 Un servicio de **backups** que hace copias programadas de la base de datos.

> Normas del proyecto:
> - Todo corre en una **máquina virtual** con Docker Compose.
> - Cada servicio en su propio contenedor, con imagen construida desde un **Dockerfile propio** (solo se permite la imagen base de Alpine o Debian, en su penúltima versión estable).
> - Prohibido usar la etiqueta `latest`, `network: host`, `links:` y cualquier truco para mantener vivo un contenedor (`tail -f`, `sleep infinity`, `while true`…).
> - Sin contraseñas en los Dockerfiles: se usan variables de entorno y **Docker secrets**.
> - Los datos viven en **volúmenes con nombre** dentro de `/home/<login>/data`.

---

<a id="para-que"></a>
## 🧩 ¿Para qué?

**¿Qué se aprende?**
- **Docker** a fondo: Dockerfiles, capas, contexto de build, imágenes y contenedores.
- **Docker Compose**: servicios, redes, volúmenes, secrets y dependencias entre servicios.
- **PID 1 y señales**: por qué el servicio tiene que ejecutarse en primer plano.
- **Configurar servicios reales**: NGINX, PHP-FPM, MariaDB, WP-CLI, Redis y pure-ftpd.
- **TLS**: certificados autofirmados y configuración segura de HTTPS.
- **Seguridad**: secrets frente a variables de entorno y el mínimo de privilegios necesarios.
- **Máquinas virtuales frente a contenedores**: qué aísla cada uno y cuándo usar cada cosa.

---

<a id="explicacion"></a>
<details>
  <summary><h3>📝 Explicación</h3></summary>

<b>🧭 Arquitectura</b><br>
Navegador → <code>:443</code> (TLS) → <b>NGINX</b> → <code>:9000</code> (FastCGI) → <b>WordPress/PHP-FPM</b> → <code>:3306</code> → <b>MariaDB</b>.<br>
Todos los servicios comparten una red bridge propia, con DNS interno: cada contenedor encuentra a los demás por su nombre de servicio. En la parte obligatoria, NGINX es el único que publica un puerto.
<br><br>

<b>🐳 Cómo se usa Docker aquí</b><br>
• Cada servicio tiene su Dockerfile y su contenedor. Ninguno se mantiene vivo con trucos: cada script de entrada termina cediendo el proceso al servicio real en primer plano, que pasa a ser el <b>PID 1</b> y recibe las señales directamente.<br>
• <b>MariaDB</b> inicializa su directorio la primera vez con <code>mysqld --bootstrap</code>, que ejecuta el SQL sin abrir ningún puerto, y después ejecuta <code>mysqld</code>.<br>
• <b>WordPress</b> espera a que la base de datos responda de verdad, se instala con <b>WP-CLI</b> y ejecuta <code>php-fpm8.2 -F</code>.<br>
• <b>NGINX</b> genera su certificado al construir la imagen y arranca con <code>daemon off</code>.<br>
• Todos los scripts de entrada son <b>idempotentes</b>: si los datos ya existen, no repiten la instalación. Por eso el stack sobrevive a un reinicio de la máquina virtual.
<br><br>

<b>🤔 Decisiones de diseño</b><br>
• <b>Debian y no Alpine</b>: usa glibc, sus paquetes de PHP y MariaDB siguen la estructura que asume casi toda la documentación y hay menos que depurar. A cambio, las imágenes pesan más.<br>
• <b>Bookworm y no Trixie</b>: el enunciado pide la penúltima versión estable.<br>
• <b>Etiquetas explícitas</b>: cada imagen se etiqueta <code>&lt;servicio&gt;:inception</code>, nunca <code>latest</code>.<br>
• <b>Esperar a la base de datos en el script de entrada</b>: <code>depends_on</code> solo ordena el arranque de los contenedores, no garantiza que el servicio de dentro esté listo. WordPress y los backups reintentan la conexión un número limitado de veces.<br>
• <b>pure-ftpd y no vsftpd</b>: vsftpd choca con el aislamiento que ya aplica Docker. pure-ftpd funciona concediéndole solo tres <i>capabilities</i> (<code>DAC_READ_SEARCH</code>, <code>SYS_NICE</code> y <code>AUDIT_WRITE</code>), en lugar de un contenedor <code>privileged</code>.<br>
• <b>Backups como servicio libre</b>: un volumen protege los datos si se borra un contenedor, pero no ante un borrado accidental o un error humano. El servicio hace un volcado con <code>mariadb-dump</code>, lo comprime y rota las copias antiguas, comprobando con <code>set -o pipefail</code> que ningún paso falla en silencio.
<br><br>

<b>🖥️ Máquinas virtuales y contenedores</b><br>
• Una <b>máquina virtual</b> emula el hardware y arranca un sistema operativo completo, con su propio kernel: tarda minutos y ocupa gigas.<br>
• Un <b>contenedor</b> no virtualiza nada: sus procesos corren sobre el kernel del anfitrión, aislados con <b>namespaces</b> (lo que pueden ver) y <b>cgroups</b> (lo que pueden consumir). Arranca en milisegundos y ocupa megas.<br>
• Este proyecto usa las dos cosas a la vez: contenedores dentro de una máquina virtual.
<br><br>

<b>🔐 Secrets y variables de entorno</b><br>
• Las variables de entorno se filtran por muchos sitios: <code>docker inspect</code>, las capas de la imagen, <code>/proc</code> y los procesos hijos.<br>
• Los <b>Docker secrets</b> se montan como ficheros de solo lectura en <code>/run/secrets/</code>, y solo en los contenedores que los piden.<br>
• Criterio: los nombres e identificadores van en <code>.env</code>; las contraseñas son secrets, con permisos <code>600</code> y fuera de git.
<br><br>

<b>💾 Volúmenes</b><br>
El enunciado pide <b>volúmenes con nombre</b> y, a la vez, que los datos estén en <code>/home/fgalvez-/data</code>. Las dos cosas se cumplen con <code>driver_opts</code>: el volumen sigue siendo un objeto gestionado por Docker (aparece en <code>docker volume ls</code>), pero sus datos se guardan en esa ruta. Como Docker no crea esa carpeta, el Makefile la crea antes de levantar nada.
<br><br>

</details>

---

<a id="compilacion"></a>
## 🛠️ Instalación y uso

Necesitas una máquina virtual Linux con **Docker Engine**, el plugin **Docker Compose v2** (`docker compose`, sin guion), `make` y permisos de `sudo`.

⬇️ Descarga y arranque
```bash
git clone git@github.com:NanoHtz/Inception.git
cd Inception
echo "127.0.0.1 fgalvez-.42.fr" | sudo tee -a /etc/hosts
make
```

Ese `make` genera los secrets si no existen, crea las carpetas de los volúmenes, construye las 8 imágenes y lo arranca todo. La primera vez tarda unos minutos.

Después abre **https://fgalvez-.42.fr**. El certificado es autofirmado, así que el navegador avisará la primera vez y tendrás que aceptarlo.

| Servicio | Acceso |
|----------|--------|
| WordPress | `https://fgalvez-.42.fr` (puerto 443) |
| Adminer *(bonus)* | `http://localhost:8080` |
| Web estática *(bonus)* | `http://localhost:8081` |
| FTP *(bonus)* | puerto 21, modo pasivo 30000–30009 |

<a id="uso"></a>
## ▶️ Comandos del Makefile

```bash
make            # genera secrets, crea carpetas, construye y arranca todo
make down       # para y elimina los contenedores
make stop       # pausa los contenedores sin eliminarlos
make start      # los vuelve a arrancar
make logs       # sigue los logs de todos los servicios
make ps         # estado actual de los contenedores
make clean      # para todo y limpia imágenes y caché de build
make fclean     # ⚠️ además borra los volúmenes y /home/fgalvez-/data
make re         # fclean + todo desde cero
```

> ⚠️ `make fclean` **borra para siempre** la base de datos y el contenido de la web. Úsalo solo para empezar de cero.

🧪 Algunas comprobaciones útiles:
```bash
docker compose -f srcs/docker-compose.yml ps   # todos los servicios en marcha
docker volume ls                               # los volúmenes con nombre
curl -kI https://fgalvez-.42.fr                # HTTPS responde
curl -I http://fgalvez-.42.fr                  # el puerto 80 no está abierto
```

<a id="docs"></a>
## 📚 Documentación

- [Documentación de usuario (inglés)](USER_DOC.md): cómo arrancar y operar el stack.
- [Documentación de desarrollo (inglés)](DEV_DOC.md): cómo montarlo, construirlo y modificarlo.
- [README original (inglés)](docs/README.md): la versión en el formato que pide 42, con todas las explicaciones técnicas y los recursos.
