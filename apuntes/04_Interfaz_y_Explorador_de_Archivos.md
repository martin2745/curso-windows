# Interfaz de Windows 11 y Explorador de archivos

## Índice

1. [El escritorio y sus elementos](#1-el-escritorio-y-sus-elementos)
   - [Menú Inicio y menú de usuario avanzado](#11-menú-inicio-y-menú-de-usuario-avanzado)
   - [Barra de tareas y área de notificación](#12-barra-de-tareas-y-área-de-notificación)
   - [Organizar ventanas](#13-organizar-ventanas)
2. [Configuración y Panel de control](#2-configuración-y-panel-de-control)
3. [El Explorador de archivos](#3-el-explorador-de-archivos)
   - [Partes de la ventana](#31-partes-de-la-ventana)
   - [Opciones de carpeta y vistas](#32-opciones-de-carpeta-y-vistas)
   - [Búsqueda y compresión](#33-búsqueda-y-compresión)
4. [Carpetas del sistema y perfil de usuario](#4-carpetas-del-sistema-y-perfil-de-usuario)
   - [Carpetas del sistema](#41-carpetas-del-sistema)
   - [El perfil de usuario](#42-el-perfil-de-usuario)
   - [Variables de entorno](#43-variables-de-entorno)
5. [Atajos de teclado útiles](#5-atajos-de-teclado-útiles)

---

## 1. El escritorio y sus elementos

El **escritorio** es la pantalla principal de Windows: la superficie donde se trabaja con ventanas, archivos y programas. Windows 11 mantiene los elementos clásicos con una interfaz rediseñada: esquinas redondeadas, iconos centrados en la barra de tareas y menús más sencillos.

| Elemento | Descripción |
|---|---|
| **Fondo** | Imagen o color de la pantalla. Sobre él se colocan iconos y accesos directos. |
| **Iconos** | Representan archivos, carpetas y programas. Por defecto solo está la **Papelera de reciclaje**. |
| **Menú Inicio** | Punto de partida para abrir programas, buscar y apagar el equipo. |
| **Barra de tareas** | Muestra los programas fijados y los abiertos, y da acceso al área de notificación. |
| **Área de notificación** | Zona de la derecha con la hora, el volumen, la red y los programas en segundo plano. |

> **Captura 04-01** · `imagenes/capturas/tema04/04-01_escritorio.png`
>
> **Cómo obtenerla:** con el escritorio despejado, pulsa `Win + D` para minimizar todas las ventanas.
>
> **Debe verse:** el escritorio completo con la barra de tareas, el menú Inicio cerrado y el área de notificación.

> **Nota:** Un **acceso directo** es un archivo (`.lnk`) que apunta a otro programa o carpeta. Se reconoce por la flecha en la esquina del icono. Eliminarlo no borra el programa original.

### 1.1. Menú Inicio y menú de usuario avanzado

El menú Inicio se abre con la tecla `Win` o con el botón **Inicio**. Tiene tres zonas: **Anclado** (programas fijados), **Recomendado** (archivos y programas recientes) y, abajo, el nombre de la cuenta y el botón de **Apagar o reiniciar**. Al escribir con el menú abierto se activa la **búsqueda**.

> **Captura 04-02** · `imagenes/capturas/tema04/04-02_menu_inicio.png`
>
> **Cómo obtenerla:** pulsa la tecla `Win`.
>
> **Debe verse:** las zonas Anclado y Recomendado, el cuadro de búsqueda y el botón de encendido.

El **menú de usuario avanzado** (`Win + X`, o clic derecho sobre el botón Inicio) es el acceso rápido del administrador. Reúne herramientas que se usan durante todo el curso:

| Entrada | Para qué sirve |
|---|---|
| **Administración de discos** | Particiones y volúmenes (tema 2). |
| **Administrador de dispositivos** | Controladores y hardware. |
| **Administración de equipos** | Usuarios, grupos y servicios (tema 5). |
| **Terminal (administrador)** | Consola de PowerShell con permisos elevados (tema 8). |
| **Ejecutar** | El mismo cuadro de `Win + R`. |

> **Captura 04-03** · `imagenes/capturas/tema04/04-03_menu_win_x.png`
>
> **Cómo obtenerla:** pulsa `Win + X`.
>
> **Debe verse:** el menú con las entradas anteriores.

### 1.2. Barra de tareas y área de notificación

La **barra de tareas** muestra el botón Inicio, la búsqueda, la **Vista de tareas**, los programas fijados y los abiertos (con una barra bajo el icono). Un clic derecho sobre un programa permite **fijarlo** o cerrarlo, y con la rueda o `Win + número` se abre el programa que ocupa esa posición.

A la derecha, el **área de notificación** reúne la hora, la red, el sonido y los iconos de programas en segundo plano. Al pulsar el grupo de red, volumen y batería se abre la **Configuración rápida** (wifi, modo avión, brillo, ahorro de batería). Al pulsar la fecha se abren el **calendario** y las **notificaciones**.

> **Captura 04-04** · `imagenes/capturas/tema04/04-04_configuracion_rapida.png`
>
> **Cómo obtenerla:** pulsa `Win + A`.
>
> **Debe verse:** el panel de configuración rápida con los mosaicos de red, sonido y brillo.

### 1.3. Organizar ventanas

Con muchas ventanas abiertas, Windows 11 ofrece dos herramientas:

| Herramienta | Atajo | Descripción |
|---|---|---|
| **Snap Layouts** | `Win + Z` o pasar el ratón sobre el botón maximizar | Acopla la ventana en mitades, tercios o cuadrantes. |
| **Acoplar con flechas** | `Win + ← →` | Lleva la ventana a la mitad izquierda o derecha. |
| **Vista de tareas** | `Win + Tab` | Muestra todas las ventanas y los escritorios virtuales. |
| **Escritorios virtuales** | `Win + Ctrl + D` (nuevo), `Win + Ctrl + ← →` (cambiar) | Agrupa programas por contexto (por ejemplo, uno para la VM y otro para los apuntes). |

> **Captura 04-05** · `imagenes/capturas/tema04/04-05_snap_layouts.png`
>
> **Cómo obtenerla:** pasa el ratón sobre el botón de maximizar de una ventana.
>
> **Debe verse:** el desplegable con las distribuciones disponibles.

---

## 2. Configuración y Panel de control

Windows tiene **dos herramientas** para ajustar el sistema: la **Configuración** (`Win + I`), moderna y con búsqueda, y el **Panel de control** (`Win + R`, escribe `control`), el clásico. Muchos ajustes están solo en una de las dos, y los administradores usan ambas.

| Herramienta | Se abre con | Para qué la usamos en el curso |
|---|---|---|
| **Configuración** | `Win + I` | Windows Update, cuentas, red, aplicaciones, personalización. |
| **Panel de control** | `control` | Firewall clásico, opciones de energía, programas y características. |
| **Consolas `.msc`** | `Win + R` | `diskmgmt.msc`, `devmgmt.msc`, `lusrmgr.msc`, `gpedit.msc`, `compmgmt.msc`. |

Cada página de Configuración tiene una dirección propia, que se puede abrir desde `Win + R` o desde PowerShell:

```powershell
start ms-settings:windowsupdate
start ms-settings:network-ethernet
start ms-settings:about
```

`ms-settings:` es un protocolo que abre directamente una página de Configuración. `ms-settings:about` muestra la edición, la versión y la compilación del sistema.

> **Captura 04-06** · `imagenes/capturas/tema04/04-06_configuracion.png`
>
> **Cómo obtenerla:** pulsa `Win + I`.
>
> **Debe verse:** la ventana de Configuración con el menú lateral (Sistema, Bluetooth y dispositivos, Red e Internet, Cuentas...).

> **Recuerda:** Si no encuentras un ajuste en Configuración, búscalo en el **Panel de control** o en una consola `.msc`. Y al revés.

---

## 3. El Explorador de archivos

El **Explorador de archivos** (`Win + E`) es la herramienta de Windows para navegar por discos, carpetas y archivos. Se usa desde el primer día y es donde se aplican los permisos del tema 5.

### 3.1. Partes de la ventana

| Parte | Descripción |
|---|---|
| **Barra de direcciones** | Ruta actual. Se puede escribir o pegar una ruta (`C:\Users`, o una ruta UNC `\\servidor\recurso`). |
| **Panel de navegación** | Árbol de la izquierda: **Inicio**, **Galería**, OneDrive, **Este equipo** y la red. |
| **Barra de comandos** | Botones **Nuevo**, **Cortar**, **Copiar**, **Pegar**, **Cambiar nombre**, **Eliminar**, **Ordenar** y **Ver**. |
| **Panel de contenido** | Los archivos y carpetas de la ubicación actual. |
| **Panel de detalles o de vista previa** | Información o vista previa del elemento seleccionado (`Alt + P`). |

**Este equipo** muestra los discos y las unidades de red con su espacio libre; es la vista que más se usa para comprobar particiones (tema 2). El Explorador admite **pestañas** (`Ctrl + T`, `Ctrl + W`).

> **Captura 04-07** · `imagenes/capturas/tema04/04-07_explorador.png`
>
> **Cómo obtenerla:** pulsa `Win + E` y entra en **Este equipo**.
>
> **Debe verse:** la barra de direcciones, el panel de navegación y las unidades con sus barras de espacio.

### 3.2. Opciones de carpeta y vistas

Por defecto el Explorador oculta información útil para un administrador. Se cambia en **Ver > Mostrar**:

| Opción | Efecto |
|---|---|
| **Extensiones de nombre de archivo** | Muestra `.txt`, `.exe`, `.ps1`. **Actívala siempre:** evita abrir `factura.pdf.exe` creyendo que es un PDF. |
| **Elementos ocultos** | Muestra archivos y carpetas con el atributo oculto (`AppData`, `ProgramData`). |
| **Archivos protegidos del sistema** | Se activa en **Opciones > Ver** (se desmarca *Ocultar archivos protegidos del sistema operativo*). |

Para ordenar y agrupar se usa **Ordenar** (nombre, fecha, tipo, tamaño) y **Ver** (iconos, lista, detalles). En la vista **Detalles**, un clic derecho sobre la cabecera permite añadir columnas.

> **Captura 04-08** · `imagenes/capturas/tema04/04-08_opciones_carpeta.png`
>
> **Cómo obtenerla:** en el Explorador, **Ver > Mostrar** (o **... > Opciones > pestaña Ver**).
>
> **Debe verse:** las casillas de extensiones y elementos ocultos marcadas.

### 3.3. Búsqueda y compresión

El cuadro de búsqueda de la esquina busca en la carpeta actual y sus subcarpetas. Admite filtros como `tipo:imagen`, `tamaño:>10MB`, `modificado:ayer` y `nombre:informe`.

Windows incluye compresión **ZIP** de serie: clic derecho sobre un archivo o carpeta, **Comprimir en archivo ZIP**. Desde PowerShell:

```powershell
Compress-Archive -Path C:\Datos -DestinationPath C:\Copias\datos.zip
Expand-Archive -Path C:\Copias\datos.zip -DestinationPath C:\Restaurado
```

| Cmdlet | Descripción |
|---|---|
| `Compress-Archive` | Crea un archivo ZIP a partir de archivos o carpetas. |
| `Expand-Archive` | Extrae un ZIP en la carpeta indicada. |

---

## 4. Carpetas del sistema y perfil de usuario

### 4.1. Carpetas del sistema

Conviene conocer las carpetas que Windows crea en `C:\`:

| Carpeta | Contenido |
|---|---|
| `C:\Windows` | El sistema operativo. `System32` guarda las herramientas y bibliotecas del sistema. |
| `C:\Program Files` | Programas de **64 bits**. |
| `C:\Program Files (x86)` | Programas de **32 bits**. |
| `C:\ProgramData` | Datos de programas comunes a todos los usuarios (oculta). |
| `C:\Users` | Perfiles de los usuarios. |

> **Advertencia:** No muevas ni borres nada de `C:\Windows` ni de `Program Files` a mano. Los programas se instalan y desinstalan con sus instaladores.

### 4.2. El perfil de usuario

Cada usuario tiene una carpeta en `C:\Users\<nombre>` con sus documentos y su configuración. Se crea la **primera vez** que el usuario inicia sesión, no al crear la cuenta.

| Carpeta del perfil | Contenido |
|---|---|
| `Desktop`, `Documents`, `Downloads` | Escritorio, documentos y descargas del usuario. |
| `Pictures`, `Music`, `Videos` | Multimedia. |
| `AppData` (oculta) | Configuración de los programas del usuario. Tiene tres subcarpetas: `Local`, `LocalLow` y `Roaming`. |
| `NTUSER.DAT` (oculto) | La parte del registro del usuario (`HKEY_CURRENT_USER`). |

Dos cuentas no tienen perfil propio visible: `Public` (compartida por todos) y `Default` (la plantilla que se copia al crear un perfil nuevo).

> **Nota:** Algunas carpetas se muestran traducidas en el Explorador (por ejemplo, **Documentos**) pero su nombre real en disco es `Documents`. En scripts hay que usar el nombre real, o mejor las variables del apartado siguiente.

> **Captura 04-09** · `imagenes/capturas/tema04/04-09_perfil_usuario.png`
>
> **Cómo obtenerla:** en el Explorador, entra en `C:\Users` y abre la carpeta de tu usuario. Activa **Elementos ocultos**.
>
> **Debe verse:** las carpetas del perfil, incluida `AppData` atenuada por estar oculta.

### 4.3. Variables de entorno

Las **variables de entorno** guardan rutas y datos del sistema. Se escriben entre porcentajes en CMD (`%USERPROFILE%`) y con `$env:` en PowerShell.

| Variable | Valor típico |
|---|---|
| `%USERPROFILE%` | `C:\Users\admin` |
| `%APPDATA%` | `C:\Users\admin\AppData\Roaming` |
| `%LOCALAPPDATA%` | `C:\Users\admin\AppData\Local` |
| `%TEMP%` | Carpeta temporal del usuario. |
| `%COMPUTERNAME%` | Nombre del equipo. |
| `%SystemRoot%` | `C:\Windows` |
| `%ProgramFiles%` | `C:\Program Files` |

```powershell
$env:USERPROFILE
[Environment]::GetFolderPath("MyDocuments")
```

La segunda orden devuelve la ruta real de **Documentos** aunque el usuario la haya movido (por ejemplo, a OneDrive).

> **Advertencia:** Con **OneDrive** activado, las carpetas Escritorio, Documentos e Imágenes pueden moverse a la nube y cambiar de ubicación en disco. En equipos de aula con cuenta local normalmente no se usa.

---

## 5. Atajos de teclado útiles

| Atajo | Acción |
|---|---|
| `Win` | Abre el menú Inicio. |
| `Win + E` | Abre el Explorador de archivos. |
| `Win + R` | Abre **Ejecutar**. |
| `Win + X` | Menú de usuario avanzado. |
| `Win + I` | Configuración. |
| `Win + D` | Muestra el escritorio. |
| `Win + L` | Bloquea la sesión. |
| `Win + Tab` | Vista de tareas y escritorios virtuales. |
| `Win + ← →` | Acopla la ventana a un lado. |
| `Ctrl + Shift + Esc` | Administrador de tareas. |
| `Alt + Tab` | Cambia entre ventanas. |
| `Win + Mayús + S` | Herramienta Recortes (captura de pantalla). |
| `F2` | Cambia el nombre del elemento seleccionado. |
| `Alt + Intro` | Propiedades del elemento seleccionado. |

> **Recuerda:** Para las capturas de los apuntes, `Win + Mayús + S` abre la **Herramienta Recortes**, que permite seleccionar una zona y la copia al portapapeles. Guarda cada imagen con el nombre que indica su recuadro de captura.
