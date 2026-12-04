# Arranque y recuperación

## Índice

1. [La secuencia de arranque de Windows 11](#1-la-secuencia-de-arranque-de-windows-11)
   - [Fases del arranque en UEFI](#11-fases-del-arranque-en-uefi)
   - [Comparación con el arranque en BIOS](#12-comparación-con-el-arranque-en-bios)
   - [Comparación con Linux](#13-comparación-con-linux)
2. [El almacén de configuración de arranque (BCD)](#2-el-almacén-de-configuración-de-arranque-bcd)
   - [Qué contiene](#21-qué-contiene)
   - [bcdedit](#22-bcdedit)
3. [msconfig y modo seguro](#3-msconfig-y-modo-seguro)
   - [msconfig](#31-msconfig)
   - [Modo seguro](#32-modo-seguro)
4. [Opciones de inicio avanzadas](#4-opciones-de-inicio-avanzadas)
   - [Cómo entrar](#41-cómo-entrar)
   - [Menú de opciones avanzadas](#42-menú-de-opciones-avanzadas)
   - [Configuración de inicio](#43-configuración-de-inicio)
5. [El entorno de recuperación (WinRE)](#5-el-entorno-de-recuperación-winre)
   - [Qué es y dónde está](#51-qué-es-y-dónde-está)
   - [reagentc](#52-reagentc)
   - [Símbolo del sistema en WinRE](#53-símbolo-del-sistema-en-winre)
6. [Reparar el arranque](#6-reparar-el-arranque)
   - [De las herramientas antiguas a las actuales](#61-de-las-herramientas-antiguas-a-las-actuales)
   - [bootrec](#62-bootrec)
   - [Reconstruir la partición EFI con bcdboot](#63-reconstruir-la-partición-efi-con-bcdboot)
7. [Reparar los archivos del sistema: sfc y DISM](#7-reparar-los-archivos-del-sistema-sfc-y-dism)
   - [sfc](#71-sfc)
   - [DISM](#72-dism)
   - [Orden de trabajo](#73-orden-de-trabajo)
8. [Práctica guiada: romper y reparar el arranque](#8-práctica-guiada-romper-y-reparar-el-arranque)

---

## 1. La secuencia de arranque de Windows 11

Entender qué ocurre desde que se pulsa el botón de encendido hasta que aparece el escritorio permite saber **en qué fase falla** un equipo que no arranca y qué herramienta usar para repararlo.

### 1.1. Fases del arranque en UEFI

```mermaid
flowchart TB
    A["1. Firmware UEFI<br/>inicializa el hardware (POST)<br/>y lee las entradas de arranque de la NVRAM"] --> B["2. Partición EFI (FAT32)<br/>carga \EFI\Microsoft\Boot\bootmgfw.efi<br/>(Windows Boot Manager)"]
    B --> C["3. Windows Boot Manager<br/>lee el BCD y muestra el menú<br/>si hay más de un sistema"]
    C --> D["4. winload.efi<br/>(C:\Windows\System32)<br/>carga el núcleo y los controladores de arranque"]
    D --> E["5. Núcleo ntoskrnl.exe<br/>inicializa el sistema y carga el registro (SYSTEM)"]
    E --> F["6. smss.exe y wininit.exe<br/>arrancan los servicios y el proceso de inicio de sesión"]
    F --> G["7. Pantalla de inicio de sesión<br/>y escritorio"]
```

| Fase | Componente | Dónde está | Si falla |
|:-:|---|---|---|
| 1 | Firmware UEFI | En la placa base | No se llega a ningún cargador. El equipo muestra *No bootable device* o vuelve a la configuración. |
| 2 | `bootmgfw.efi` | Partición EFI | UEFI no encuentra el cargador de Windows. |
| 3 | BCD | `\EFI\Microsoft\Boot\BCD` en la partición EFI | Error `0xc000000f` («falta información de configuración de arranque»). |
| 4 | `winload.efi` | `C:\Windows\System32` | Error `0xc0000225` o `0xc000000e`. |
| 5 y 6 | Núcleo y servicios | `C:\Windows` | Pantalla azul con código de parada o bucle de reinicios. |

> **Recuerda:** La partición **EFI** es el eslabón entre el firmware y Windows (tema 3). Si está dañada o borrada, el equipo no arranca aunque `C:` esté intacta.

### 1.2. Comparación con el arranque en BIOS

En un equipo con BIOS heredada (hoy solo en equipos antiguos o máquinas virtuales sin EFI), la secuencia es parecida pero cambian los primeros pasos:

| Paso | UEFI | BIOS (MBR) |
|---|---|---|
| Qué lee el firmware | Una entrada de arranque de la NVRAM y el archivo `.efi` | El primer sector del disco (MBR) |
| Cargador de Windows | `bootmgfw.efi` | `bootmgr` |
| Dónde está el BCD | `\EFI\Microsoft\Boot\BCD` | `\Boot\BCD` en la partición activa |
| Cargador del sistema | `winload.efi` | `winload.exe` |

### 1.3. Comparación con Linux

Quien conoce el arranque de Linux (apunte 36 del curso de Linux) puede verlo como equivalencias:

| Linux | Windows |
|---|---|
| UEFI y partición EFI (`/boot/efi`) | UEFI y partición EFI |
| GRUB (`grub.cfg`) | Windows Boot Manager y BCD |
| Kernel `vmlinuz` e `initramfs` | `winload.efi` y `ntoskrnl.exe` |
| `systemd` (PID 1) | `smss.exe` y `wininit.exe` |
| `grub-install`, `update-grub` | `bcdboot`, `bcdedit` |

---

## 2. El almacén de configuración de arranque (BCD)

### 2.1. Qué contiene

Desde Windows Vista, el archivo `boot.ini` de las versiones antiguas fue sustituido por el **BCD** (*Boot Configuration Data*): una pequeña base de datos binaria, con estructura parecida a la del registro de Windows, que describe qué sistemas se pueden arrancar y con qué opciones.

Contiene dos tipos de entradas:

| Entrada | Contenido |
|---|---|
| **Administrador de arranque** (`{bootmgr}`) | Dónde está el cargador, el tiempo de espera del menú y la lista de sistemas. |
| **Cargador de Windows** (`{current}` o un GUID) | Una entrada por cada Windows instalado: partición, ruta de `winload.efi` y opciones (modo seguro, depuración). |

> **Importante:** El BCD **no se edita a mano**. Se modifica con `bcdedit` o con `msconfig`. Un cambio incorrecto puede dejar el equipo sin arrancar.

### 2.2. bcdedit

`bcdedit` muestra y modifica el BCD. Necesita PowerShell o CMD **como administrador**.

```powershell
bcdedit /enum
```

> **Captura 05-01** · `imagenes/capturas/tema05/05-01_bcdedit_enum.png`
>
> **Cómo obtenerla:** abre PowerShell o Terminal como administrador (`Win + X`, luego `A`) y ejecuta `bcdedit /enum`.
>
> **Debe verse:** dos bloques: **Administrador de arranque de Windows** (con `path \EFI\Microsoft\Boot\bootmgfw.efi`) y **Cargador de arranque de Windows** (con `path \Windows\system32\winload.efi`).

La salida tiene este aspecto (resumida, el texto varía con el idioma):

```text
Administrador de arranque de Windows
------------------------------------
identifier              {bootmgr}
device                  partition=\Device\HarddiskVolume1
path                    \EFI\Microsoft\Boot\bootmgfw.efi
description             Windows Boot Manager
displayorder            {current}
timeout                 30

Cargador de arranque de Windows
-------------------------------
identifier              {current}
device                  partition=C:
path                    \Windows\system32\winload.efi
description             Windows 11
osdevice                partition=C:
systemroot              \Windows
```

| Campo | Descripción |
|---|---|
| `identifier` | Identificador de la entrada. `{current}` es el sistema que está en marcha. |
| `device` | Partición donde está el cargador. |
| `path` | Archivo que se ejecuta. |
| `description` | Texto que se muestra en el menú de arranque. |
| `displayorder` | Orden en que se muestran los sistemas. |
| `timeout` | Segundos que espera el menú antes de arrancar el predeterminado. |

Comandos de uso frecuente:

| Comando | Descripción |
|---|---|
| `bcdedit /export C:\bcd.bak` | **Copia de seguridad** del BCD. Hazla antes de cambiar nada. |
| `bcdedit /import C:\bcd.bak` | Restaura la copia. |
| `bcdedit /set {current} description "Windows 11 Pro"` | Cambia el texto del menú. |
| `bcdedit /timeout 10` | Reduce el tiempo de espera del menú. |
| `bcdedit /set {current} safeboot minimal` | Fuerza el arranque en modo seguro en los próximos inicios. |
| `bcdedit /deletevalue {current} safeboot` | Quita el modo seguro forzado. |
| `bcdedit /enum all` | Muestra todas las entradas, incluidas las ocultas. |

> **Advertencia:** `bcdedit /set {current} safeboot minimal` hace que el equipo **siempre** arranque en modo seguro hasta que se ejecute `bcdedit /deletevalue {current} safeboot`. Es una causa frecuente de «mi Windows se ha quedado en modo seguro».

---

## 3. msconfig y modo seguro

### 3.1. msconfig

**Configuración del sistema** (`msconfig`) es la herramienta gráfica para cambiar opciones de arranque y servicios sin usar `bcdedit`.

> **Captura 05-02** · `imagenes/capturas/tema05/05-02_msconfig_general.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `msconfig` y pulsa Intro. Acepta el aviso de UAC.
>
> **Debe verse:** la ventana con las pestañas **General**, **Arranque**, **Servicios**, **Inicio de Windows** y **Herramientas**, y el **Inicio normal** seleccionado.

| Pestaña | Para qué sirve |
|---|---|
| **General** | Elegir entre **inicio normal**, **diagnóstico** (solo lo mínimo) o **selectivo**. |
| **Arranque** | Opciones de arranque: **modo seguro**, tiempo de espera, sin interfaz gráfica, registro del arranque. |
| **Servicios** | Lista los servicios y permite desactivarlos temporalmente. Conviene marcar **Ocultar todos los servicios de Microsoft**. |
| **Inicio de Windows** | Remite al **Administrador de tareas** para gestionar los programas que arrancan con el sistema. |
| **Herramientas** | Accesos directos a utilidades del sistema (monitores, Visor de eventos, información del sistema…). |

> **Captura 05-03** · `imagenes/capturas/tema05/05-03_msconfig_arranque.png`
>
> **Cómo obtenerla:** en `msconfig`, abre la pestaña **Arranque**.
>
> **Debe verse:** el sistema operativo de la lista, el cuadro **Opciones de arranque** con **Arranque seguro** y sus subopciones (Mínimo, Shell alternativa, Reparar Active Directory, Red), y el **Tiempo de espera**.

> **Advertencia:** Si marcas **Arranque seguro** en `msconfig`, el equipo arrancará siempre en modo seguro hasta que lo quites. Es lo mismo que el comando `bcdedit /set {current} safeboot` del apartado 2.2. Hay que desmarcarlo antes de olvidarse.

### 3.2. Modo seguro

El **modo seguro** arranca Windows con un conjunto mínimo de controladores y servicios, sin programas de inicio y con una resolución baja. Sirve para diagnosticar problemas de controladores o *malware*, o para desinstalar algo que bloquea el arranque normal.

| Variante | Qué carga | Cuándo usarla |
|---|---|---|
| **Mínimo** | Controladores y servicios básicos, sin red. | Diagnóstico general. |
| **Con funciones de red** | Lo mínimo más red. | Cuando hace falta descargar algo, por ejemplo un controlador. |
| **Con símbolo del sistema** | Lo mínimo con una consola en lugar de escritorio. | Reparar desde línea de comandos. |

En modo seguro, el borde de la pantalla muestra el texto **Modo seguro** en las cuatro esquinas.

> **Captura 05-04** · `imagenes/capturas/tema05/05-04_modo_seguro.png`
>
> **Cómo obtenerla:** en `msconfig > Arranque`, marca **Arranque seguro** y **Mínimo**, acepta y reinicia. Al terminar, haz la captura y desmarca la opción para volver al modo normal. Hazlo en la VM con instantánea previa.
>
> **Debe verse:** el escritorio con **Modo seguro** escrito en las esquinas de la pantalla y la resolución reducida.

> **Nota:** Si el disco está cifrado con BitLocker (tema 10), el modo seguro puede pedir la **clave de recuperación** de 48 dígitos. Ten esa clave a mano antes de forzar el modo seguro.

---

## 4. Opciones de inicio avanzadas

### 4.1. Cómo entrar

Las opciones de inicio avanzadas llevan al **Entorno de recuperación de Windows (WinRE)**. Hay varias formas de llegar:

| Método | Cómo |
|---|---|
| **Desde Configuración** | **Sistema > Recuperación > Inicio avanzado > Reiniciar ahora**. |
| **Con el teclado** | Mantén `Shift` pulsada y haz clic en **Reiniciar** en el menú Inicio. |
| **Desde la consola** | `shutdown /r /o /t 0` reinicia directamente hacia WinRE. |
| **Si Windows no arranca** | Windows entra en WinRE automáticamente tras **dos o tres arranques fallidos seguidos**. |
| **Desde la ISO** | Arranca el instalador y pulsa **Reparar el equipo** en la primera pantalla. |

> **Captura 05-05** · `imagenes/capturas/tema05/05-05_inicio_avanzado.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Sistema** y después a **Recuperación**. En inglés: *Settings > System > Recovery*.
>
> **Debe verse:** las tarjetas **Solucionar problemas con Windows Update**, **Restablecer este equipo**, **Volver** (si procede) e **Inicio avanzado** con el botón **Reiniciar ahora**.

### 4.2. Menú de opciones avanzadas

Al reiniciar hacia WinRE, la primera pantalla es **Elige una opción**. Se entra en **Solucionar problemas** y después en **Opciones avanzadas**.

> **Captura 05-06** · `imagenes/capturas/tema05/05-06_winre_opciones_avanzadas.png`
>
> **Cómo obtenerla:** en la VM, ejecuta `shutdown /r /o /t 0`. En la pantalla azul elige **Solucionar problemas** y después **Opciones avanzadas**.
>
> **Debe verse:** el menú con **Restaurar sistema**, **Recuperación de imagen del sistema**, **Reparación de inicio**, **Símbolo del sistema**, **Configuración de inicio**, **Desinstalar actualizaciones** y **Configuración de firmware UEFI**.

| Opción | Para qué sirve |
|---|---|
| **Restaurar sistema** | Vuelve a un punto de restauración anterior (tema 11). |
| **Recuperación de imagen del sistema** | Restaura una imagen completa creada antes (tema 11). |
| **Reparación de inicio** | Intenta reparar automáticamente problemas de arranque. |
| **Símbolo del sistema** | Abre una consola con permisos de administrador, sin cargar Windows. |
| **Configuración de inicio** | Opciones de arranque, como el modo seguro. |
| **Desinstalar actualizaciones** | Quita la última actualización de calidad o de características. |
| **Configuración de firmware UEFI** | Reinicia hacia los ajustes de la BIOS/UEFI. |

### 4.3. Configuración de inicio

La opción **Configuración de inicio** reinicia el equipo y muestra una lista numerada que se elige con las teclas de función o el número:

| Tecla | Opción |
|:-:|---|
| `4` o `F4` | Habilitar **modo seguro** |
| `5` o `F5` | Habilitar modo seguro con funciones de red |
| `6` o `F6` | Habilitar modo seguro con símbolo del sistema |
| `7` o `F7` | Deshabilitar el requisito de **firma de controladores** |
| `8` o `F8` | Deshabilitar la protección antimalware de inicio |
| `9` o `F9` | Deshabilitar el reinicio automático tras un error del sistema |

> **Nota:** La antigua tecla `F8` al arrancar, que mostraba este menú en Windows 7, ya no funciona en Windows 11: el arranque es demasiado rápido. Hay que entrar por WinRE.

---

## 5. El entorno de recuperación (WinRE)

### 5.1. Qué es y dónde está

**WinRE** (*Windows Recovery Environment*) es una versión mínima de Windows que arranca **desde una partición propia** (la de **Recuperación** del tema 3) y contiene herramientas de reparación. Como no depende de `C:`, se puede usar aunque Windows no arranque.

### 5.2. reagentc

`reagentc` administra WinRE. Necesita PowerShell **como administrador**:

```powershell
reagentc /info
```

> **Captura 05-07** · `imagenes/capturas/tema05/05-07_reagentc_info.png`
>
> **Cómo obtenerla:** abre PowerShell como administrador y ejecuta `reagentc /info`.
>
> **Debe verse:** **Estado de Windows RE: Enabled** y **Ubicación de Windows RE** apuntando a una partición, por ejemplo `\\?\GLOBALROOT\device\harddisk0\partition4\Recovery\WindowsRE`.

| Opción | Descripción |
|---|---|
| `/info` | Muestra si WinRE está habilitado y dónde está. |
| `/enable` | Habilita WinRE. |
| `/disable` | Deshabilita WinRE. |
| `/boottore` | Hace que el **próximo arranque** sea en WinRE. |

> **Importante:** Si `reagentc /info` indica **Disabled**, las opciones de recuperación no aparecen. `reagentc /enable` suele bastar para recuperarlas, siempre que la partición de recuperación exista.

### 5.3. Símbolo del sistema en WinRE

Desde **Opciones avanzadas > Símbolo del sistema** se abre una consola con las herramientas de reparación. Hay un detalle que confunde: **las letras de unidad no coinciden con las de Windows**. Lo que en el sistema normal era `C:` puede aparecer como `D:` o `E:` en WinRE.

Hay que localizar el volumen de Windows con `diskpart` o buscando la carpeta `Windows`:

```text
X:\Sources> diskpart
DISKPART> list volume
DISKPART> exit
X:\Sources> dir D:\
```

| Elemento | Descripción |
|---|---|
| `X:` | Unidad del propio WinRE, cargada en memoria. |
| `list volume` | Muestra las letras temporales de cada volumen. |
| `dir D:\` | Comprueba si esa unidad contiene `Windows` y `Users`: es el volumen del sistema. |

> **Captura 05-08** · `imagenes/capturas/tema05/05-08_winre_diskpart.png`
>
> **Cómo obtenerla:** en WinRE, entra en **Solucionar problemas > Opciones avanzadas > Símbolo del sistema**. Ejecuta `diskpart` y después `list volume`.
>
> **Debe verse:** la lista de volúmenes con el volumen de 100 MB **FAT32** (EFI), el volumen **NTFS** grande (Windows) y el de recuperación, con las letras asignadas por WinRE.

---

## 6. Reparar el arranque

### 6.1. De las herramientas antiguas a las actuales

Muchos manuales siguen citando comandos del antiguo **Entorno de recuperación de Windows XP**. Ya no existen o han sido sustituidos:

| Herramienta antigua (XP) | Qué hacía | Equivalente actual |
|---|---|---|
| `FIXMBR` | Reescribía el sector de arranque MBR. | `bootrec /fixmbr` (solo en BIOS/MBR; sin sentido en UEFI/GPT) |
| `FIXBOOT` | Escribía un sector de arranque nuevo. | `bootrec /fixboot`, o `bcdboot` en UEFI |
| `BOOTCFG` | Editaba `boot.ini`. | `bcdedit` (el BCD sustituyó a `boot.ini`) |
| `boot.ini` | Lista de sistemas a arrancar. | BCD |

> **Importante:** En un equipo UEFI con GPT, que es el caso de Windows 11, **`fixmbr` no tiene utilidad** y `fixboot` a menudo falla. La reparación real consiste en **reconstruir los archivos de la partición EFI con `bcdboot`** (apartado 6.3).

### 6.2. bootrec

`bootrec` es la herramienta de WinRE para reparar el arranque. Se ejecuta desde el **Símbolo del sistema** de WinRE:

```text
X:\Sources> bootrec /scanos
X:\Sources> bootrec /rebuildbcd
X:\Sources> bootrec /fixboot
```

| Opción | Descripción |
|---|---|
| `/scanos` | Busca instalaciones de Windows en los discos y las lista. |
| `/rebuildbcd` | Reconstruye el BCD con las instalaciones que encuentre y pregunta cuáles añadir. |
| `/fixboot` | Escribe un nuevo sector de arranque en la partición del sistema. |
| `/fixmbr` | Escribe un MBR compatible con Windows (solo sistemas BIOS). |

> **Nota:** Si `bootrec /fixboot` devuelve **Acceso denegado** en un equipo UEFI, no es un fallo de tu configuración: es un comportamiento conocido. Usa `bcdboot`.

### 6.3. Reconstruir la partición EFI con bcdboot

`bcdboot` copia los archivos de arranque desde `C:\Windows` a la partición EFI y crea un BCD nuevo. Es el método más fiable de reparar el arranque de Windows en UEFI.

El procedimiento, desde el símbolo del sistema de WinRE, asigna una letra a la partición EFI y regenera los archivos:

```text
X:\Sources> diskpart
DISKPART> list disk
DISKPART> select disk 0
DISKPART> list partition
DISKPART> select partition 1
DISKPART> assign letter=S
DISKPART> exit
X:\Sources> bcdboot D:\Windows /s S: /f UEFI
```

| Comando | Descripción |
|---|---|
| `select partition 1` | Selecciona la partición EFI (normalmente la primera; se identifica por su tipo **Sistema** y su tamaño de 100 MB). |
| `assign letter=S` | Le da una letra temporal para poder escribir en ella. |
| `bcdboot D:\Windows` | Origen de los archivos: la carpeta `Windows` del volumen del sistema (la letra `D:` es la que haya mostrado `list volume`). |
| `/s S:` | Partición de destino, la EFI. |
| `/f UEFI` | Escribe archivos de arranque para firmware UEFI. |

> **Captura 05-09** · `imagenes/capturas/tema05/05-09_bcdboot.png`
>
> **Cómo obtenerla:** en la práctica del apartado 8, tras ejecutar `bcdboot D:\Windows /s S: /f UEFI` en el símbolo del sistema de WinRE.
>
> **Debe verse:** el mensaje **Archivos de arranque creados correctamente** (*Boot files successfully created*).

> **Advertencia:** Si la partición EFI está **dañada** y no se puede escribir en ella, hay que **reformatearla** antes: en `diskpart`, con la partición EFI seleccionada, ejecuta `format fs=fat32 quick`. Después se ejecuta `bcdboot`. Reformatear una EFI de Windows no borra los datos de `C:`, pero sí cualquier otro cargador que hubiera en ella (por ejemplo, el de Linux en un arranque dual).

---

## 7. Reparar los archivos del sistema: sfc y DISM

Cuando el arranque funciona pero Windows se comporta de forma errática (programas que se cierran, errores de componentes, pantallas azules), el problema suele estar en **archivos del sistema dañados**. Hay dos herramientas complementarias.

### 7.1. sfc

**System File Checker** (`sfc`) comprueba que los archivos protegidos del sistema son los originales y sustituye los dañados con copias guardadas en una caché local. Se ejecuta en PowerShell o CMD **como administrador**:

```powershell
sfc /scannow
```

> **Captura 05-10** · `imagenes/capturas/tema05/05-10_sfc_scannow.png`
>
> **Cómo obtenerla:** abre PowerShell como administrador, ejecuta `sfc /scannow` y espera a que acabe (unos minutos).
>
> **Debe verse:** el mensaje final **La Protección de recursos de Windows no encontró ninguna infracción de integridad**, o bien la indicación de que encontró y reparó archivos.

| Resultado | Qué significa |
|---|---|
| No encontró infracciones | Los archivos del sistema están bien. |
| Encontró archivos dañados y los reparó | Reinicia y comprueba el problema. |
| Encontró archivos dañados y no pudo repararlos | La caché local también está dañada: usar `DISM` y repetir `sfc`. |

| Opción | Descripción |
|---|---|
| `/scannow` | Comprueba y repara. |
| `/verifyonly` | Solo comprueba, sin reparar. |
| `/offbootdir=D:\ /offwindir=D:\Windows` | Repara un Windows que **no está en marcha**, desde WinRE. |

Los detalles de lo reparado quedan en `C:\Windows\Logs\CBS\CBS.log`.

### 7.2. DISM

**DISM** (*Deployment Image Servicing and Management*) repara la **imagen de componentes** de Windows, de donde `sfc` toma sus copias. Si esa imagen está dañada, `sfc` no puede arreglar nada. Se usa desde PowerShell o CMD **como administrador**:

```powershell
DISM /Online /Cleanup-Image /CheckHealth
DISM /Online /Cleanup-Image /ScanHealth
DISM /Online /Cleanup-Image /RestoreHealth
```

| Opción | Descripción |
|---|---|
| `/Online` | Actúa sobre el Windows que está en marcha. |
| `/Cleanup-Image` | Grupo de operaciones de reparación. |
| `/CheckHealth` | Comprobación **rápida**: solo mira si hay daño marcado. |
| `/ScanHealth` | Análisis **completo**: tarda más. |
| `/RestoreHealth` | **Repara** descargando los componentes sanos desde Windows Update. |

> **Captura 05-11** · `imagenes/capturas/tema05/05-11_dism_restorehealth.png`
>
> **Cómo obtenerla:** abre PowerShell como administrador y ejecuta `DISM /Online /Cleanup-Image /RestoreHealth`. Necesita conexión a Internet.
>
> **Debe verse:** una barra de progreso que llega al 100 % y el mensaje **La operación de restauración se completó correctamente**.

La versión de PowerShell de `DISM` es `Repair-WindowsImage -Online -RestoreHealth`.

> **Nota:** `DISM /RestoreHealth` descarga desde Windows Update. En un equipo sin Internet se puede usar una ISO como origen con la opción `/Source:` (por ejemplo, `/Source:wim:D:\sources\install.wim:1 /LimitAccess`).

### 7.3. Orden de trabajo

El orden recomendado, de lo más ligero a lo más profundo, es el siguiente:

```mermaid
flowchart LR
    A["1. sfc /scannow"] -->|"no repara"| B["2. DISM /RestoreHealth"] --> C["3. sfc /scannow otra vez"] -->|"sigue fallando"| D["4. chkdsk /f<br/>(disco con errores)"] -->|"sigue fallando"| E["5. Restaurar sistema o<br/>Restablecer este equipo"]
```

> **Recuerda:** `sfc` repara archivos usando la imagen de componentes; `DISM` repara esa imagen. Por eso se lanza `DISM` y después **de nuevo** `sfc`.

---

## 8. Práctica guiada: romper y reparar el arranque

Esta práctica provoca un fallo de arranque real y lo repara con las herramientas de este tema. Se hace **únicamente en la máquina virtual** del laboratorio.

> **Advertencia:** Antes de empezar, toma una **instantánea** de la máquina (tema 2). Si algo sale mal, se vuelve a ella.

**Parte 1: romper el BCD.**

1. Apaga la VM y arranca en WinRE: `shutdown /r /o /t 0` desde Windows, o con la ISO y **Reparar el equipo**.
2. Elige **Solucionar problemas > Opciones avanzadas > Símbolo del sistema**.
3. Localiza el volumen de Windows y asigna letra a la EFI como en los apartados 5.3 y 6.3. Supón que la EFI es `S:`.
4. Cambia el nombre del BCD para inutilizarlo:

```text
X:\Sources> attrib -h -s S:\EFI\Microsoft\Boot\BCD
X:\Sources> ren S:\EFI\Microsoft\Boot\BCD BCD.old
X:\Sources> exit
```

5. Reinicia con **Continuar**. La máquina no arranca y muestra el error `0xc000000f` («falta información de configuración de arranque»).

> **Captura 05-12** · `imagenes/capturas/tema05/05-12_error_bcd.png`
>
> **Cómo obtenerla:** tras reiniciar con el BCD renombrado, deja la pantalla azul de error de recuperación visible y haz la captura.
>
> **Debe verse:** la pantalla **Recuperación** con el código de error `0xc000000f` y el archivo `\EFI\Microsoft\Boot\BCD`.

**Parte 2: repararlo.**

1. Vuelve a WinRE: la pantalla de error de recuperación ofrece una tecla para **ver las opciones de recuperación**; si no, arranca desde la ISO y elige **Reparar el equipo**.
2. Abre el **Símbolo del sistema**, localiza el volumen del sistema y asigna la letra `S:` a la EFI.
3. Regenera los archivos de arranque:

```text
X:\Sources> bcdboot D:\Windows /s S: /f UEFI
```

4. Comprueba que se ha creado el BCD:

```text
X:\Sources> bcdedit /store S:\EFI\Microsoft\Boot\BCD /enum
```

5. Cierra la consola y reinicia con **Continuar**. Windows debe arrancar de nuevo con normalidad.

> **Nota:** El archivo `BCD.old` sigue en la partición EFI. Puede eliminarse una vez comprobado que todo funciona.

> **Recuerda:** Con esta práctica se comprueba la fase 3 de la secuencia del apartado 1.1: el firmware encontró `bootmgfw.efi`, pero el administrador de arranque no pudo leer su configuración.
