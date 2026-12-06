# Interfaz de Windows 11 y Explorador de archivos

## Índice

1. [El escritorio y sus elementos](#1-el-escritorio-y-sus-elementos)
   - [Menú Inicio y menú de usuario avanzado](#11-menú-inicio-y-menú-de-usuario-avanzado)
   - [Barra de tareas y área de notificación](#12-barra-de-tareas-y-área-de-notificación)
   - [Organizar ventanas](#13-organizar-ventanas)
2. [Configuración y Panel de control](#2-configuración-y-panel-de-control)
   - [Consolas `.msc`](#consolas-msc)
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

### 1.1. Menú Inicio y menú de usuario avanzado

El menú Inicio se abre con la tecla `Win` o con el botón **Inicio**. Tiene tres zonas: **Anclado** (programas fijados), **Recomendado** (archivos y programas recientes) y, abajo, el nombre de la cuenta y el botón de **Apagar o reiniciar**. Al escribir con el menú abierto se activa la **búsqueda**.

El **menú de usuario avanzado** (`Win + X`, o clic derecho sobre el botón Inicio) es el acceso rápido del administrador. Reúne, en una sola lista, las herramientas de administración que se usan durante todo el curso.

Las entradas, de arriba abajo:

| Entrada | Qué hace |
|---|---|
| **Aplicaciones instaladas** | Lista los programas y aplicaciones instalados, con su tamaño, y permite **desinstalarlos** o moverlos. Equivale a **Configuración > Aplicaciones**. |
| **Centro de movilidad** | Panel rápido para portátiles: brillo, volumen, estado de la batería, tipo de pantalla y conexión a proyectores. En un equipo de sobremesa o una máquina virtual apenas aparece contenido. |
| **Opciones de energía** | Elige cuándo se apaga la pantalla o se suspende el equipo y qué hace al cerrar la tapa o pulsar el botón de encendido. Es la página de **Energía** de Configuración. |
| **Visor de eventos** | Abre `eventvwr.msc`: el **registro** donde Windows anota errores, advertencias y sucesos del sistema, la seguridad y las aplicaciones. Es la primera herramienta para averiguar por qué falló algo. |
| **Sistema** | Muestra la página **Acerca de**: nombre del equipo, procesador, memoria, edición, versión y compilación de Windows. Desde aquí también se **cambia el nombre del equipo**. |
| **Administrador de dispositivos** | Abre `devmgmt.msc`: lista todo el hardware y sus **controladores**. Un dispositivo con un triángulo amarillo indica un problema; permite actualizar, deshabilitar o desinstalar controladores. |
| **Conexiones de red** | Muestra los **adaptadores de red** (`ncpa.cpl`), con su estado. Con clic derecho se habilitan, se deshabilitan y se editan sus propiedades (dirección IP, DNS). |
| **Administración de discos** | Abre `diskmgmt.msc`: discos, **particiones** y volúmenes. Permite crear, formatear, ampliar y reducir volúmenes, y cambiar letras de unidad (tema de discos y particiones). |
| **Administración de equipos** | Abre `compmgmt.msc`: una consola que reúne el Visor de eventos, las carpetas compartidas, los usuarios y grupos locales, el Administrador de dispositivos, la Administración de discos y los servicios. |
| **Terminal** | Abre la **Terminal de Windows** (PowerShell por defecto) con los permisos de tu usuario. |
| **Terminal (administrador)** | La misma terminal con **permisos elevados**, tras aceptar el aviso del UAC. Es la que se necesita para administrar usuarios, discos o servicios (tema de CMD y PowerShell). |
| **Administrador de tareas** | Muestra los procesos en ejecución, el uso de procesador, memoria, disco y red, los programas de inicio y los servicios. Permite **finalizar** una aplicación que no responde. Atajo: `Ctrl + Mayús + Esc`. |
| **Configuración** | Abre la aplicación **Configuración** (`Win + I`), explicada en el apartado siguiente. |
| **Explorador de archivos** | Abre el Explorador (`Win + E`) para trabajar con carpetas y archivos. |
| **Buscar** | Abre el cuadro de búsqueda de Windows para localizar aplicaciones, archivos y ajustes. |
| **Ejecutar** | Abre el cuadro de `Win + R`, donde se escribe el nombre de un programa, una carpeta o una consola `.msc` para abrirlos directamente. |
| **Apagar o cerrar sesión** | Submenú con **Cerrar sesión** (cierra la cuenta, pero deja el equipo encendido), **Suspender**, **Hibernar** (guarda el estado en disco y apaga), **Apagar** y **Reiniciar**. |
| **Escritorio** | Minimiza todas las ventanas y muestra el escritorio (`Win + D`). Pulsándolo otra vez se restauran. |

> **Nota:** Las entradas **Administrador de dispositivos**, **Administración de discos**, **Administración de equipos** y **Visor de eventos** son accesos directos a consolas `.msc`, que también se abren desde **Ejecutar** (apartado 2). En un equipo con Windows 10 el menú es muy parecido; cambia sobre todo que antes incluía **Windows PowerShell** en lugar de **Terminal**.

### 1.2. Barra de tareas y área de notificación

La **barra de tareas** muestra el botón Inicio, la búsqueda, la **Vista de tareas**, los programas fijados y los abiertos (con una barra bajo el icono). Un clic derecho sobre un programa permite **fijarlo** o cerrarlo, y con la rueda o `Win + número` se abre el programa que ocupa esa posición.

A la derecha, el **área de notificación** reúne la hora, la red, el sonido y los iconos de programas en segundo plano. Al pulsar el grupo de red, volumen y batería se abre la **Configuración rápida** (wifi, modo avión, brillo, ahorro de batería). Al pulsar la fecha se abren el **calendario** y las **notificaciones**.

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
| **Consolas `.msc`** | `Win + R` | Herramientas de administración, explicadas a continuación. |

### Consolas `.msc`

Un archivo `.msc` es una **consola de administración** (*Microsoft Management Console*): una ventana con un árbol de herramientas a la izquierda y los detalles a la derecha. Cada una se abre escribiendo su nombre en **Ejecutar** (`Win + R`) o en una terminal. Las más importantes:

| Consola | Para qué sirve |
|---|---|
| `compmgmt.msc` | **Administración de equipos**: reúne varias de las consolas siguientes en un solo árbol (eventos, carpetas compartidas, usuarios y grupos, dispositivos, discos y servicios). |
| `diskmgmt.msc` | **Administración de discos**: ver y gestionar discos, particiones y volúmenes. |
| `devmgmt.msc` | **Administrador de dispositivos**: controladores y estado del hardware. |
| `lusrmgr.msc` | **Usuarios y grupos locales**: crear usuarios, cambiar contraseñas y gestionar grupos. No existe en Windows 11 Home. |
| `gpedit.msc` | **Directivas de grupo locales**: cientos de ajustes del sistema (actualizaciones, búsqueda, restricciones, contraseñas). No existe en Home. |
| `secpol.msc` | **Directiva de seguridad local**: políticas de contraseñas, bloqueo de cuentas, derechos de usuario y auditoría. Es una parte de `gpedit.msc` con los ajustes de seguridad. No existe en Home. |
| `services.msc` | **Servicios**: programas en segundo plano. Permite iniciarlos, detenerlos y elegir su tipo de inicio (automático, manual o deshabilitado). |
| `eventvwr.msc` | **Visor de eventos**: registros de errores y sucesos de Windows y de las aplicaciones. |
| `taskschd.msc` | **Programador de tareas**: ejecuta programas o scripts a una hora o ante un suceso. |
| `wf.msc` | **Firewall de Windows Defender con seguridad avanzada**: reglas de entrada y salida y perfiles de red. |
| `fsmgmt.msc` | **Carpetas compartidas**: recursos que el equipo comparte en la red, sesiones abiertas y archivos en uso. |
| `perfmon.msc` | **Monitor de rendimiento**: contadores de procesador, memoria, disco y red, para medir y diagnosticar. |
| `tpm.msc` | **Administración del TPM**: estado del chip de seguridad del equipo. |
| `certmgr.msc` | **Certificados** del usuario actual (por ejemplo, el certificado de cifrado EFS). |

Algunas herramientas clásicas no son `.msc` pero se abren igual:

| Programa | Para qué sirve |
|---|---|
| `control` | Panel de control clásico. |
| `ncpa.cpl` | Conexiones de red (adaptadores). |
| `sysdm.cpl` | Propiedades del sistema (nombre del equipo, rendimiento, variables de entorno). |
| `firewall.cpl` | Firewall de Windows Defender, versión sencilla. |
| `taskmgr` | Administrador de tareas. |
| `regedit` | Editor del registro de Windows. |
| `msinfo32` | Información detallada del sistema. |
| `winver` | Versión y compilación de Windows. |

> **Nota:** Casi todas necesitan **permisos de administrador** para modificar algo. Si el sistema lo pide, acepta el aviso del **UAC**.

> **Recuerda:** Si no encuentras un ajuste en Configuración, búscalo en el **Panel de control** o en una consola `.msc`. Y al revés.

---

## 3. El Explorador de archivos

El **Explorador de archivos** (`Win + E`) es la herramienta de Windows para navegar por discos, carpetas y archivos.

### 3.1. Partes de la ventana

| Parte | Descripción |
|---|---|
| **Barra de direcciones** | Ruta actual. Se puede escribir o pegar una ruta (`C:\Users`, o una ruta UNC `\\servidor\recurso`). |
| **Panel de navegación** | Árbol de la izquierda: **Inicio**, **Galería**, OneDrive, **Este equipo** y la red. |
| **Barra de comandos** | Botones **Nuevo**, **Cortar**, **Copiar**, **Pegar**, **Cambiar nombre**, **Eliminar**, **Ordenar** y **Ver**. |
| **Panel de contenido** | Los archivos y carpetas de la ubicación actual. |
| **Panel de detalles o de vista previa** | Información o vista previa del elemento seleccionado (`Alt + P`). |

**Este equipo** muestra los discos y las unidades de red con su espacio libre; es la vista que más se usa para comprobar particiones. El Explorador admite **pestañas** (`Ctrl + T`, `Ctrl + W`).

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

> **Cómo obtenerla:** en el Explorador, **Ver > Mostrar** (o **... > Opciones > pestaña Ver**).
>
> **Debe verse:** las casillas de extensiones y elementos ocultos marcadas.

### 3.3. Búsqueda y compresión

El cuadro de búsqueda de la esquina busca en la carpeta actual y sus subcarpetas. Admite filtros como `tipo:imagen`, `tamaño:>10MB`, `modificado:ayer` y `nombre:informe`.

Windows incluye compresión **ZIP** de serie: clic derecho sobre un archivo o carpeta, **Comprimir en archivo ZIP**.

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

> **Cómo obtenerla:** en el Explorador, entra en `C:\Users` y abre la carpeta de tu usuario. Activa **Elementos ocultos**.
>
> **Debe verse:** las carpetas del perfil, incluida `AppData` atenuada por estar oculta.

### 4.3. Variables de entorno

Una **variable de entorno** es un nombre al que Windows asocia un valor, normalmente una ruta o un dato del sistema. Los programas, los scripts y el propio sistema las consultan en lugar de escribir rutas fijas: así `%USERPROFILE%` vale `C:\Users\admin` para el usuario `admin` y `C:\Users\ana` para `ana`, y un mismo script funciona en cualquier equipo. Se escriben entre porcentajes en CMD (`%USERPROFILE%`) y con `$env:` en PowerShell (`$env:USERPROFILE`).

#### Variables de sistema y de usuario

Hay dos ámbitos, que se editan en **Propiedades del sistema > Opciones avanzadas > Variables de entorno** (`sysdm.cpl`, o buscando *Editar las variables de entorno del sistema*):

| | Variables de usuario | Variables de sistema |
|---|---|---|
| **A quién afectan** | Solo al usuario que las define. | A **todos** los usuarios del equipo y a los servicios. |
| **Dónde se guardan** | `HKEY_CURRENT_USER\Environment` (registro). | `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Environment` (registro). |
| **Quién puede cambiarlas** | El propio usuario. | Solo un **administrador**. |
| **Ejemplos** | `TEMP`, `TMP`, `OneDrive` y el `Path` personal. | `ComSpec`, `windir`, `NUMBER_OF_PROCESSORS` y el `Path` del sistema. |

Cuando el mismo nombre existe en los dos ámbitos, prevalece el valor de **usuario**. La excepción es `Path`, cuyos dos valores se **unen**: primero el del sistema y después el del usuario.

> **Nota:** Los cambios no llegan a las consolas que ya estaban abiertas: hay que **cerrarlas y abrir una nueva** (o iniciar sesión de nuevo) para ver el valor actualizado.

#### Principales variables

| Variable | Valor típico | Para qué sirve |
|---|---|---|
| `%USERPROFILE%` | `C:\Users\admin` | Carpeta del perfil del usuario actual. |
| `%APPDATA%` | `C:\Users\admin\AppData\Roaming` | Datos de las aplicaciones que acompañan al usuario. |
| `%LOCALAPPDATA%` | `C:\Users\admin\AppData\Local` | Datos de las aplicaciones solo de este equipo. |
| `%TEMP%` y `%TMP%` | `C:\Users\admin\AppData\Local\Temp` | Carpeta temporal del usuario. |
| `%COMPUTERNAME%` | `WIN11-PRO-01` | Nombre del equipo. |
| `%USERNAME%` | `admin` | Nombre del usuario que ha iniciado sesión. |
| `%SystemRoot%` y `%windir%` | `C:\Windows` | Carpeta donde está instalado Windows. |
| `%SystemDrive%` | `C:` | Unidad donde está instalado Windows. |
| `%ProgramFiles%` | `C:\Program Files` | Programas de 64 bits. |
| `%ProgramFiles(x86)%` | `C:\Program Files (x86)` | Programas de 32 bits. |
| `%ProgramData%` | `C:\ProgramData` | Datos de programas compartidos por todos los usuarios. |
| `%HOMEDRIVE%` y `%HOMEPATH%` | `C:` y `\Users\admin` | Unidad y ruta del perfil, por separado. |
| `%ComSpec%` | `C:\Windows\System32\cmd.exe` | Intérprete de comandos que usa el sistema. |
| `%PATHEXT%` | `.COM;.EXE;.BAT;.CMD;...` | Extensiones que Windows trata como ejecutables. |
| `%Path%` | Lista de carpetas. | Dónde buscar los programas (ver más abajo). |

Para ver todas las variables definidas, y para consultar una concreta y la ruta real de **Documentos**:

```powershell
Get-ChildItem Env:
$env:USERPROFILE
[Environment]::GetFolderPath("MyDocuments")
```

La última orden devuelve la ruta real de **Documentos** aunque el usuario la haya movido (por ejemplo, a OneDrive).

#### La variable PATH

`Path` es la variable más importante. Contiene una **lista de carpetas separadas por punto y coma** (`;`). Cuando se escribe un nombre en la consola, por ejemplo `ping` o `notepad`, Windows lo busca primero en la **carpeta actual** y después en cada carpeta de `Path`, **de izquierda a derecha**. Se ejecuta la primera coincidencia que encuentra.

```powershell
$env:Path -split ";"
Get-Command ping | Select-Object Source
```

La primera orden muestra una carpeta por línea. La segunda indica en qué carpeta de `Path` se encontró `ping` (normalmente `C:\Windows\System32`).

Su importancia es doble:

- **Comodidad:** sin `Path` habría que escribir la ruta completa, como `C:\Windows\System32\ping.exe`. Al instalar programas como Git o Python se añade su carpeta a `Path` para poder lanzarlos desde cualquier lugar.
- **Seguridad:** el orden importa. Si alguien coloca un programa con el mismo nombre en una carpeta que aparezca **antes**, se ejecutaría ese en lugar del legítimo. Por eso no se añaden a `Path` carpetas que cualquier usuario pueda modificar.

Para añadir una carpeta a `Path` desde la interfaz, se abre **Variables de entorno**, se selecciona `Path` (de usuario o de sistema) y se pulsa **Editar > Nuevo**. También se puede hacer por comandos:

```powershell
$usuario = [Environment]::GetEnvironmentVariable("Path", "User")
[Environment]::SetEnvironmentVariable("Path", "$usuario;C:\Herramientas", "User")
```

La primera línea lee solo el `Path` del **usuario** (no el combinado con el del sistema, para no duplicarlo). El tercer argumento, `"User"`, guarda el cambio solo para el usuario actual; con `"Machine"` se aplicaría a todo el sistema y haría falta ser administrador. Un cambio con `$env:Path = ...` sin esa orden dura solo mientras la ventana está abierta.

> **Advertencia:** Un error al editar `Path` puede dejar de funcionar programas y comandos. **Añade** carpetas al final, **no borres** las entradas existentes y anota el valor original antes de modificarlo.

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