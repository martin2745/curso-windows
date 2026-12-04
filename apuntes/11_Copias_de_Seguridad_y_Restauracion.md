# Copias de seguridad y restauración

## Índice

1. [Por qué hacer copias de seguridad](#1-por-qué-hacer-copias-de-seguridad)
   - [Copia de seguridad, punto de restauración e imagen](#11-copia-de-seguridad-punto-de-restauración-e-imagen)
   - [La regla 3-2-1](#12-la-regla-3-2-1)
   - [Tipos de copia](#13-tipos-de-copia)
2. [Copia de seguridad de Windows](#2-copia-de-seguridad-de-windows)
3. [Historial de archivos](#3-historial-de-archivos)
4. [Imagen del sistema](#4-imagen-del-sistema)
5. [Puntos de restauración](#5-puntos-de-restauración)
   - [Activar y crear puntos](#51-activar-y-crear-puntos)
   - [Restaurar el sistema](#52-restaurar-el-sistema)
6. [Unidad de recuperación](#6-unidad-de-recuperación)
7. [Restablecer este equipo](#7-restablecer-este-equipo)
8. [Qué herramienta usar en cada caso](#8-qué-herramienta-usar-en-cada-caso)

---

## 1. Por qué hacer copias de seguridad

Un equipo puede perder los datos por muchas causas: el fallo del disco, un borrado accidental, un virus que cifra los archivos (*ransomware*), un robo, un incendio. La **copia de seguridad** es lo único que permite recuperarse. Un disco duro tiene una vida limitada, y no es una cuestión de si fallará, sino de cuándo.

### 1.1. Copia de seguridad, punto de restauración e imagen

Estos tres términos se confunden con frecuencia. Cada uno resuelve un problema distinto:

| Herramienta | Qué guarda | Resuelve | No resuelve |
|---|---|---|---|
| **Copia de seguridad de archivos** (Historial de archivos, OneDrive) | Los **datos** del usuario | Un archivo borrado o modificado por error. Un disco estropeado | Un sistema que no arranca |
| **Punto de restauración** | La **configuración del sistema**, el registro y los controladores | Una actualización o instalación que dejó el sistema inestable | La pérdida de datos personales o un disco averiado |
| **Imagen del sistema** | **Todo el disco** del sistema (Windows, programas y datos) | La recuperación completa tras un fallo de disco | Es pesada y está en desuso |

> **Importante:** Un **punto de restauración no es una copia de seguridad**: se guarda en el mismo disco que Windows. Si el disco muere, desaparecen los dos.

### 1.2. La regla 3-2-1

La regla más conocida para diseñar una estrategia de copias es la **3-2-1**:

| Número | Significa |
|:-:|---|
| **3** | Tener **tres** copias de los datos (el original y dos copias). |
| **2** | En **dos** tipos de soporte distintos (por ejemplo, el disco del equipo y un disco externo). |
| **1** | **Una** copia fuera del sitio (en la nube o en otro edificio). |

```mermaid
flowchart LR
    O["Datos originales<br/>(disco del equipo)"] --> C1["Copia 1<br/>Disco externo USB"]
    O --> C2["Copia 2<br/>Nube (OneDrive)<br/>o NAS de otro edificio"]
```

Una variante moderna, la **3-2-1-1-0**, añade **una** copia **inmutable o desconectada** (que un *ransomware* no pueda cifrar) y **cero** errores comprobados al restaurar.

> **Advertencia:** Una copia que **nunca se ha restaurado** es una copia que **no se sabe si funciona**. Prueba la restauración de vez en cuando, y siempre antes de fiarte.

### 1.3. Tipos de copia

| Tipo | Qué copia | Ocupa | Restaurar |
|---|---|---|---|
| **Completa** | Todos los datos | Mucho | Rápido: basta una copia |
| **Incremental** | Solo lo que ha cambiado **desde la última copia** (completa o incremental) | Poco | Lento: hace falta la completa y todas las incrementales |
| **Diferencial** | Lo que ha cambiado **desde la última completa** | Medio | Medio: la completa y la última diferencial |

> **Recuerda:** Este concepto es el mismo que el de `rsync` y las copias incrementales en Linux (apunte 45 del curso de Linux).

---

## 2. Copia de seguridad de Windows

Windows 11 incluye una aplicación llamada **Copia de seguridad de Windows** (*Windows Backup*). Guarda en **OneDrive**, no en un disco local:

- Las carpetas **Escritorio**, **Documentos** e **Imágenes**.
- La lista de **aplicaciones** instaladas desde la Store.
- La **configuración** (fondo, contraseñas de Wi-Fi, preferencias).

Sirve sobre todo para **migrar a un equipo nuevo**: al iniciar sesión con la misma cuenta Microsoft, Windows ofrece restaurar todo lo guardado. Requiere una **cuenta Microsoft**.

> **Captura 11-01** · `imagenes/capturas/tema11/11-01_copia_seguridad_windows.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Cuentas > Copia de seguridad de Windows**. En inglés: *Settings > Accounts > Windows backup*.
>
> **Debe verse:** las secciones **Carpetas** (Escritorio, Documentos, Imágenes), **Recordar mis aplicaciones** y **Recordar mis preferencias**, con sus interruptores.

> **Nota:** Esta copia **no es una copia de seguridad completa**: solo cubre carpetas del usuario y el espacio gratuito de OneDrive (5 GB) puede quedarse corto.

---

## 3. Historial de archivos

El **Historial de archivos** (*File History*) es la herramienta clásica de copias de archivos personales. Guarda **versiones** de los archivos en una **unidad externa** o en una carpeta de red.

Copia, cada hora por defecto:

- Las carpetas de las **bibliotecas** (Documentos, Música, Imágenes, Vídeos), del **Escritorio**, de **Contactos** y **Favoritos**.
- Los archivos de OneDrive disponibles sin conexión.

Funcionamiento: la primera vez hace una copia completa y después **solo copia lo que cambia**. Conserva varias versiones de cada archivo, de modo que se puede recuperar la de ayer o la de la semana pasada.

> **Captura 11-02** · `imagenes/capturas/tema11/11-02_historial_archivos.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `control /name Microsoft.FileHistory` y pulsa Intro. Si hay un disco externo (en la VM, un segundo disco virtual, tema 3), aparecerá seleccionado.
>
> **Debe verse:** la ventana **Historial de archivos** con el estado **El Historial de archivos está activado**, la unidad de destino y el botón **Configuración avanzada**.

Para usarlo en una máquina virtual, se añade un segundo disco virtual (tema 3), se formatea y se elige como unidad de copia. Después, el Historial se activa con **Activar**.

Para **restaurar**: **Restaurar archivos personales** abre una ventana que muestra la carpeta con una línea de tiempo; se elige la versión y se pulsa el botón verde de **Restaurar**.

> **Captura 11-03** · `imagenes/capturas/tema11/11-03_restaurar_archivos.png`
>
> **Cómo obtenerla:** en la ventana del Historial de archivos, pulsa **Restaurar archivos personales**.
>
> **Debe verse:** la ventana con las carpetas guardadas, el número de la versión (por ejemplo, `1/3`) y el botón verde de **Restaurar**.

Otra forma rápida de recuperar una versión anterior de un archivo: **clic derecho sobre el archivo > Propiedades > Versiones anteriores** (disponible mientras haya Historial de archivos o puntos de restauración).

> **Nota:** El Historial de archivos sigue en Windows 11, pero es una herramienta **heredada**: Microsoft empuja ahora hacia OneDrive. En un aula sin cuentas Microsoft, sigue siendo la opción más sencilla para copiar documentos a un disco externo.

---

## 4. Imagen del sistema

Una **imagen del sistema** es una copia **exacta de todo el disco** (o de las particiones necesarias para arrancar): Windows, los programas, la configuración y los datos. Al restaurarla, el equipo vuelve a **exactamente el estado de la copia**.

Es la herramienta antigua de **Copia de seguridad y restauración (Windows 7)**, que Microsoft marcó como obsoleta pero **sigue incluida** en Windows 11.

> **Captura 11-04** · `imagenes/capturas/tema11/11-04_imagen_sistema.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `control /name Microsoft.BackupAndRestoreCenter` (o abre el **Panel de control > Sistema y seguridad > Copia de seguridad y restauración (Windows 7)**). Pulsa **Crear una imagen de sistema** en el menú izquierdo.
>
> **Debe verse:** el asistente que pregunta **¿Dónde desea guardar la copia de seguridad?** con las opciones **En un disco duro**, **En uno o más DVD** o **En una ubicación de red**.

La versión de línea de comandos es `wbadmin`, con permisos de administrador:

```powershell
wbadmin start backup -backupTarget:E: -include:C: -allCritical -quiet
wbadmin get versions
```

| Opción | Descripción |
|---|---|
| `start backup` | Inicia una copia. |
| `-backupTarget:E:` | Destino de la copia (otra unidad o una ruta de red; no puede ser el disco que se copia). |
| `-include:C:` | Volúmenes que se incluyen. |
| `-allCritical` | Incluye todos los volúmenes necesarios para arrancar (EFI y recuperación), para poder restaurar un sistema completo. |
| `-quiet` | No pide confirmación. |
| `get versions` | Lista las copias disponibles. |

Para **restaurar** una imagen del sistema hay que arrancar el **entorno de recuperación** (tema 5): **Solucionar problemas > Opciones avanzadas > Recuperación de imagen del sistema**.

> **Advertencia:** La imagen del sistema **sobrescribe todo el disco** al restaurar. Los cambios hechos después de la copia se pierden. Además, es una herramienta en desuso: en equipos reales hoy se usan programas de terceros o las herramientas de la organización.

---

## 5. Puntos de restauración

### 5.1. Activar y crear puntos

La **Protección del sistema** crea **puntos de restauración**: instantáneas del estado del sistema (archivos de Windows, registro, controladores) que permiten **deshacer** una instalación o un cambio que dejó el equipo inestable. **No toca los documentos personales.**

Windows crea puntos de forma automática antes de instalar controladores, actualizaciones importantes y algunos programas. La protección **puede estar desactivada** en una instalación nueva; hay que comprobarlo.

> **Captura 11-05** · `imagenes/capturas/tema11/11-05_proteccion_sistema.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `sysdm.cpl` y pulsa Intro. Abre la pestaña **Protección del sistema**.
>
> **Debe verse:** la lista de unidades con la **Protección** (**Activado** o **Desactivado**) y los botones **Restaurar sistema**, **Configurar** y **Crear**.

Para **activar** la protección de `C:`: seleccionar la unidad, **Configurar** > **Activar protección del sistema**, y fijar el **uso máximo de disco** con el deslizador (del 3 al 10 % es habitual).

Desde PowerShell (como administrador):

```powershell
Enable-ComputerRestore -Drive "C:\"
Checkpoint-Computer -Description "Antes de instalar el programa X" -RestorePointType MODIFY_SETTINGS
Get-ComputerRestorePoint
```

| Cmdlet | Descripción |
|---|---|
| `Enable-ComputerRestore -Drive` | Activa la protección en una unidad. |
| `Checkpoint-Computer -Description` | Crea un punto de restauración con ese nombre. |
| `Get-ComputerRestorePoint` | Lista los puntos disponibles, con su número de secuencia. |
| `Restore-Computer -RestorePoint N` | Restaura el punto con ese número de secuencia (reinicia el equipo). |

> **Nota:** Por defecto, Windows solo deja crear **un punto de restauración cada 24 horas** con `Checkpoint-Computer`. Si falla el segundo, no es un error de tu comando: se cambia con el valor `SystemRestorePointCreationFrequency` del registro (en `HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SystemRestore`).

### 5.2. Restaurar el sistema

Para volver a un punto anterior: en la pestaña **Protección del sistema**, **Restaurar sistema**. El asistente enseña los puntos disponibles y permite ver **qué programas se verán afectados**.

> **Captura 11-06** · `imagenes/capturas/tema11/11-06_restaurar_sistema.png`
>
> **Cómo obtenerla:** en `sysdm.cpl > Protección del sistema`, pulsa **Restaurar sistema**, **Siguiente**, y marca **Mostrar más puntos de restauración**.
>
> **Debe verse:** la lista de puntos con **Fecha y hora**, **Descripción** y **Tipo** (Manual, Sistema, Instalar).

Antes de confirmar, el botón **Buscar programas afectados** indica qué se **eliminará** (programas instalados después del punto) y qué se **restaurará** (los que se hubieran desinstalado).

El comando directo es `rstrui.exe`. Si Windows no arranca, la misma función está en el entorno de recuperación: **Solucionar problemas > Opciones avanzadas > Restaurar sistema** (tema 5).

> **Importante:** Restaurar el sistema es **reversible**: el propio asistente crea un punto antes de aplicar la restauración. Aun así, si algo sale mal, se puede **deshacer la restauración** volviendo a abrir el asistente.

---

## 6. Unidad de recuperación

La **unidad de recuperación** es un **USB de arranque** que contiene el entorno de recuperación (WinRE, tema 5). Sirve cuando el equipo **no arranca** y tampoco puede entrar solo en la recuperación, por ejemplo si la partición de recuperación se ha dañado.

Se crea con la aplicación **Unidad de recuperación** (`RecoveryDrive.exe`), con un USB de **16 GB o más** (se borra su contenido).

> **Captura 11-07** · `imagenes/capturas/tema11/11-07_unidad_recuperacion.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `RecoveryDrive.exe` y pulsa Intro. Acepta el aviso del UAC.
>
> **Debe verse:** el asistente **Crear una unidad de recuperación** con la casilla **Copia de seguridad de los archivos del sistema en la unidad de recuperación**.

Si se marca la casilla de copia de seguridad, el USB contiene también los archivos de Windows, y permite **reinstalar** el sistema sin Internet, pero necesita más espacio.

> **Nota:** Una unidad de recuperación **sirve solo para el equipo en el que se creó** (misma versión y arquitectura). Para reparar un equipo cualquiera basta con arrancar desde la **ISO** o el USB de instalación (tema 4) y elegir **Reparar el equipo**.

---

## 7. Restablecer este equipo

**Restablecer este equipo** (*Reset this PC*) **reinstala Windows** sin necesidad de medios de instalación. Es la última opción antes de formatear, y también la forma de **dejar un equipo de fábrica** antes de regalarlo o venderlo.

> **Captura 11-08** · `imagenes/capturas/tema11/11-08_restablecer_equipo.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Sistema > Recuperación**. Pulsa **Restablecer el equipo** (no completes el proceso en un equipo real).
>
> **Debe verse:** las dos opciones **Mantener mis archivos** y **Quitarlo todo**.

| Opción | Efecto |
|---|---|
| **Mantener mis archivos** | Reinstala Windows y **conserva** los archivos personales. **Elimina** las aplicaciones y los ajustes. |
| **Quitarlo todo** | Reinstala Windows y **borra** todo, incluidos los archivos personales. Se puede añadir **Limpiar la unidad** para que los datos no sean recuperables. |

Después pregunta cómo reinstalar:

| Opción | Descripción |
|---|---|
| **Descarga de la nube** | Descarga una copia limpia de Windows desde Microsoft (varios GB). Es la más fiable. |
| **Reinstalación local** | Usa los archivos del propio equipo. Es más rápida, pero falla si están dañados. |

Si el equipo es de un fabricante, puede ofrecer además **restaurar la imagen de fábrica**, con sus programas preinstalados.

Desde la consola, el comando `systemreset -factoryreset` abre directamente el asistente.

> **Advertencia:** **Quitarlo todo** es destructivo e irreversible. Antes, haz copia de los datos, comprueba que están en un lugar seguro y, si hay BitLocker, ten la clave de recuperación a mano.

En la misma pantalla de **Recuperación**, versiones recientes ofrecen **Solucionar problemas con Windows Update** (**Reinstalar ahora**), que reinstala la versión actual de Windows **sin tocar los archivos, aplicaciones ni ajustes**, y es la opción menos invasiva para arreglar un sistema dañado.

---

## 8. Qué herramienta usar en cada caso

| Situación | Herramienta | Tema |
|---|---|---|
| Borré un archivo o lo modifiqué por error | **Historial de archivos** (Versiones anteriores) o la **Papelera** | 11 |
| Una actualización o un controlador dejó el equipo inestable | **Restaurar sistema** o **Desinstalar actualizaciones** | 11 y 5 |
| Windows se comporta mal pero arranca | `sfc /scannow` y `DISM` | 5 |
| Windows no arranca | **Reparación de inicio**, `bootrec`, `bcdboot` | 5 |
| El disco ha muerto | **Imagen del sistema** y copia de archivos, o reinstalación y restauración de copia | 11 y 4 |
| Quiero migrar a un equipo nuevo | **Copia de seguridad de Windows** (OneDrive) | 11 |
| Quiero dejar el equipo de fábrica | **Restablecer este equipo** | 11 |
| Un virus ha cifrado mis archivos | Restaurar desde una **copia que el virus no pueda alcanzar** (la «1» de la regla 3-2-1) | 11 |
| Quiero copiar una carpeta a un disco externo cada noche | Script con `robocopy` y **Programador de tareas** | 13 y 17 |

> **Recuerda:** Ninguna herramienta sustituye a una **estrategia**: qué se copia, con qué frecuencia, dónde se guarda y cómo se comprueba. Documenta la estrategia de tu centro y revisa que se cumple.
