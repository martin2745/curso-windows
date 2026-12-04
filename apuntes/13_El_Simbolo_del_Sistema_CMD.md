# El Símbolo del sistema (CMD)

## Índice

1. [Qué es CMD y por qué estudiarlo](#1-qué-es-cmd-y-por-qué-estudiarlo)
2. [Abrir la consola](#2-abrir-la-consola)
   - [Formas de abrir CMD](#21-formas-de-abrir-cmd)
   - [Windows Terminal](#22-windows-terminal)
   - [Elevar la consola](#23-elevar-la-consola)
3. [Conceptos básicos](#3-conceptos-básicos)
   - [El prompt y la unidad actual](#31-el-prompt-y-la-unidad-actual)
   - [Rutas absolutas y relativas](#32-rutas-absolutas-y-relativas)
   - [Comodines y comillas](#33-comodines-y-comillas)
   - [Obtener ayuda](#34-obtener-ayuda)
   - [Atajos de teclado](#35-atajos-de-teclado)
4. [Navegación y archivos](#4-navegación-y-archivos)
   - [Moverse y listar](#41-moverse-y-listar)
   - [Crear, copiar, mover y borrar](#42-crear-copiar-mover-y-borrar)
   - [Ver el contenido de un archivo](#43-ver-el-contenido-de-un-archivo)
   - [Atributos](#44-atributos)
   - [Copias robustas con robocopy](#45-copias-robustas-con-robocopy)
5. [Redirecciones y tuberías](#5-redirecciones-y-tuberías)
6. [Variables de entorno](#6-variables-de-entorno)
7. [Información y gestión del sistema](#7-información-y-gestión-del-sistema)
8. [Procesos y servicios](#8-procesos-y-servicios)
9. [Red desde la consola](#9-red-desde-la-consola)
10. [Disco y sistema de archivos](#10-disco-y-sistema-de-archivos)
11. [Códigos de salida y operadores](#11-códigos-de-salida-y-operadores)
12. [Lectura de archivos por lotes (.bat)](#12-lectura-de-archivos-por-lotes-bat)
13. [CMD frente a PowerShell y Linux](#13-cmd-frente-a-powershell-y-linux)
14. [Resumen de comandos](#14-resumen-de-comandos)

---

## 1. Qué es CMD y por qué estudiarlo

El **Símbolo del sistema** (`cmd.exe`) es el intérprete de comandos clásico de Windows. Hereda la sintaxis de MS-DOS y existe desde los primeros tiempos de Windows NT. Aunque Microsoft recomienda **PowerShell** para administrar, CMD sigue siendo relevante por varios motivos:

| Motivo | Detalle |
|---|---|
| **Está en todas partes** | Funciona en cualquier Windows, incluido el entorno de recuperación (WinRE) y el instalador (`Shift + F10`, tema 4 y 5). |
| **Herramientas heredadas** | Muchos comandos (`ipconfig`, `net`, `ping`, `netstat`, `sfc`, `diskpart`, `robocopy`) son programas `.exe` que se usan igual desde PowerShell. |
| **Documentación y scripts antiguos** | Buena parte de los manuales y de los archivos `.bat` que se encuentran usan sintaxis CMD. |
| **Rapidez** | Para tareas sencillas (`ipconfig`, `dir`) es tan rápido como cualquier otra herramienta. |

> **Importante:** Este curso **no desarrolla archivos por lotes** (`.bat`). Los guiones se escriben en PowerShell (temas 15 a 17). En este tema se aprende CMD para **usar** la consola, **reconocer** su sintaxis y **leer** guiones heredados (apartado 12).

> **Nota:** Distingue dos cosas: los **comandos internos** (como `dir`, `cd`, `copy`, que son parte de `cmd.exe` y solo existen dentro de CMD) y los **comandos externos** (como `ipconfig`, `ping`, `robocopy`, que son ejecutables independientes en `C:\Windows\System32` y se pueden lanzar desde cualquier consola, también PowerShell).

---

## 2. Abrir la consola

### 2.1. Formas de abrir CMD

| Forma | Cómo |
|---|---|
| Menú Inicio | Pulsa `Win`, escribe `cmd` y pulsa Intro. |
| Ejecutar | `Win + R`, escribe `cmd` y pulsa Intro. |
| Menú de acceso rápido | `Win + X`, luego **Terminal** (en Windows 11 abre PowerShell por defecto). |
| Desde el Explorador | En la barra de direcciones de una carpeta, escribe `cmd` y pulsa Intro: abre CMD **ya situado en esa carpeta**. |
| Administrador de tareas | **Archivo > Ejecutar nueva tarea**, escribe `cmd`. |

> **Captura 13-01** · `imagenes/capturas/tema13/13-01_cmd_abierto.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `cmd` y pulsa Intro.
>
> **Debe verse:** la ventana negra con el aviso de versión (`Microsoft Windows [Versión 10.0.26100...]`) y el prompt `C:\Users\admin>`.

Para cerrar la consola se escribe `exit`.

### 2.2. Windows Terminal

En Windows 11, **Windows Terminal** es la aplicación que aloja las consolas. Admite **pestañas** con perfiles distintos (PowerShell, Símbolo del sistema, Azure Cloud Shell, WSL) y paneles divididos. Se abre con `Win + X` > **Terminal**, o escribiendo `wt` en Ejecutar.

| Atajo | Acción |
|---|---|
| `Ctrl + Shift + T` | Nueva pestaña. |
| `Ctrl + Shift + 1`, `2`, `3` | Nueva pestaña con el perfil 1, 2 o 3 (por defecto: PowerShell, Símbolo del sistema…). |
| `Alt + Shift + +` | Dividir el panel en vertical. |
| `Alt + Shift + -` | Dividir el panel en horizontal. |
| `Ctrl + Shift + P` | Paleta de comandos. |

> **Captura 13-02** · `imagenes/capturas/tema13/13-02_windows_terminal.png`
>
> **Cómo obtenerla:** abre **Terminal** (`Win + X`, `I`) y pulsa el botón `v` de la barra de pestañas para desplegar los perfiles.
>
> **Debe verse:** el menú con **Windows PowerShell**, **Símbolo del sistema** y, si está instalada, **Azure Cloud Shell** o una distribución de Linux.

### 2.3. Elevar la consola

Muchos comandos (`sfc`, `diskpart`, `net user ... /add`) exigen una consola **con privilegios de administrador** (tema 8, apartado 7). Si no se tiene, el mensaje habitual es **Acceso denegado** o *Se requieren privilegios elevados*.

Formas de abrirla elevada:

- Pulsa `Win`, escribe `cmd` y pulsa `Ctrl + Shift + Intro`.
- Clic derecho sobre **Símbolo del sistema** > **Ejecutar como administrador**.
- `Win + X` y luego `A` (Terminal como administrador).

> **Recuerda:** Una consola elevada lo indica en el título: **Administrador: Símbolo del sistema**. Es la forma rápida de comprobarlo.

---

## 3. Conceptos básicos

### 3.1. El prompt y la unidad actual

El **prompt** `C:\Users\admin>` indica la **unidad** (`C:`), la **carpeta actual** (`\Users\admin`) y que CMD espera una orden. En Windows existe una carpeta actual **por cada unidad**, y para cambiar de unidad basta escribir su letra:

```cmd
D:
C:
```

> **Importante:** `cd D:\Datos` no cambia a la unidad `D:`: cambia la carpeta actual de `D:`, pero se sigue en `C:`. Para cambiar de unidad **y** de carpeta a la vez se usa `cd /d D:\Datos`.

### 3.2. Rutas absolutas y relativas

| Tipo | Ejemplo | Significado |
|---|---|---|
| **Absoluta** | `C:\Users\admin\Documentos` | Empieza por la unidad: vale desde cualquier sitio. |
| **Relativa** | `Documentos\informe.txt` | Parte de la carpeta actual. |
| **Punto** | `.` | La carpeta actual. |
| **Dos puntos** | `..` | La carpeta superior. |
| **Raíz** | `\` | La raíz de la unidad actual. |
| **UNC** | `\\SERVIDOR\Datos` | Recurso de red (tema 9). |

### 3.3. Comodines y comillas

Los **comodines** sustituyen caracteres en un nombre: `*` representa cualquier número de caracteres y `?` uno solo. `dir *.txt` lista todos los `.txt` y `del informe?.doc` borra `informe1.doc`, `informe2.doc`…

Las rutas con **espacios** deben ir **entre comillas dobles**:

```cmd
cd "C:\Program Files"
```

### 3.4. Obtener ayuda

```cmd
help
help dir
dir /?
```

| Comando | Descripción |
|---|---|
| `help` | Lista los comandos internos de CMD. |
| `help comando` o `comando /?` | Muestra la sintaxis y las opciones de un comando. |

> **Nota:** En CMD las opciones se escriben con **barra** (`/s`, `/a`), a diferencia de Linux, que usa guion (`-r`, `-a`). Los nombres de comando **no distinguen** mayúsculas de minúsculas, ni tampoco los nombres de archivo.

### 3.5. Atajos de teclado

| Atajo | Acción |
|---|---|
| `Flecha arriba` / `abajo` | Recorre el historial de comandos. |
| `F7` | Muestra una lista con el historial para elegir. |
| `Tab` | Autocompleta nombres de archivos y carpetas. |
| `Esc` | Borra la línea actual. |
| `Ctrl + C` | Interrumpe el comando en ejecución. |
| `Ctrl + Inicio` / `Ctrl + Fin` | Salta al principio o al final del texto. |
| `Ctrl + V` / `Ctrl + Shift + V` | Pega (en Windows Terminal y la consola moderna). |
| `cls` | Limpia la pantalla. |

---

## 4. Navegación y archivos

### 4.1. Moverse y listar

```cmd
cd
cd C:\Windows
cd ..
cd \
dir
dir /a
dir /s *.log
dir /o:-s
tree /f C:\Users\Public
```

| Comando | Descripción |
|---|---|
| `cd` (sin argumentos) | Muestra la carpeta actual. |
| `cd ruta` | Cambia de carpeta. |
| `cd ..` / `cd \` | Sube un nivel / va a la raíz. |
| `dir` | Lista el contenido de la carpeta. |
| `dir /a` | Incluye archivos ocultos y de sistema. |
| `dir /s` | Busca también en las subcarpetas. |
| `dir /b` | Formato corto: solo nombres. |
| `dir /o:n`, `/o:s`, `/o:d` | Ordena por nombre, tamaño o fecha (con `-` delante, al revés). |
| `dir /q` | Muestra el propietario de cada elemento. |
| `tree /f` | Muestra el árbol de carpetas, con archivos. |

> **Captura 13-03** · `imagenes/capturas/tema13/13-03_dir_tree.png`
>
> **Cómo obtenerla:** en CMD, ejecuta `cd C:\Windows` y después `dir /a /o:-s` y `tree /f C:\Users\Public`.
>
> **Debe verse:** el listado ordenado por tamaño, con `<DIR>` en las carpetas, la fecha y hora, y el árbol de carpetas con sus ramas.

### 4.2. Crear, copiar, mover y borrar

```cmd
mkdir C:\Prueba\Docs
cd C:\Prueba
echo hola > hola.txt
copy hola.txt Docs\
xcopy Docs Docs2 /e /i
ren hola.txt saludo.txt
move saludo.txt Docs2\
del /p Docs\hola.txt
rmdir /s /q Docs2
```

| Comando | Descripción |
|---|---|
| `mkdir` / `md` | Crea carpetas (y las intermedias si no existen). |
| `copy origen destino` | Copia archivos. |
| `xcopy origen destino /e /i` | Copia carpetas con subcarpetas (`/e`) y trata el destino como carpeta (`/i`). Es un comando antiguo; para copias serias usa `robocopy`. |
| `ren` / `rename` | Renombra un archivo o carpeta (no mueve). |
| `move` | Mueve (o renombra) archivos y carpetas. |
| `del` / `erase` | Borra archivos. `/p` pide confirmación; `/f` fuerza el borrado de solo lectura; `/s` incluye subcarpetas; `/q` sin preguntar. |
| `rmdir` / `rd` | Borra una carpeta **vacía**. Con `/s` borra también el contenido; `/q` sin preguntar. |

> **Advertencia:** En CMD **no hay papelera**: `del` y `rmdir /s` eliminan de forma definitiva. Comprueba la ruta antes de ejecutarlos, sobre todo con `*` y con `/s /q`.

### 4.3. Ver el contenido de un archivo

```cmd
type hola.txt
more < hola.txt
find "error" log.txt
findstr /i /n "fallo" log.txt
```

| Comando | Descripción |
|---|---|
| `type` | Muestra el contenido de un archivo de texto. |
| `more` | Muestra una página cada vez (barra espaciadora para avanzar). |
| `find "texto" archivo` | Busca una cadena en un archivo. |
| `findstr` | Búsqueda más potente (expresiones regulares básicas). `/i` ignora mayúsculas, `/n` muestra el número de línea, `/s` recorre subcarpetas, `/r` usa expresiones regulares. |

### 4.4. Atributos

```cmd
attrib
attrib +h +r secreto.txt
attrib -h -r secreto.txt
```

| Atributo | Significado |
|:-:|---|
| `R` | Solo lectura. |
| `H` | Oculto. |
| `S` | De sistema. |
| `A` | Listo para archivar (modificado desde la última copia). |

### 4.5. Copias robustas con robocopy

`robocopy` (*Robust File Copy*) es la herramienta recomendada para copiar carpetas. Reanuda copias interrumpidas, conserva permisos y fechas, y copia solo lo que ha cambiado.

```cmd
robocopy C:\Datos D:\Copia /e
robocopy C:\Datos D:\Copia /mir /copyall /r:2 /w:5 /log:C:\copia.log
```

| Opción | Descripción |
|---|---|
| `/e` | Copia subcarpetas, incluidas las vacías. |
| `/mir` | **Espeja** el origen: copia lo nuevo y **borra del destino** lo que ya no existe en el origen. |
| `/copyall` | Copia datos, atributos, fechas, **permisos NTFS** (`/sec`), propietario y auditoría. |
| `/r:N` y `/w:N` | Reintentos y segundos de espera ante un error (por defecto, un millón de reintentos: conviene limitarlo). |
| `/log:archivo` | Guarda el resultado en un archivo. |
| `/xd` y `/xf` | Excluye carpetas o archivos. |
| `/mt:N` | Copia con N hilos en paralelo. |
| `/l` | **Simula** sin copiar nada. Úsalo siempre antes de un `/mir`. |

> **Advertencia:** `/mir` **elimina** del destino lo que no está en el origen. Si intercambias origen y destino por error, borras los datos buenos. Ejecuta antes con `/l`.

> **Nota:** `robocopy` devuelve códigos de salida del 0 al 16 donde **los valores menores de 8 son éxito** (0 nada que copiar, 1 se copió algo...). No se interpreta como la mayoría de comandos (apartado 11).

---

## 5. Redirecciones y tuberías

Todo programa tiene tres flujos: **entrada estándar** (`stdin`, número 0), **salida estándar** (`stdout`, 1) y **salida de errores** (`stderr`, 2). Las redirecciones cambian su destino.

| Operador | Efecto | Ejemplo |
|:-:|---|---|
| `>` | Envía la salida a un archivo (**sobrescribe**). | `dir > lista.txt` |
| `>>` | Añade la salida al final del archivo. | `echo fin >> lista.txt` |
| `<` | Lee la entrada desde un archivo. | `sort < lista.txt` |
| `2>` | Redirige solo los **errores**. | `dir Z:\ 2> errores.txt` |
| `2>&1` | Envía los errores al mismo sitio que la salida. | `dir Z:\ > todo.txt 2>&1` |
| `> nul` | Descarta la salida. | `ping 8.8.8.8 > nul` |
| `\|` | **Tubería**: la salida de un comando es la entrada del siguiente. | `dir \| find ".txt"` |

```cmd
ipconfig /all > C:\red.txt
type C:\red.txt | find "DNS"
tasklist | findstr /i "chrome"
dir C:\Windows /b | sort | more
```

> **Importante:** En CMD las tuberías transmiten **texto**. En PowerShell transmiten **objetos** (tema 14), y eso es lo que las hace mucho más potentes.

> **Recuerda:** Es el mismo mecanismo que en Linux (`>`, `>>`, `2>`, `|`). `nul` es el equivalente de `/dev/null`.

> **Captura 13-04** · `imagenes/capturas/tema13/13-04_redireccion.png`
>
> **Cómo obtenerla:** en CMD, ejecuta `ipconfig /all > C:\red.txt` y después `type C:\red.txt | find "DNS"`.
>
> **Debe verse:** solo las líneas del adaptador que contienen `DNS`, sin el resto de la salida.

---

## 6. Variables de entorno

Las **variables de entorno** guardan información del sistema y de la sesión. En CMD se escriben entre `%`:

```cmd
echo %USERNAME%
echo %COMPUTERNAME%
echo %USERPROFILE%
echo %PATH%
set
set MIVAR=hola
echo %MIVAR%
```

| Variable | Contenido |
|---|---|
| `%USERNAME%` | Nombre del usuario. |
| `%COMPUTERNAME%` | Nombre del equipo. |
| `%USERPROFILE%` | Carpeta del perfil (`C:\Users\admin`). |
| `%APPDATA%` | `C:\Users\admin\AppData\Roaming`. |
| `%LOCALAPPDATA%` | `C:\Users\admin\AppData\Local`. |
| `%TEMP%` | Carpeta temporal del usuario. |
| `%SYSTEMROOT%` / `%WINDIR%` | `C:\Windows`. |
| `%PROGRAMFILES%` | `C:\Program Files`. |
| `%PATH%` | Lista de carpetas donde se buscan los ejecutables. |
| `%DATE%` y `%TIME%` | Fecha y hora actuales. |
| `%ERRORLEVEL%` | Código de salida del último comando (apartado 11). |

`set` sin argumentos lista todas las variables. `set MIVAR=hola` crea una variable **solo para esa ventana**. Para hacerla **permanente** se usa `setx`:

```cmd
setx MIVAR "hola"
setx PATH "%PATH%;C:\Herramientas"
```

> **Advertencia:** `setx PATH "%PATH%;..."` guarda la variable `PATH` **combinada** del sistema y del usuario en la del usuario, y trunca a 1024 caracteres en versiones antiguas. Para modificar el `PATH` con seguridad, usa **Variables de entorno** del sistema (`sysdm.cpl` > **Opciones avanzadas** > **Variables de entorno**) o PowerShell.

> **Captura 13-05** · `imagenes/capturas/tema13/13-05_variables_entorno.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `sysdm.cpl`, abre **Opciones avanzadas** y pulsa **Variables de entorno**.
>
> **Debe verse:** las dos listas: **Variables de usuario** y **Variables del sistema**, con `Path`, `TEMP` y `USERNAME`.

---

## 7. Información y gestión del sistema

```cmd
ver
hostname
whoami
systeminfo
date /t
time /t
```

| Comando | Descripción |
|---|---|
| `ver` | Versión de Windows. |
| `hostname` | Nombre del equipo. |
| `whoami` | Usuario actual (tema 8). |
| `systeminfo` | Información detallada: sistema operativo, versión, memoria, hotfixes y adaptadores de red. |
| `date /t` y `time /t` | Fecha y hora sin pedir cambiarlas. |

> **Captura 13-06** · `imagenes/capturas/tema13/13-06_systeminfo.png`
>
> **Cómo obtenerla:** en CMD, ejecuta `systeminfo`.
>
> **Debe verse:** **Nombre de host**, **Nombre del sistema operativo** (Microsoft Windows 11 Pro), **Versión**, **Fabricante del sistema**, **Memoria física total** y la lista de revisiones instaladas.

Otras herramientas de información útiles:

| Comando | Para qué |
|---|---|
| `driverquery` | Lista los controladores instalados. |
| `wmic` | Consulta de WMI. **Obsoleto**: está retirado en Windows 11 24H2; usa `Get-CimInstance` en PowerShell. |
| `gpresult /r` | Directivas de grupo aplicadas. |
| `msinfo32` | Abre la ventana de información del sistema (tema 12). |
| `shutdown /s /t 0` | Apaga el equipo ahora. `/r` reinicia, `/l` cierra sesión, `/a` cancela un apagado programado. |

```cmd
shutdown /r /t 60 /c "Reinicio por mantenimiento"
shutdown /a
```

El primer comando reinicia en 60 segundos con un mensaje y el segundo cancela el reinicio.

---

## 8. Procesos y servicios

```cmd
tasklist
tasklist /fi "imagename eq notepad.exe"
taskkill /im notepad.exe
taskkill /pid 1234 /f
sc query
sc query wuauserv
net start
net stop spooler
net start spooler
```

| Comando | Descripción |
|---|---|
| `tasklist` | Lista los procesos con su PID y memoria. `/fi` filtra; `/svc` muestra los servicios de cada proceso. |
| `taskkill /im nombre` | Cierra los procesos con ese nombre. |
| `taskkill /pid N` | Cierra el proceso con ese PID. `/f` lo **fuerza**; `/t` incluye sus procesos hijos. |
| `sc query` | Estado de los servicios (`sc query nombre` para uno). |
| `sc config nombre start= auto` | Cambia el tipo de inicio. Atención: hay un **espacio después del `=`**. |
| `net start` / `net stop` | Inicia o detiene un servicio por su nombre. |

> **Importante:** `taskkill /f` cierra el proceso **sin dejarle guardar** nada. Primero se prueba sin `/f`.

> **Captura 13-07** · `imagenes/capturas/tema13/13-07_tasklist_taskkill.png`
>
> **Cómo obtenerla:** ejecuta `notepad`, y desde CMD `tasklist /fi "imagename eq notepad.exe"` y después `taskkill /im notepad.exe`.
>
> **Debe verse:** el proceso `notepad.exe` con su PID, y el mensaje **Correcto: se envió una señal de terminación**.

> **Nota:** Los servicios se explican en el tema 12. Allí se usan `Get-Service`, `Start-Service` y `Stop-Service`, que son los equivalentes en PowerShell.

---

## 9. Red desde la consola

```cmd
ipconfig
ipconfig /all
ipconfig /flushdns
ipconfig /release
ipconfig /renew
ping -n 4 192.168.56.10
tracert 8.8.8.8
nslookup www.iesmontedavila.es
netstat -ano
netstat -ano | findstr :445
arp -a
route print
getmac
```

| Comando | Descripción |
|---|---|
| `ipconfig` | Direcciones IP, máscara y puerta de enlace. |
| `ipconfig /all` | Detalle completo: MAC, DHCP, DNS. |
| `ipconfig /flushdns` | Vacía la caché DNS. |
| `ipconfig /release` y `/renew` | Libera y renueva la dirección DHCP. |
| `ping -n N destino` | Envía N paquetes (por defecto 4). `-t` sin parar (con `Ctrl + C` para detener). |
| `tracert` | Muestra los saltos hasta el destino. |
| `nslookup` | Consulta DNS. |
| `netstat -ano` | Conexiones y puertos con el **PID** del proceso que los usa. |
| `arp -a` | Tabla de correspondencias IP y MAC. |
| `route print` | Tabla de rutas. |
| `getmac` | Direcciones MAC. |
| `net use` | Unidades de red (tema 9). |

> **Captura 13-08** · `imagenes/capturas/tema13/13-08_ipconfig_netstat.png`
>
> **Cómo obtenerla:** en CMD, ejecuta `ipconfig /all` y `netstat -ano | findstr LISTENING`.
>
> **Debe verse:** el adaptador Ethernet con su IP y su dirección física, y una lista de puertos en escucha con el PID.

> **Recuerda:** Para saber **qué programa** usa un puerto, se localiza el PID con `netstat -ano` y se busca con `tasklist /fi "pid eq NUMERO"`.

En PowerShell hay cmdlets equivalentes (`Get-NetIPAddress`, `Test-NetConnection`, `Get-NetTCPConnection`), pero estas utilidades clásicas siguen siendo las más rápidas para una comprobación puntual.

---

## 10. Disco y sistema de archivos

| Comando | Descripción |
|---|---|
| `chkdsk C:` | Comprueba el sistema de archivos (solo lectura). `/f` corrige errores; si el disco está en uso, programa la comprobación para el próximo reinicio. |
| `sfc /scannow` | Repara archivos de sistema dañados (tema 5). |
| `DISM /Online /Cleanup-Image /RestoreHealth` | Repara la imagen de Windows (tema 5). |
| `diskpart` | Gestor de discos en modo texto (tema 3). |
| `fsutil` | Utilidades avanzadas de NTFS, como `fsutil volume diskfree C:`. |
| `vol` | Etiqueta y número de serie de un volumen. |
| `label` | Cambia la etiqueta de un volumen. |
| `cipher /w:C:\` | Sobrescribe el espacio libre para impedir recuperar archivos borrados. |
| `compact` | Comprime archivos NTFS. |
| `mklink` | Crea **enlaces simbólicos** y *junctions*. |

```cmd
fsutil volume diskfree C:
mklink enlace.txt C:\Datos\original.txt
mklink /d C:\Atajo C:\Datos
```

`mklink` crea un **enlace simbólico** a un archivo; con `/d`, a una carpeta. Hace falta una consola elevada, o activar el **Modo de desarrollador** de Windows.

> **Recuerda:** Es la misma idea que `ln -s` en Linux.

---

## 11. Códigos de salida y operadores

Cada programa devuelve al terminar un **código de salida**: por convención, `0` significa éxito y cualquier otro valor, un error. En CMD se consulta con `%ERRORLEVEL%`:

```cmd
ping -n 1 192.168.56.10 > nul
echo %ERRORLEVEL%
```

Los **operadores** de encadenamiento permiten ejecutar varios comandos en una línea según el resultado:

| Operador | Efecto | Ejemplo |
|:-:|---|---|
| `&` | Ejecuta ambos, siempre. | `echo uno & echo dos` |
| `&&` | Ejecuta el segundo **solo si el primero tuvo éxito**. | `mkdir X && cd X` |
| `\|\|` | Ejecuta el segundo **solo si el primero falló**. | `ping -n 1 srv \|\| echo "Sin respuesta"` |
| `( )` | Agrupa comandos. | `(echo a & echo b) > salida.txt` |

> **Nota:** En Windows PowerShell **5.1** (el que trae Windows 11), `&&` y `||` **no existen**; solo están a partir de PowerShell 7. Ten en cuenta esta diferencia cuando copies comandos entre consolas.

---

## 12. Lectura de archivos por lotes (.bat)

Un **archivo por lotes** (`.bat` o `.cmd`) es un texto con comandos de CMD que se ejecutan en secuencia. Se incluye aquí **solo para saber leerlos**, porque todavía abundan en instaladores, tareas programadas antiguas y manuales. Los guiones del curso se escriben en PowerShell.

Un ejemplo sencillo, `copia.bat`:

```bat
@echo off
rem Copia de seguridad diaria
set ORIGEN=C:\Datos
set DESTINO=D:\Copia
if not exist %DESTINO% mkdir %DESTINO%
robocopy %ORIGEN% %DESTINO% /e /r:2 /w:5
if %ERRORLEVEL% GEQ 8 (
    echo ERROR en la copia
    exit /b 1
)
echo Copia terminada
pause
```

| Elemento | Qué hace |
|---|---|
| `@echo off` | No muestra cada comando antes de ejecutarlo (la `@` evita que se muestre ese mismo). |
| `rem` o `::` | Comentario. |
| `set VAR=valor` | Define una variable; se usa con `%VAR%`. |
| `if not exist ruta` | Condición: comprueba si existe una ruta. |
| `if %ERRORLEVEL% GEQ 8` | Compara el código de salida (`EQU`, `NEQ`, `LSS`, `LEQ`, `GTR`, `GEQ`). |
| `exit /b N` | Termina el guion con el código N. |
| `pause` | Espera a que se pulse una tecla. |
| `%1`, `%2`… | Argumentos con los que se llamó al guion. |
| `goto etiqueta` | Salto a una etiqueta (`:etiqueta`). |
| `for %%f in (*.txt) do ...` | Bucle sobre archivos. |

> **Nota:** CMD tiene limitaciones importantes frente a PowerShell: solo maneja **texto**, la aritmética es muy básica, no hay arrays ni funciones reales, y la gestión de errores es primitiva. Por eso los equivalentes de este guion en PowerShell son mucho más legibles (tema 15).

Para ejecutar un `.bat`: se escribe su nombre en la consola (`copia.bat`) o se hace doble clic. Para **ver su contenido sin ejecutarlo**, se usa `type copia.bat` o **Clic derecho > Editar**.

> **Advertencia:** No ejecutes un `.bat` descargado sin leerlo antes. Es un tipo de archivo muy usado para distribuir software malicioso. Abre siempre el contenido primero.

---

## 13. CMD frente a PowerShell y Linux

| Tarea | CMD | PowerShell | Linux |
|---|---|---|---|
| Listar | `dir` | `Get-ChildItem` (alias `ls`, `dir`) | `ls` |
| Cambiar de carpeta | `cd` | `Set-Location` (alias `cd`) | `cd` |
| Carpeta actual | `cd` | `Get-Location` (alias `pwd`) | `pwd` |
| Crear carpeta | `mkdir` | `New-Item -ItemType Directory` (`mkdir`) | `mkdir` |
| Copiar | `copy` | `Copy-Item` (`cp`) | `cp` |
| Mover | `move` | `Move-Item` (`mv`) | `mv` |
| Borrar | `del` | `Remove-Item` (`rm`) | `rm` |
| Ver archivo | `type` | `Get-Content` (`cat`) | `cat` |
| Buscar texto | `find`, `findstr` | `Select-String` | `grep` |
| Limpiar pantalla | `cls` | `Clear-Host` (`cls`) | `clear` |
| Variables | `%VAR%` | `$env:VAR` | `$VAR` |
| Procesos | `tasklist` | `Get-Process` | `ps` |
| Cerrar proceso | `taskkill` | `Stop-Process` | `kill` |
| Red | `ipconfig` | `Get-NetIPAddress` | `ip a` |
| Quién soy | `whoami` | `whoami` | `whoami` |
| Historial | `F7` | `Get-History` | `history` |

> **Recuerda:** En PowerShell muchos de los comandos de CMD siguen funcionando porque son **alias** de los cmdlets, o porque son programas externos. Sin embargo, `dir /s` **no** funciona igual en PowerShell: `dir` es ahí un alias de `Get-ChildItem` y `/s` se trataría como una ruta. Esa diferencia se explica en el tema 14.

---

## 14. Resumen de comandos

| Tarea | Comando |
|---|---|
| Ver carpeta actual | `cd` |
| Cambiar de unidad y carpeta | `cd /d D:\Datos` |
| Listar con ocultos | `dir /a` |
| Árbol de carpetas | `tree /f` |
| Crear carpeta | `mkdir ruta` |
| Copiar carpetas con permisos | `robocopy origen destino /e /copyall` |
| Simular una copia | `robocopy origen destino /mir /l` |
| Borrar carpeta y contenido | `rmdir /s /q ruta` |
| Ver archivo | `type archivo` |
| Buscar texto | `findstr /i /n "texto" archivo` |
| Guardar la salida | `comando > archivo` |
| Variables | `echo %USERPROFILE%` |
| Variable permanente | `setx VAR valor` |
| Datos del sistema | `systeminfo` |
| Procesos | `tasklist` y `taskkill /im nombre` |
| Servicios | `sc query nombre`, `net start nombre` |
| Configuración IP | `ipconfig /all` |
| Puertos en uso | `netstat -ano` |
| Comprobar disco | `chkdsk C:` |
| Reparar sistema | `sfc /scannow` |
| Enlace simbólico | `mklink /d enlace destino` |
| Código de salida | `echo %ERRORLEVEL%` |
| Apagar o reiniciar | `shutdown /s /t 0`, `shutdown /r /t 0` |
