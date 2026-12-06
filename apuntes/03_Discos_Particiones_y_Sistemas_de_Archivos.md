# Discos, particiones y sistemas de archivos

## Índice

1. [Cómo se organiza un disco](#1-cómo-se-organiza-un-disco)
2. [BIOS y UEFI](#2-bios-y-uefi)
3. [Tablas de particiones: MBR y GPT](#3-tablas-de-particiones-mbr-y-gpt)
   - [MBR](#31-mbr)
   - [GPT](#32-gpt)
   - [Comparativa](#33-comparativa)
   - [Comprobar el estilo de partición y el modo de arranque](#34-comprobar-el-estilo-de-partición-y-el-modo-de-arranque)
4. [Tipos de partición](#4-tipos-de-partición)
5. [Particiones que crea Windows 11](#5-particiones-que-crea-windows-11)
6. [Sistemas de archivos](#6-sistemas-de-archivos)
   - [NTFS](#61-ntfs)
   - [FAT32](#62-fat32)
   - [exFAT](#63-exfat)
   - [ReFS](#64-refs)
   - [Comparativa](#65-comparativa)
7. [Unidades y rutas](#7-unidades-y-rutas)
   - [Letras de unidad](#71-letras-de-unidad)
   - [Rutas absolutas y relativas](#72-rutas-absolutas-y-relativas)
8. [Administración de discos (interfaz gráfica)](#8-administración-de-discos-interfaz-gráfica)
   - [Administración de discos](#81-administración-de-discos)
   - [Configuración > Almacenamiento](#82-configuración--almacenamiento)
9. [diskpart](#9-diskpart)
10. [Gestión de discos con PowerShell](#10-gestión-de-discos-con-powershell)
11. [Comprobación y optimización](#11-comprobación-y-optimización)

---

## 1. Cómo se organiza un disco

Un disco duro o una unidad SSD, tal como sale de fábrica, es solo una sucesión de **sectores** vacíos. Para poder guardar archivos hay que organizarlo en dos niveles:

1. **Particionado:** dividir el disco en zonas independientes llamadas **particiones**, descritas en una **tabla de particiones** que se guarda al principio del disco.
2. **Formato:** crear dentro de cada partición un **sistema de archivos**, que es la estructura que permite guardar, nombrar y encontrar archivos y carpetas.

```mermaid
flowchart TB
    D["Disco físico"] --> T["Tabla de particiones (MBR o GPT)"]
    T --> P1["Partición 1"]
    T --> P2["Partición 2"]
    T --> P3["Partición 3"]
    P1 --> F1["Sistema de archivos: FAT32"]
    P2 --> F2["Sistema de archivos: NTFS"]
    P3 --> F3["Sistema de archivos: NTFS"]
```

A una partición ya formateada y con letra de unidad se la llama **volumen**. En el uso diario se habla de «unidad C:», que es un volumen.

> **Nota:** En Linux, el equivalente de este esquema se describe en el apunte 37 del curso de Linux (`fdisk` y `parted`). Los conceptos son los mismos; cambian las herramientas y los nombres (`/dev/sda1` frente a «Disco 0, Partición 3»).

---

## 2. BIOS y UEFI

Cuando se enciende un equipo, lo primero que se ejecuta es el **firmware** de la placa base, que inicializa el hardware y busca un sistema que arrancar. Hay dos generaciones:

| | BIOS (*Basic Input/Output System*) | UEFI (*Unified Extensible Firmware Interface*) |
|---|---|---|
| Antigüedad | Desde los años 80 | Estándar actual |
| Tabla de particiones | MBR | GPT (también admite MBR en modo de compatibilidad) |
| Arranque | Lee el primer sector del disco (MBR) y ejecuta su código | Lee el archivo `.efi` de la partición de sistema EFI |
| Interfaz | Texto | Gráfica, con ratón |
| Seguridad | Ninguna | **Secure Boot** (solo arranca software firmado) |
| Límite de disco | 2 TiB con MBR | Prácticamente ninguno con GPT |

> **Importante:** **Windows 11 solo arranca en modo UEFI con particionado GPT.** Una instalación en modo BIOS heredado (llamado a veces **CSM** o *Legacy*) no cumple los requisitos. Esto es lo que se activa con la opción **EFI** al crear la máquina virtual (tema 0).

---

## 3. Tablas de particiones: MBR y GPT

### 3.1. MBR

**MBR** (*Master Boot Record*) es el esquema clásico. Ocupa el primer sector (512 bytes) del disco y contiene un pequeño programa de arranque y una tabla con **cuatro entradas** como máximo.

- Máximo de **cuatro particiones primarias**, o tres primarias y una **extendida** que contiene varias **lógicas**. Es decir: primarias + extendida ≤ 4.
- Solo puede haber **una partición extendida** por disco. No guarda datos directamente: se divide en particiones **lógicas**, que no tienen límite de número y sirven para datos o para instalar otros sistemas.
- Los sistemas operativos se instalan en particiones **primarias**, y la **partición activa** es la primaria marcada para arrancar el sistema.
- Direcciona hasta **2 TiB** por disco.
- Un único sector de tabla: si se corrompe, se pierde la información de las particiones.

### 3.2. GPT

**GPT** (*GUID Partition Table*) es el esquema moderno, parte del estándar UEFI.

- Cada partición se identifica con un **GUID** y tiene un tipo (sistema, datos, recuperación).
- Windows admite hasta **128 particiones** por disco.
- Direcciona discos de hasta **9,4 ZB** en teoría, sin límite práctico.
- Guarda una **copia de seguridad** de la tabla al final del disco y usa **sumas de comprobación** (CRC) para detectar corrupción.
- Incluye un **MBR protector** en el primer sector, que impide que herramientas antiguas vean el disco como vacío.
- Ofrece mejor protección frente a los **bootkits** (malware que se instala antes del sistema): la redundancia y la verificación CRC detectan que la tabla ha sido alterada, y la tabla se guarda en **varias zonas** del disco.
- Para **arrancar** desde un disco GPT hace falta firmware **UEFI**. Un disco GPT sí puede usarse como disco secundario de datos en un equipo con BIOS.
- Los sistemas muy antiguos no lo soportan: **Windows XP** no puede arrancar desde GPT.

### 3.3. Comparativa

| Característica | MBR | GPT |
|---|---|---|
| Particiones | 4 primarias (o 3 + extendida) | 128 en Windows |
| Tamaño máximo de disco | 2 TiB | Prácticamente ilimitado |
| Copia de seguridad de la tabla | No | Sí (al final del disco) |
| Detección de errores | No | Sí (CRC) |
| Firmware | BIOS (y UEFI en modo de compatibilidad) | UEFI (y BIOS con limitaciones) |
| Windows 11 | No válido para arrancar | Obligatorio |

### 3.4. Comprobar el estilo de partición y el modo de arranque

Dos comprobaciones: cómo está particionado el disco y en qué modo arrancó el equipo.

**PowerShell.** Hay que abrirlo como administrador (`Win + X`, luego `A`):

```powershell
Get-Disk | Select-Object Number, FriendlyName, PartitionStyle, Size
```

| Campo | Descripción |
|---|---|
| `Number` | Número del disco (0, 1, 2…), el que se usa en `diskpart`. |
| `FriendlyName` | Modelo o nombre del disco. |
| `PartitionStyle` | `GPT`, `MBR` o `RAW` (sin inicializar). |
| `Size` | Tamaño en bytes. |

> **Captura 02-01** · `imagenes/capturas/tema02/02-01_get_disk.png`
>
> **Cómo obtenerla:** abre PowerShell como administrador (`Win + X`, luego `A`, y acepta el aviso de UAC) y ejecuta el comando anterior.
>
> **Debe verse:** una tabla con el disco 0 y `PartitionStyle` igual a `GPT`.

**Modo de arranque.** La herramienta **Información del sistema** indica si el equipo arrancó con UEFI o BIOS.

> **Captura 02-02** · `imagenes/capturas/tema02/02-02_msinfo32_uefi.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `msinfo32` y pulsa Intro. En **Resumen del sistema**, busca las filas **Modo de BIOS** y **Estado de arranque seguro**.
>
> **Debe verse:** **Modo de BIOS: UEFI** y **Estado de arranque seguro: Activado**.

---

## 4. Tipos de partición

Los tipos dependen de la tabla de particiones.

**En MBR:**

| Tipo | Descripción |
|---|---|
| **Primaria** | Puede contener un sistema operativo y arrancar. Máximo cuatro. |
| **Extendida** | Es un contenedor, no se formatea. Solo puede haber una. Dentro se crean las particiones lógicas. |
| **Lógica** | Se crea dentro de la extendida. Sirve para superar el límite de cuatro. No arranca por sí sola. |

**En GPT** ya no hay distinción entre primarias, extendidas y lógicas: todas son particiones iguales, y lo que las diferencia es su **tipo**, un GUID que indica para qué sirven.

| Tipo (GPT) | Para qué sirve |
|---|---|
| **Sistema EFI** (ESP) | Contiene los cargadores de arranque. |
| **Reservada de Microsoft** (MSR) | Espacio reservado que usa Windows internamente. |
| **Datos básicos** | Datos de usuario y la partición del sistema Windows (la unidad `C:`). |
| **Recuperación** | Contiene el entorno de recuperación de Windows (WinRE). |

> **Recuerda:** En el curso de Linux se estudia el mismo reparto con sus propios tipos (por ejemplo, `Linux filesystem` y `swap`). Si se instala Linux en el mismo disco, compartirá la partición EFI.

---

## 5. Particiones que crea Windows 11

Cuando se instala Windows 11 sobre un disco vacío, el instalador crea **cuatro particiones** de forma automática, en este orden:

| Nº | Partición | Tamaño habitual | Sistema de archivos | Contenido |
|:-:|---|---|---|---|
| 1 | **EFI** (Sistema EFI) | 100 MB (en algunos casos, 260 MB) | FAT32 | Cargador de arranque `bootmgfw.efi` y la base de datos BCD. |
| 2 | **MSR** (Reservada de Microsoft) | 16 MB | Ninguno | Espacio reservado para operaciones internas de administración de discos. |
| 3 | **Windows** (`C:`) | El resto del disco | NTFS | El sistema, los programas y los datos de usuario. |
| 4 | **Recuperación** | De 500 MB a 1 GB | NTFS | Entorno de recuperación de Windows (WinRE). |

```mermaid
flowchart LR
    A["1. EFI<br/>100 MB, FAT32"] --> B["2. MSR<br/>16 MB, sin formato"] --> C["3. Windows (C:)<br/>NTFS, el resto"] --> D["4. Recuperación<br/>~1 GB, NTFS"]
```

Cada partición se reconoce por su GUID de tipo:

| Partición | GUID de tipo |
|---|---|
| EFI | `C12A7328-F81F-11D2-BA4B-00A0C93EC93B` |
| MSR | `E3C9E316-0B5C-4DB8-817D-F92DF00215AE` |
| Datos básicos (Windows) | `EBD0A0A2-B9E5-4433-87C0-68B6B72699C7` |
| Recuperación | `DE94BBA4-06D1-4D40-A16A-BFD50179D6AC` |

La lista de particiones del sistema se obtiene con PowerShell (como administrador):

```powershell
Get-Partition -DiskNumber 0 | Select-Object PartitionNumber, Type, Size, DriveLetter
```

> **Captura 02-03** · `imagenes/capturas/tema02/02-03_get_partition.png`
>
> **Cómo obtenerla:** abre PowerShell como administrador y ejecuta el comando anterior.
>
> **Debe verse:** cuatro filas con los tipos `System`, `Reserved`, `Basic` y `Recovery`, y la letra `C` en la partición `Basic`.

> **Nota:** La partición **MSR** no se ve en **Administración de discos** porque Windows la oculta, pero sí aparece en `diskpart` y en `Get-Partition`. Windows no le da letra de unidad ni sistema de archivos.

> **Advertencia:** No elimines las particiones EFI ni de recuperación sin saber lo que haces. Sin la partición EFI, el equipo no arranca; sin la de recuperación, desaparecen las opciones de reparación.

---

## 6. Sistemas de archivos

### 6.1. NTFS

**NTFS** (*New Technology File System*) es el sistema de archivos de Windows desde la familia NT (tema 1), y el único sobre el que se instala Windows 11.

- **Permisos** por usuario y grupo en cada archivo y carpeta (listas de control de acceso), tema 5.
- **Registro por diario** (*journaling*): tras un fallo de corriente, el sistema recupera la coherencia del disco.
- **Cifrado** de archivos (EFS, orden `cipher`) y **compresión** a nivel de sistema de archivos (orden `compact`).
- **Cuotas de disco** por usuario.
- Nombres de archivo de hasta **255 caracteres**.
- Direcciona bloques con **64 bits**, lo que permite volúmenes de hasta 16 EiB en teoría.
- No se recomienda en volúmenes de menos de unos **400 MB**, porque las estructuras propias del sistema ocupan demasiado.
- **Enlaces** simbólicos y duros, y puntos de montaje.
- Archivos de hasta decenas de terabytes de tamaño y volúmenes enormes.

Se han publicado varias versiones: la **1.2** (Windows NT 3.51 y 4.0), la **3.0** (Windows 2000) y la **3.1** (Windows XP, Server 2003 y posteriores, incluido Windows 11).

### 6.2. FAT32

**FAT32** es un sistema muy antiguo y casi universal: lo leen Windows, Linux, macOS, consolas, televisores y cámaras.

- Un archivo no puede superar los **4 GB**.
- Un volumen puede llegar a **2 TB**, pero el formateador gráfico de Windows solo ofrece FAT32 hasta 32 GB.
- No tiene permisos, cifrado ni diario.
- Se usa en la **partición EFI** y en llaveros USB pequeños.

La familia **FAT** (*File Allocation Table*) guarda en una tabla el estado de cada **clúster** (bloque de datos). Según el número de bits de la tabla hay tres variantes:

| Variante | Clústeres direccionables | Tamaño máximo de archivo |
|---|---|---|
| **FAT12** | Hasta 2¹² | 32 MB |
| **FAT16** | Hasta 2¹⁶ | 2 GB |
| **FAT32** | Hasta 2²⁸ | 4 GB |

### 6.3. exFAT

**exFAT** es el sucesor ligero de FAT32, pensado para **unidades extraíbles**.

- Sin el límite de 4 GB por archivo: admite archivos de hasta 2⁶⁴ bytes (16 EiB).
- El tamaño de clúster puede llegar a 2²⁵ bytes (32 MB), y por defecto es de **32 MB** en volúmenes grandes.
- Usa un **mapa de bits de espacio libre** (*free space bitmap*), que acelera la asignación de espacio.
- Admite más de **1000 archivos** en un mismo directorio.
- Tiene soporte para listas de control de acceso, pero **Windows no las implementa**.
- Compatible con Windows, macOS y Linux modernos.
- Sin permisos, sin cifrado nativo y sin diario.
- Es el formato recomendado para USB y tarjetas de memoria grandes que se mueven entre sistemas.

### 6.4. ReFS

**ReFS** (*Resilient File System*) es el sistema de archivos moderno de Microsoft para servidores y almacenamiento grande, con foco en la **integridad de datos**: usa sumas de comprobación y puede reparar datos dañados cuando hay copias redundantes.

- Windows 11 **no puede arrancar** desde ReFS; se usa para datos.
- Apareció con **Windows Server 2012** como evolución de NTFS, con más **escalabilidad** y resistencia a errores. Admite archivos y carpetas de tamaño prácticamente ilimitado.
- Reduce la necesidad de `chkdsk`, porque se repara solo.
- **No admite** funciones de NTFS como la **compresión**, el cifrado **EFS** ni las **cuotas de disco**.
- Los volúmenes ReFS no se leen en versiones antiguas de Windows (por ejemplo, Windows 8).
- Es el sistema de las unidades **Dev Drive**, pensadas para desarrolladores.
- Según la edición (tema 1) puede crearse o solo leerse: Pro for Workstations y Enterprise ofrecen más funciones.

### 6.5. Comparativa

| Característica | NTFS | FAT32 | exFAT | ReFS |
|---|:-:|:-:|:-:|:-:|
| Permisos por usuario | Sí | No | No | Sí |
| Cifrado (EFS) | Sí | No | No | No |
| Compresión y cuotas | Sí | No | No | No |
| Diario | Sí | No | No | Sí (otro mecanismo) |
| Tamaño máximo de archivo | Enorme | 4 GB | Enorme | Enorme |
| Compatibilidad con otros sistemas | Lectura en Linux y macOS | Total | Alta | Baja |
| Arrancar Windows 11 | **Sí** | No (solo partición EFI) | No | No |
| Uso típico | Disco del sistema y datos | EFI, USB pequeños | USB y tarjetas grandes | Servidores, Dev Drive |

> **Nota:** Linux escribe en NTFS con el controlador `ntfs3` (núcleo 5.15 o superior) o `ntfs-3g`. Windows no lee de forma nativa `ext4` ni `xfs`: necesita programas de terceros o WSL.

---

## 7. Unidades y rutas

### 7.1. Letras de unidad

Windows no tiene un único árbol de directorios como Linux (`/`), sino **un árbol por cada volumen**, identificado con una **letra de unidad** seguida de dos puntos:

| Letra | Uso habitual |
|:-:|---|
| `A:` y `B:` | Disqueteras, hoy sin uso (reservadas). |
| `C:` | Volumen del sistema Windows. |
| `D:` y siguientes | Otros discos, unidades ópticas, USB, unidades de red. |

Un volumen también puede **montarse en una carpeta vacía** de otro volumen NTFS en lugar de usar letra, de forma parecida al punto de montaje de Linux. Se hace desde **Administración de discos** con **Cambiar la letra y rutas de acceso de unidad**.

> **Nota:** Las letras de unidad se pueden cambiar. Las rutas guardadas en programas (accesos directos, scripts) que usan una letra concreta dejan de funcionar si cambia. Por eso conviene fijar letras y no modificarlas luego.

### 7.2. Rutas absolutas y relativas

Una **ruta** indica dónde está un archivo. Windows usa la **barra invertida** (`\`) como separador, a diferencia de la barra normal de Linux (`/`).

| Concepto | Windows | Linux |
|---|---|---|
| Separador | `\` | `/` |
| Raíz | `C:\` (una por volumen) | `/` (única) |
| Directorio personal | `C:\Users\ana` | `/home/ana` |
| Mayúsculas y minúsculas | Se distinguen **solo al mostrar**, no al buscar | Se distinguen siempre |

Una **ruta absoluta** empieza en la raíz de una unidad y no depende de dónde se esté. Una **ruta relativa** parte del directorio actual.

| Símbolo | Significado |
|---|---|
| `.` | Directorio actual |
| `..` | Directorio padre |
| `\` al inicio | Raíz de la unidad actual |

Ejemplos, suponiendo que el directorio actual es `C:\Users\ana\Documentos`:

| Ruta | Tipo | Apunta a |
|---|---|---|
| `C:\Users\ana\Documentos\carta.txt` | Absoluta | El archivo `carta.txt` |
| `carta.txt` | Relativa | El mismo archivo |
| `..\Descargas\foto.png` | Relativa | `C:\Users\ana\Descargas\foto.png` |
| `\Windows\System32` | Absoluta (en la unidad actual) | `C:\Windows\System32` |

> **Advertencia:** Windows limita las rutas a **260 caracteres** (`MAX_PATH`) en muchos programas. Una estructura de carpetas muy profunda puede provocar errores de «ruta demasiado larga». Windows 11 permite activar el soporte de rutas largas por directiva o por registro, pero los programas antiguos no siempre lo respetan.

---

## 8. Administración de discos (interfaz gráfica)

### 8.1. Administración de discos

**Administración de discos** es la herramienta gráfica clásica para inicializar discos, crear, ampliar, reducir y formatear volúmenes, y asignar letras.

> **Captura 02-04** · `imagenes/capturas/tema02/02-04_administracion_discos.png`
>
> **Cómo obtenerla:** pulsa `Win + X` y elige **Administración de discos**. También vale `Win + R`, escribir `diskmgmt.msc` e Intro.
>
> **Debe verse:** el panel superior con la lista de volúmenes y el inferior con una barra por disco, donde se aprecian las particiones EFI, `C:` y de recuperación.

Operaciones frecuentes (se abren con clic derecho en la partición o en el espacio sin asignar):

| Operación | Cómo se hace |
|---|---|
| **Inicializar** un disco nuevo | Aparece una ventana al abrir la herramienta; hay que elegir **GPT**. |
| **Crear** un volumen | Clic derecho en espacio sin asignar > **Nuevo volumen simple**. |
| **Ampliar** un volumen | Clic derecho > **Extender volumen** (exige espacio sin asignar contiguo). |
| **Reducir** un volumen | Clic derecho > **Reducir volumen**. |
| **Cambiar** la letra | Clic derecho > **Cambiar la letra y rutas de acceso de unidad**. |
| **Formatear** | Clic derecho > **Formatear**. Borra todos los datos. |
| **Eliminar** un volumen | Clic derecho > **Eliminar volumen**. Borra todos los datos. |

> **Nota:** **Extender** solo funciona cuando hay espacio sin asignar **justo a continuación** del volumen. Por eso no se puede ampliar `C:` si la partición de recuperación queda entre medias. En Linux, `LVM` resuelve esa limitación (apunte 42 del curso de Linux).

> **Advertencia:** **Formatear** y **eliminar** destruyen los datos del volumen. Comprueba dos veces que es el disco correcto, y trabaja en la máquina virtual con una instantánea previa.

### 8.2. Configuración > Almacenamiento

Windows 11 incorpora una versión moderna dentro de **Configuración**, más sencilla pero menos completa. Sirve para ver cuánto ocupa cada categoría, liberar espacio y administrar discos y volúmenes.

> **Captura 02-05** · `imagenes/capturas/tema02/02-05_configuracion_almacenamiento.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Sistema** y después a **Almacenamiento**. En inglés: *Settings > System > Storage*.
>
> **Debe verse:** el uso de `C:` desglosado por categorías (Aplicaciones, Archivos temporales, Documentos…) y el interruptor del **Sensor de almacenamiento**.

La administración de volúmenes está en una subsección:

> **Captura 02-06** · `imagenes/capturas/tema02/02-06_discos_y_volumenes.png`
>
> **Cómo obtenerla:** en **Sistema > Almacenamiento**, abre **Configuración avanzada de almacenamiento** y después **Discos y volúmenes**.
>
> **Debe verse:** la lista de discos con sus volúmenes, el botón **Propiedades** y la opción **Crear volumen** para espacio sin asignar.

> **Nota:** El **Sensor de almacenamiento** elimina archivos temporales y vacía la papelera de forma automática cuando falta espacio. Conviene revisarlo antes de activarlo en un equipo compartido.

---

## 9. diskpart

**diskpart** es la herramienta de línea de comandos para gestionar discos. Es la que se usa desde el entorno de recuperación y en scripts de instalación, donde no hay interfaz gráfica. Requiere permisos de administrador.

Se abre desde PowerShell o CMD como administrador y entra en su propio intérprete (el *prompt* cambia a `DISKPART>`):

```powershell
diskpart
```

> **Captura 02-07** · `imagenes/capturas/tema02/02-07_diskpart_list_disk.png`
>
> **Cómo obtenerla:** abre PowerShell o **Terminal** como administrador, escribe `diskpart` y, en el *prompt* `DISKPART>`, ejecuta `list disk`.
>
> **Debe verse:** la lista de discos con su número, estado, tamaño, espacio libre y una marca `*` en la columna **GPT** si usan ese estilo.

Un flujo típico para preparar un disco nuevo (disco 1, de 10 GB):

```text
DISKPART> list disk
DISKPART> select disk 1
DISKPART> clean
DISKPART> convert gpt
DISKPART> create partition primary size=5120
DISKPART> format fs=ntfs quick label=DATOS
DISKPART> assign letter=E
DISKPART> create partition primary
DISKPART> format fs=exfat quick label=INTERCAMBIO
DISKPART> assign letter=F
DISKPART> list volume
DISKPART> exit
```

| Comando | Descripción |
|---|---|
| `list disk` / `list partition` / `list volume` | Muestra discos, particiones o volúmenes. |
| `select disk N` | Elige el disco `N`. **Todo lo que siga actúa sobre él.** |
| `clean` | Borra la tabla de particiones del disco seleccionado. |
| `convert gpt` / `convert mbr` | Convierte el disco vacío al estilo indicado. |
| `create partition primary size=N` | Crea una partición de `N` MB. Sin `size`, usa todo el espacio libre. |
| `format fs=ntfs quick label=NOMBRE` | Da formato rápido con el sistema de archivos y la etiqueta indicados. |
| `assign letter=X` | Asigna la letra de unidad `X`. |
| `extend size=N` | Amplía el volumen seleccionado `N` MB. |
| `shrink desired=N` | Reduce el volumen seleccionado `N` MB. |
| `delete partition` | Elimina la partición seleccionada. |
| `exit` | Sale de `diskpart`. |

> **Advertencia:** `clean` **destruye la tabla de particiones del disco seleccionado**, y con ella el acceso a todos los datos. Antes de usarlo, ejecuta siempre `list disk` y `select disk N`, y confirma con `list disk` que el asterisco `*` marca el disco correcto. Seleccionar el disco 0 por error borraría Windows.

> **Importante:** `diskpart` no pide confirmación. Un `clean` o un `delete` se ejecutan en el acto.

---

## 10. Gestión de discos con PowerShell

PowerShell tiene cmdlets equivalentes a `diskpart`, que se pueden usar en scripts y devuelven objetos. Las operaciones de arriba, en PowerShell (como administrador):

```powershell
Initialize-Disk -Number 1 -PartitionStyle GPT
New-Partition -DiskNumber 1 -Size 5GB -DriveLetter E
Format-Volume -DriveLetter E -FileSystem NTFS -NewFileSystemLabel "DATOS"
New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter F
Format-Volume -DriveLetter F -FileSystem exFAT -NewFileSystemLabel "INTERCAMBIO"
Get-Volume
```

Equivalencias entre las herramientas:

| Tarea | `diskpart` | PowerShell |
|---|---|---|
| Listar discos | `list disk` | `Get-Disk` |
| Listar particiones | `list partition` | `Get-Partition` |
| Listar volúmenes | `list volume` | `Get-Volume` |
| Convertir a GPT | `convert gpt` | `Initialize-Disk -PartitionStyle GPT` |
| Crear partición | `create partition primary size=N` | `New-Partition -Size N` |
| Formatear | `format fs=ntfs quick` | `Format-Volume -FileSystem NTFS` |
| Asignar letra | `assign letter=E` | `-DriveLetter E` (al crear) o `Set-Partition` |
| Ampliar | `extend` | `Resize-Partition` |
| Eliminar partición | `delete partition` | `Remove-Partition` |
| Borrar un disco | `clean` | `Clear-Disk -RemoveData` |

Para ampliar una partición hasta el máximo posible:

```powershell
$max = (Get-PartitionSupportedSize -DriveLetter E).SizeMax
Resize-Partition -DriveLetter E -Size $max
```

`Get-PartitionSupportedSize` devuelve el tamaño mínimo y máximo que admite la partición, y `Resize-Partition` aplica el nuevo tamaño.

> **Captura 02-08** · `imagenes/capturas/tema02/02-08_get_volume.png`
>
> **Cómo obtenerla:** tras crear los volúmenes `E:` y `F:` en el disco 1, abre PowerShell como administrador y ejecuta `Get-Volume`.
>
> **Debe verse:** una tabla con las unidades `C`, `E` y `F`, sus etiquetas, el sistema de archivos (`NTFS`, `exFAT`), su estado de salud y el espacio total y libre.

> **Recuerda:** `Format-Volume` y `Clear-Disk` borran datos sin dudar. Usa el parámetro `-WhatIf` para ver qué haría sin hacerlo, y `-Confirm` para que pida confirmación (tema 8).

---

## 11. Comprobación y optimización

Windows incluye herramientas para comprobar que un volumen está sano y para mantenerlo rápido.

**Comprobar errores con `chkdsk`.** Se ejecuta como administrador:

```powershell
chkdsk E: /f
```

| Opción | Descripción |
|---|---|
| `/f` | Corrige los errores que encuentre. |
| `/r` | Además de `/f`, localiza sectores defectuosos y recupera lo legible (es lento). |
| `/x` | Fuerza antes el desmontaje del volumen. |

La versión de PowerShell es `Repair-Volume -DriveLetter E -Scan`, que solo comprueba, o `Repair-Volume -DriveLetter E -OfflineScanAndFix`, que corrige.

> **Nota:** Sobre el volumen del sistema (`C:`), `chkdsk /f` no puede ejecutarse con el sistema en marcha y propone hacerlo en el siguiente reinicio.

**Optimizar unidades.** La herramienta **Desfragmentar y optimizar unidades** actúa de forma distinta según el tipo de disco:

| Disco | Qué hace Windows | Frecuencia |
|---|---|---|
| **HDD** (disco mecánico) | **Desfragmenta**: reordena los fragmentos de archivos. | Semanal (programada) |
| **SSD** | Envía la orden **TRIM**, que avisa al disco de los bloques libres. **No desfragmenta**. | Semanal (programada) |

> **Captura 02-09** · `imagenes/capturas/tema02/02-09_optimizar_unidades.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `dfrgui` y pulsa Intro. También se llega con **Inicio** y la búsqueda *Desfragmentar y optimizar unidades*.
>
> **Debe verse:** la lista de unidades con su **Tipo de medio** (unidad de estado sólido o disco duro), el estado y la opción **Optimizar**.

> **Advertencia:** No desfragmentes manualmente un SSD: no mejora el rendimiento y le añade escrituras innecesarias. Windows ya identifica el tipo de disco y aplica la operación correcta.
