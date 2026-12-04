# El Explorador de archivos

## Índice

1. [La interfaz del Explorador](#1-la-interfaz-del-explorador)
   - [Partes de la ventana](#11-partes-de-la-ventana)
   - [Inicio, Galería y Este equipo](#12-inicio-galería-y-este-equipo)
   - [Pestañas y atajos](#13-pestañas-y-atajos)
2. [Carpetas del sistema](#2-carpetas-del-sistema)
3. [El perfil de usuario](#3-el-perfil-de-usuario)
   - [Estructura del perfil](#31-estructura-del-perfil)
   - [Nombre real y nombre traducido](#32-nombre-real-y-nombre-traducido)
   - [Variables de entorno y carpetas conocidas](#33-variables-de-entorno-y-carpetas-conocidas)
4. [Bibliotecas](#4-bibliotecas)
5. [Opciones de carpeta](#5-opciones-de-carpeta)
6. [Ver, ordenar y agrupar](#6-ver-ordenar-y-agrupar)
7. [Búsqueda](#7-búsqueda)
8. [Compresión de archivos](#8-compresión-de-archivos)
9. [OneDrive](#9-onedrive)

---

## 1. La interfaz del Explorador

### 1.1. Partes de la ventana

El **Explorador de archivos** es la herramienta para navegar por las unidades, carpetas y archivos del equipo. Se abre con `Win + E` o desde el icono de la carpeta amarilla de la barra de tareas.

> **Captura 07-01** · `imagenes/capturas/tema07/07-01_explorador_interfaz.png`
>
> **Cómo obtenerla:** pulsa `Win + E` y entra en una carpeta con varios archivos, por ejemplo **Documentos**.
>
> **Debe verse:** la ventana completa con la barra de pestañas, la barra de dirección, el cuadro de búsqueda, la barra de comandos, el panel de navegación a la izquierda y la lista de archivos.

| Zona | Función |
|---|---|
| **Pestañas** | Varias carpetas abiertas en una sola ventana. |
| **Barra de dirección** | Muestra la ruta actual (con migas de pan, o `C:\Users\...` al hacer clic en ella). Se escribe una ruta y se pulsa Intro para ir directamente. |
| **Cuadro de búsqueda** | Busca dentro de la carpeta actual y sus subcarpetas. |
| **Barra de comandos** | Botones **Nuevo**, **Cortar**, **Copiar**, **Pegar**, **Cambiar nombre**, **Compartir**, **Eliminar**, **Ordenar**, **Ver** y el menú **…** con más opciones. |
| **Panel de navegación** | Árbol a la izquierda: Inicio, Galería, OneDrive, Escritorio, Descargas, Este equipo y Red. |
| **Panel de detalles o vista previa** | Información o vista previa del archivo seleccionado (se activa en **Ver > Mostrar**). |

> **Nota:** En Windows 11 el menú contextual del clic derecho se simplificó. Las opciones menos usadas están en **Mostrar más opciones**, que se alcanza también con `Shift + F10`.

### 1.2. Inicio, Galería y Este equipo

Los accesos principales del panel de navegación:

| Acceso | Contenido |
|---|---|
| **Inicio** | Pantalla de bienvenida con **Acceso rápido** (carpetas fijadas), **Favoritos** y **Recientes**. |
| **Galería** | Muestra las fotos de las carpetas de Imágenes y de OneDrive, ordenadas por fecha, sin tener que entrar en cada carpeta. |
| **Este equipo** | Las unidades (`C:`, `D:`…) con su espacio libre, y las carpetas personales. Es el punto de partida del administrador. |
| **Red** | Los equipos que se descubren en la red local (tema 9). |

> **Captura 07-02** · `imagenes/capturas/tema07/07-02_este_equipo.png`
>
> **Cómo obtenerla:** abre el Explorador y pulsa **Este equipo** en el panel izquierdo.
>
> **Debe verse:** las unidades con la barra de espacio usado, y las carpetas personales (Escritorio, Documentos, Descargas, Música, Imágenes, Vídeos).

### 1.3. Pestañas y atajos

Desde Windows 11 23H2, el Explorador admite **pestañas**, como un navegador. Los atajos del Explorador:

| Atajo | Acción |
|---|---|
| `Win + E` | Abrir el Explorador |
| `Ctrl + T` | Nueva pestaña |
| `Ctrl + W` | Cerrar la pestaña |
| `Ctrl + Tab` | Cambiar de pestaña |
| `Alt + D` o `Ctrl + L` | Ir a la barra de dirección |
| `F2` | Cambiar el nombre del elemento seleccionado |
| `Ctrl + Shift + N` | Crear carpeta nueva |
| `Alt + Intro` | Propiedades del elemento |
| `F5` | Actualizar |
| `Alt + ←` / `Alt + →` | Atrás y adelante |
| `Alt + ↑` | Subir a la carpeta superior |
| `Supr` | Enviar a la Papelera |
| `Shift + Supr` | Eliminar **sin pasar por la Papelera** |

> **Advertencia:** `Shift + Supr` elimina el archivo directamente, sin pasar por la Papelera de reciclaje. No hay deshacer.

---

## 2. Carpetas del sistema

El volumen de Windows (`C:`) tiene una estructura estable. Estas son las carpetas que debe conocer un administrador:

| Carpeta | Contenido |
|---|---|
| `C:\Windows` | El sistema operativo. |
| `C:\Windows\System32` | Programas y bibliotecas del sistema de **64 bits** (aunque el nombre sugiera 32). |
| `C:\Windows\SysWOW64` | Programas y bibliotecas de **32 bits**, para compatibilidad. |
| `C:\Windows\Temp` | Archivos temporales del sistema. |
| `C:\Program Files` | Programas de 64 bits instalados. |
| `C:\Program Files (x86)` | Programas de 32 bits instalados. |
| `C:\ProgramData` | Datos de programas comunes a todos los usuarios (oculta por defecto). |
| `C:\Users` | Perfiles de los usuarios. |
| `C:\Windows\System32\drivers\etc` | Contiene el archivo `hosts` (resolución de nombres local). |
| `C:\$Recycle.Bin` | La Papelera de reciclaje (oculta). |
| `C:\Recovery` | Datos de recuperación (oculta). |

> **Captura 07-03** · `imagenes/capturas/tema07/07-03_raiz_c.png`
>
> **Cómo obtenerla:** abre el Explorador, entra en **Este equipo > Disco local (C:)** y activa **Ver > Mostrar > Elementos ocultos**.
>
> **Debe verse:** las carpetas `Program Files`, `Program Files (x86)`, `Users`, `Windows`, y las ocultas `ProgramData` y `$Recycle.Bin`.

> **Nota:** En Linux, el equivalente de `Program Files` es `/usr`, el de `C:\Windows` es `/usr/bin` y `/lib`, el de `C:\Users` es `/home`, y los datos comunes de los programas (`ProgramData`) se reparten entre `/etc` y `/var/lib` (apunte 01 del curso de Linux).

---

## 3. El perfil de usuario

### 3.1. Estructura del perfil

Cada usuario que inicia sesión tiene un **perfil**: una carpeta dentro de `C:\Users` con sus archivos y su configuración.

| Carpeta del perfil | Contenido |
|---|---|
| `Desktop` | Lo que hay en el escritorio. |
| `Documents` | Documentos personales. |
| `Downloads` | Descargas. |
| `Pictures`, `Music`, `Videos` | Imágenes, música y vídeos. |
| `AppData` (oculta) | Configuración de los programas del usuario (apartado siguiente). |
| `NTUSER.DAT` (oculto) | Parte del registro de Windows correspondiente al usuario. |

La carpeta `AppData` tiene tres subcarpetas:

| Subcarpeta | Uso |
|---|---|
| `AppData\Local` | Datos que **no viajan** con el usuario: cachés, archivos temporales. |
| `AppData\LocalLow` | Datos de bajo nivel de integridad (navegadores en modo restringido). |
| `AppData\Roaming` | Configuración que **viaja** con el usuario en perfiles móviles (dominio). |

Además existen perfiles especiales en `C:\Users`:

| Perfil | Función |
|---|---|
| `Default` | Plantilla que se copia al crear un usuario nuevo. |
| `Public` | Carpeta compartida entre todos los usuarios del equipo. |
| `Todos los usuarios` | Enlace a `C:\ProgramData`. |

> **Recuerda:** El perfil se crea la **primera vez** que el usuario inicia sesión, no cuando se crea la cuenta (tema 8). Es parecido al `/home/usuario` de Linux, que `useradd -m` crea con la cuenta.

### 3.2. Nombre real y nombre traducido

En un Windows en español, las carpetas personales se **muestran** en español (`Documentos`, `Escritorio`, `Imágenes`), pero en el disco se llaman en inglés (`Documents`, `Desktop`, `Pictures`). El Explorador traduce el nombre usando un archivo oculto `desktop.ini` que hay dentro de cada carpeta.

| Nombre mostrado en el Explorador | Nombre real en el disco |
|---|---|
| Escritorio | `Desktop` |
| Documentos | `Documents` |
| Descargas | `Downloads` |
| Imágenes | `Pictures` |
| Música | `Music` |
| Vídeos | `Videos` |

Esto se ve en cuanto se lista la carpeta en PowerShell:

```powershell
Get-ChildItem "C:\Users\$env:USERNAME" | Select-Object Name
```

`$env:USERNAME` es la variable con el nombre de usuario actual; `Get-ChildItem` lista el contenido y `Select-Object Name` muestra solo el nombre.

> **Captura 07-04** · `imagenes/capturas/tema07/07-04_nombres_reales.png`
>
> **Cómo obtenerla:** abre PowerShell (`Win + X`, luego `I`), ejecuta el comando anterior y, a su lado, deja el Explorador abierto en `C:\Users\<tu usuario>` con los nombres traducidos.
>
> **Debe verse:** en PowerShell, los nombres `Desktop`, `Documents`, `Downloads`… y en el Explorador, `Escritorio`, `Documentos`, `Descargas`.

> **Importante:** En scripts, rutas y comandos hay que escribir **siempre el nombre real** (`C:\Users\ana\Documents`), no el traducido: `C:\Users\ana\Documentos` no existe en el disco y daría error.

### 3.3. Variables de entorno y carpetas conocidas

Para no escribir rutas completas, Windows define **variables de entorno** con las ubicaciones habituales. En CMD se escriben entre porcentajes (`%USERPROFILE%`) y en PowerShell con el prefijo `$env:` (`$env:USERPROFILE`).

| Variable | Valor típico | Contenido |
|---|---|---|
| `%USERPROFILE%` | `C:\Users\ana` | Carpeta del perfil del usuario |
| `%APPDATA%` | `C:\Users\ana\AppData\Roaming` | Configuración que viaja con el usuario |
| `%LOCALAPPDATA%` | `C:\Users\ana\AppData\Local` | Datos locales del usuario |
| `%TEMP%` | `C:\Users\ana\AppData\Local\Temp` | Temporales del usuario |
| `%WINDIR%` | `C:\Windows` | Carpeta del sistema |
| `%PROGRAMFILES%` | `C:\Program Files` | Programas de 64 bits |
| `%COMPUTERNAME%` | `WIN11-PRO-01` | Nombre del equipo |

Los programas y los scripts también pueden preguntar **dónde está de verdad** una carpeta conocida. Es lo más fiable, porque la ubicación cambia, por ejemplo, cuando OneDrive redirige `Documents`:

```powershell
[Environment]::GetFolderPath("MyDocuments")
[Environment]::GetFolderPath("Desktop")
```

> **Advertencia:** Si OneDrive hace copia de **Documentos**, esa carpeta pasa a estar en `C:\Users\ana\OneDrive\Documentos` (con el nombre traducido incluso en disco). Un script que asuma `C:\Users\ana\Documents` fallaría. Usa siempre `GetFolderPath`.

También hay atajos para abrir carpetas especiales con el comando `shell:` en **Ejecutar** (`Win + R`):

| Comando | Abre |
|---|---|
| `shell:startup` | Programas que se ejecutan al iniciar sesión (usuario actual) |
| `shell:common startup` | Lo mismo, para todos los usuarios |
| `shell:appdata` | `AppData\Roaming` |
| `shell:downloads` | Descargas |
| `shell:sendto` | Menú **Enviar a** |
| `shell:recyclebinfolder` | Papelera de reciclaje |

---

## 4. Bibliotecas

Una **biblioteca** es una vista virtual que reúne varias carpetas, de ubicaciones distintas, en un único punto. Por ejemplo, la biblioteca **Documentos** muestra a la vez `C:\Users\ana\Documents` y `C:\Users\Public\Documents`. Los archivos **no se mueven**: solo se muestran juntos.

Windows 11 las **oculta por defecto**. Para mostrarlas en el panel de navegación:

> **Captura 07-05** · `imagenes/capturas/tema07/07-05_bibliotecas.png`
>
> **Cómo obtenerla:** en el Explorador, pulsa el menú **…** de la barra de comandos y elige **Opciones**. En la pestaña **Ver**, marca **Mostrar bibliotecas** (en el apartado **Panel de navegación**). Cierra con **Aceptar**.
>
> **Debe verse:** en el panel de navegación, el elemento **Bibliotecas** con **Documentos**, **Música**, **Imágenes** y **Vídeos**.

Para abrir la lista de bibliotecas directamente, escribe `shell:Libraries` en **Ejecutar** (`Win + R`). Para crear una biblioteca propia: clic derecho sobre **Bibliotecas** > **Nuevo** > **Biblioteca**, y después **Incluir una carpeta** para añadir ubicaciones.

> **Nota:** Las bibliotecas importan para el **Historial de archivos** (tema 11), que hace copia de seguridad de ellas por defecto.

---

## 5. Opciones de carpeta

Los ajustes más importantes del Explorador son dos: mostrar las **extensiones** de los archivos y mostrar los **archivos ocultos**.

| Ajuste | Dónde | Por qué importa |
|---|---|---|
| **Extensiones de nombre de archivo** | **Ver > Mostrar > Extensiones de nombre de archivo** | Por defecto Windows las oculta. Verlas evita confundir `factura.pdf` con `factura.pdf.exe`, un truco clásico de *malware*. |
| **Elementos ocultos** | **Ver > Mostrar > Elementos ocultos** | Para ver `AppData`, `ProgramData` y otros. |
| **Archivos protegidos del sistema** | **Opciones > Ver** | Quita la marca de **Ocultar archivos protegidos del sistema operativo** para ver `pagefile.sys` o `hiberfil.sys`. |

> **Captura 07-06** · `imagenes/capturas/tema07/07-06_mostrar_extensiones.png`
>
> **Cómo obtenerla:** en el Explorador, pulsa **Ver** en la barra de comandos y coloca el cursor sobre **Mostrar**.
>
> **Debe verse:** el submenú con **Extensiones de nombre de archivo** y **Elementos ocultos** marcados.

El cuadro completo de opciones está en **… > Opciones > Ver**, o con el comando `control folders`.

> **Captura 07-07** · `imagenes/capturas/tema07/07-07_opciones_carpeta.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `control folders` y pulsa Intro. Abre la pestaña **Ver**.
>
> **Debe verse:** la lista de **Configuración avanzada** con **Mostrar archivos, carpetas y unidades ocultos**, **Ocultar las extensiones de archivo para tipos de archivo conocidos** y **Ocultar archivos protegidos del sistema operativo**.

Desde PowerShell, los archivos ocultos se muestran con `-Force`:

```powershell
Get-ChildItem -Path "C:\Users\$env:USERNAME" -Force
```

> **Advertencia:** Los archivos protegidos del sistema están ocultos por una razón. Mostrarlos para mirarlos es seguro; **borrarlos o moverlos** puede dejar el sistema sin arrancar.

El atributo **Oculto** se pone y quita en **Propiedades > General > Oculto** o con el comando `attrib`:

| Comando | Descripción |
|---|---|
| `attrib +h archivo.txt` | Marca el archivo como oculto. |
| `attrib -h archivo.txt` | Quita la marca de oculto. |
| `attrib +r archivo.txt` | Marca el archivo como de solo lectura. |
| `attrib archivo.txt` | Muestra los atributos del archivo. |

---

## 6. Ver, ordenar y agrupar

El botón **Ver** de la barra de comandos cambia cómo se muestran los archivos:

| Vista | Para qué sirve |
|---|---|
| **Iconos muy grandes, grandes, medianos** | Carpetas de imágenes, para ver miniaturas. |
| **Iconos pequeños** y **Lista** | Muchos archivos en poco espacio. |
| **Detalles** | La vista del administrador: una fila por archivo con nombre, fecha, tipo y tamaño. |
| **Mosaicos** y **Contenido** | Vista intermedia con más información. |

En la vista **Detalles**, las **columnas** se pueden ordenar con un clic en la cabecera, y se añaden más con clic derecho sobre la cabecera (por ejemplo, **Fecha de creación**, **Autores**, **Tamaño**).

| Acción | Cómo |
|---|---|
| **Ordenar** | **Ordenar** en la barra de comandos, o clic en la cabecera de la columna. |
| **Agrupar** | **Ordenar > Agrupar por** y la propiedad: tipo, tamaño, fecha de modificación. |
| **Aplicar la vista a todas las carpetas** | **… > Opciones > Ver > Aplicar a las carpetas** (en el cuadro de opciones). |

> **Captura 07-08** · `imagenes/capturas/tema07/07-08_vista_detalles_agrupada.png`
>
> **Cómo obtenerla:** abre una carpeta con archivos variados (por ejemplo, `C:\Windows\System32`). Pulsa **Ver > Detalles** y después **Ordenar > Agrupar por > Tipo**.
>
> **Debe verse:** los archivos organizados en grupos por tipo (Aplicación, Extensión de la aplicación, Archivo de texto…) con la cabecera de cada grupo y su número de elementos.

---

## 7. Búsqueda

Hay dos formas de buscar archivos: con el Explorador (interfaz gráfica) y con PowerShell (línea de comandos).

**Cuadro de búsqueda del Explorador.** Busca en la carpeta actual y sus subcarpetas. Admite comodines y filtros:

| Ejemplo | Busca |
|---|---|
| `informe` | Archivos cuyo nombre o contenido incluye «informe». |
| `*.pdf` | Todos los PDF (comodín `*` para cualquier texto, `?` para un carácter). |
| `tipo:imagen` | Solo imágenes. Otros tipos: `tipo:documento`, `tipo:música`, `tipo:vídeo`. |
| `tamaño:>10MB` | Archivos de más de 10 MB. |
| `modificado:ayer` | Archivos modificados ayer. Otros: `esta semana`, `este mes`. |
| `nombre:factura` | Solo en el **nombre** del archivo, no en el contenido. |

> **Captura 07-09** · `imagenes/capturas/tema07/07-09_busqueda.png`
>
> **Cómo obtenerla:** abre `C:\Windows`, haz clic en el cuadro de búsqueda (arriba a la derecha) y escribe `*.log`.
>
> **Debe verse:** la lista de resultados con la ruta de cada archivo, y la pestaña **Búsqueda** en la barra de comandos con opciones de filtrar.

> **Nota:** La búsqueda por **contenido** usa el **índice de Windows**. Las carpetas no indexadas se buscan más despacio. Se configura en **Configuración > Privacidad y seguridad > Buscar en Windows**, o con `control srchadmin.dll`.

**PowerShell.** Para búsquedas más precisas y que se puedan repetir en un guion:

```powershell
Get-ChildItem -Path C:\Users\$env:USERNAME\Documents -Recurse -Filter *.pdf
Get-ChildItem -Path C:\Windows -Recurse -File -ErrorAction SilentlyContinue | Where-Object Length -gt 100MB
```

| Elemento | Descripción |
|---|---|
| `-Recurse` | Entra en las subcarpetas. |
| `-Filter *.pdf` | Filtra por nombre (rápido, lo aplica el sistema de archivos). |
| `-File` | Solo archivos, no carpetas. |
| `-ErrorAction SilentlyContinue` | Ignora las carpetas a las que no se puede acceder. |
| `Where-Object Length -gt 100MB` | Se queda solo con los archivos de más de 100 MB. |

> **Recuerda:** `Get-ChildItem` es el equivalente en PowerShell de `ls` y de `find` en Linux, y `dir` es un alias suyo (tema 14). `Where-Object` se parece a `grep` aplicado a las propiedades de los objetos.

---

## 8. Compresión de archivos

Windows 11 sabe comprimir y descomprimir sin programas adicionales:

| Operación | Cómo |
|---|---|
| **Comprimir** | Clic derecho sobre los archivos > **Comprimir en…** y elegir **Archivo ZIP**, **7z** o **TAR** (desde Windows 11 23H2). En versiones anteriores: **Enviar a > Carpeta comprimida (en zip)**. |
| **Descomprimir** | Clic derecho sobre el `.zip` > **Extraer todo…**, y elegir carpeta de destino. |
| **Abrir** un `.rar`, `.7z` o `.tar.gz` | Las versiones 23H2 y posteriores los abren de forma nativa (con una biblioteca de código abierto). |

> **Captura 07-10** · `imagenes/capturas/tema07/07-10_comprimir.png`
>
> **Cómo obtenerla:** selecciona dos o tres archivos, haz clic derecho y pasa el cursor por **Comprimir en…**.
>
> **Debe verse:** el submenú con **Archivo ZIP**, **Archivo 7z** y **Archivo TAR**, y la opción **Configuración adicional**.

Desde la consola, PowerShell incluye dos cmdlets:

```powershell
Compress-Archive -Path "C:\Datos\*" -DestinationPath "C:\Copias\datos.zip"
Expand-Archive -Path "C:\Copias\datos.zip" -DestinationPath "C:\Restaurado"
```

Windows 10 y 11 incluyen también `tar` (el programa `bsdtar`), que se usa igual que en Linux:

```powershell
tar -cvf C:\Copias\datos.tar C:\Datos
tar -xvf C:\Copias\datos.tar -C C:\Restaurado
```

| Opción | Descripción |
|---|---|
| `-c` | Crea un archivo. |
| `-x` | Extrae un archivo. |
| `-v` | Muestra los archivos que procesa. |
| `-f` | Nombre del archivo `.tar`. |
| `-C` | Carpeta de destino de la extracción. |

> **Nota:** No confundas la **carpeta comprimida** (`.zip`) con la **compresión NTFS** (**Propiedades > Avanzados > Comprimir contenido**). La segunda es transparente: el archivo sigue viéndose igual y Windows lo descomprime al abrirlo, pero **solo ahorra espacio en ese disco** y no sirve para enviarlo por correo.

---

## 9. OneDrive

**OneDrive** es el servicio de almacenamiento en la nube de Microsoft, integrado en el Explorador. Con una cuenta Microsoft se obtienen **5 GB gratuitos** (más con una suscripción de Microsoft 365 o con la cuenta de una organización).

Su función principal es **sincronizar** una carpeta del equipo (`C:\Users\ana\OneDrive`) con la nube, de forma que los archivos se conservan si el equipo se estropea y se pueden abrir desde otro dispositivo.

Cada archivo muestra un **estado** con un icono:

| Icono | Estado | Significado |
|---|---|---|
| Nube | **Solo en línea** | El archivo está en la nube; no ocupa espacio en el disco. |
| Círculo con marca verde | **Disponible localmente** | Se descargó al abrirlo; se puede liberar. |
| Círculo verde relleno | **Siempre disponible** | Se mantiene siempre en el equipo. |
| Flechas circulares | **Sincronizando** | Se está subiendo o descargando. |

Esta función se llama **Archivos bajo demanda** (*Files On-Demand*). Se activa en la configuración de OneDrive (icono de la nube en el área de notificación).

> **Captura 07-11** · `imagenes/capturas/tema07/07-11_onedrive.png`
>
> **Cómo obtenerla:** haz clic en el icono de la nube de **OneDrive** del área de notificación (junto al reloj) y pulsa el engranaje de **Configuración**. Si no está iniciado, búscalo en Inicio.
>
> **Debe verse:** la ventana de OneDrive con el espacio usado y, en **Configuración > Sincronizar y copia de seguridad**, el botón **Administrar copia de seguridad**.

La función de **copia de seguridad de carpetas** redirige **Escritorio**, **Documentos** e **Imágenes** a OneDrive. Se gestiona en **Configuración > Cuentas > Copia de seguridad de Windows**.

> **Advertencia:** Con OneDrive activado sobre `Documents`, la carpeta cambia de ubicación en disco (apartado 3.3). Si el usuario cierra la sesión de OneDrive sin cuidado, puede encontrarse con archivos «desaparecidos» que siguen en la nube. En un equipo de aula con cuenta local, normalmente no se usa OneDrive.

> **Nota:** En equipos con una cuenta local, OneDrive no se configura automáticamente. Se puede usar igualmente iniciando sesión en la aplicación con una cuenta Microsoft, sin cambiar la cuenta de Windows.
