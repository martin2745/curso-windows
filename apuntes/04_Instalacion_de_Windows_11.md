# Instalación de Windows 11

## Índice

1. [Antes de instalar](#1-antes-de-instalar)
   - [Obtener la ISO oficial](#11-obtener-la-iso-oficial)
   - [Comprobar la integridad de la ISO](#12-comprobar-la-integridad-de-la-iso)
   - [Crear un USB de instalación](#13-crear-un-usb-de-instalación)
   - [Comprobar los requisitos](#14-comprobar-los-requisitos)
2. [Fases de la instalación](#2-fases-de-la-instalación)
   - [Arrancar desde la ISO](#21-arrancar-desde-la-iso)
   - [Idioma, clave y edición](#22-idioma-clave-y-edición)
   - [Tipo de instalación y particionado](#23-tipo-de-instalación-y-particionado)
   - [Copia de archivos y reinicios](#24-copia-de-archivos-y-reinicios)
3. [Configuración inicial (OOBE)](#3-configuración-inicial-oobe)
   - [Cuenta Microsoft o cuenta local](#31-cuenta-microsoft-o-cuenta-local)
   - [Resto de pantallas](#32-resto-de-pantallas)
4. [Después de instalar](#4-después-de-instalar)
   - [Windows Update](#41-windows-update)
   - [Controladores](#42-controladores)
   - [Activación y nombre del equipo](#43-activación-y-nombre-del-equipo)
   - [Hoja de registro de la instalación](#44-hoja-de-registro-de-la-instalación)
5. [Arranque dual con Linux](#5-arranque-dual-con-linux)

---

## 1. Antes de instalar

### 1.1. Obtener la ISO oficial

Una **ISO** es un archivo que contiene una copia exacta de un disco de instalación. Microsoft la ofrece de forma gratuita en su página oficial de descargas de Windows 11, en `microsoft.com/es-es/software-download/windows11`. Hay tres opciones:

| Opción | Para qué sirve |
|---|---|
| **Asistente de instalación** | Actualizar un equipo que ya tiene Windows 10. |
| **Herramienta de creación de medios** | Crear un USB de instalación o descargar la ISO. |
| **Descargar la imagen de disco (ISO)** | Descargar la ISO directamente, sin más herramientas. Es la que se usa para máquinas virtuales. |

> **Captura 04-01** · `imagenes/capturas/tema04/04-01_descarga_iso.png`
>
> **Cómo obtenerla:** abre un navegador y entra en `microsoft.com/es-es/software-download/windows11`. Baja hasta el apartado **Descargar la imagen de disco de Windows 11 (ISO) para dispositivos x64**.
>
> **Debe verse:** el desplegable *Seleccionar descarga*, con **Windows 11 (ISO de varias ediciones)**, y el botón **Descargar ahora**.

La ISO de varias ediciones contiene Home, Pro, Education y otras; la edición instalada depende de la clave y de lo que se elija en el instalador (apartado 2.2). El idioma se elige antes de la descarga.

> **Nota:** Si el centro tiene licencias educativas o por volumen, la ISO se descarga desde el portal de la organización. Para pruebas sin licencia, está la ISO de **evaluación de Enterprise** del tema 1.

### 1.2. Comprobar la integridad de la ISO

La página de Microsoft publica la **suma de comprobación SHA-256** de cada ISO. Calcularla en tu equipo y compararla confirma que la descarga no se ha corrompido ni ha sido alterada. Se hace en PowerShell, sin permisos de administrador:

```powershell
Get-FileHash -Path "$env:USERPROFILE\Downloads\Win11_ES_x64.iso" -Algorithm SHA256
```

| Parámetro | Descripción |
|---|---|
| `-Path` | Ruta del archivo. `$env:USERPROFILE` es tu carpeta de usuario. |
| `-Algorithm` | Algoritmo de resumen (`SHA256`, `SHA1`, `MD5`). Microsoft publica SHA-256. |

> **Captura 04-02** · `imagenes/capturas/tema04/04-02_get_filehash.png`
>
> **Cómo obtenerla:** abre PowerShell (`Win + X`, luego `I`), ajusta la ruta al nombre real de la ISO descargada y ejecuta el comando. En la misma página de Microsoft hay un botón **Comprobar hash** (*Verify your download*) con el valor esperado.
>
> **Debe verse:** el campo `Hash` con 64 caracteres hexadecimales. Debe coincidir exactamente con el publicado.

> **Importante:** Si el hash no coincide, descarga la ISO de nuevo. No instales desde una imagen cuya suma de comprobación no coincida, ni desde sitios que no sean el oficial.

### 1.3. Crear un USB de instalación

Para un equipo físico hace falta un **USB de 8 GB o más** (se borrará). Hay dos formas:

| Herramienta | Notas |
|---|---|
| **Herramienta de creación de medios** de Microsoft | Oficial. Descarga la ISO y prepara el USB con un asistente. |
| **Rufus** | Programa de código abierto, de terceros. Permite elegir esquema de partición (GPT o MBR) y modo de destino (UEFI o BIOS). |

> **Advertencia:** Rufus ofrece opciones para saltarse los requisitos de Windows 11 o la cuenta Microsoft. Funcionan, pero no están soportadas por Microsoft y pueden dejar de funcionar con una actualización. No las uses en equipos de producción.

Si se prepara a mano, lo esencial es que el USB se cree en **FAT32** con esquema **GPT** si el equipo arrancará en UEFI. En máquinas virtuales no hace falta: la ISO se conecta directamente a la unidad óptica virtual (tema 2).

### 1.4. Comprobar los requisitos

Antes de instalar en un equipo real conviene comprobar que cumple los requisitos de Windows 11 (tema 2). En PowerShell **como administrador**:

```powershell
Confirm-SecureBootUEFI
Get-Tpm
```

| Comando | Qué indica |
|---|---|
| `Confirm-SecureBootUEFI` | Devuelve `True` si el arranque seguro está activo. Si falla con un error, el equipo arranca en BIOS heredado o no soporta Secure Boot. |
| `Get-Tpm` | Muestra si hay TPM (`TpmPresent`), si está listo (`TpmReady`) y su versión de fabricante. |

> **Captura 04-03** · `imagenes/capturas/tema04/04-03_get_tpm.png`
>
> **Cómo obtenerla:** abre PowerShell como administrador (`Win + X`, luego `A`) y ejecuta `Get-Tpm`. Después, pulsa `Win + R`, escribe `tpm.msc` y pulsa Intro.
>
> **Debe verse:** `TpmPresent : True` y `TpmReady : True`. En la consola `tpm.msc`, el estado **El TPM está listo para su uso** y la **Versión de especificación: 2.0**.

Microsoft ofrece también la aplicación **Comprobación de estado del PC** (*PC Health Check*), que da un informe de compatibilidad con mensajes claros.

---

## 2. Fases de la instalación

La instalación sigue siempre estas fases. En una máquina virtual con instantánea previa se puede repetir cuantas veces haga falta.

```mermaid
flowchart LR
    A["Arranque<br/>desde la ISO"] --> B["Idioma,<br/>clave y edición"] --> C["Particionado<br/>del disco"] --> D["Copia de<br/>archivos"] --> E["Reinicios"] --> F["Configuración<br/>inicial (OOBE)"] --> G["Escritorio"]
```

### 2.1. Arrancar desde la ISO

Al encender la máquina virtual con la ISO conectada, el firmware UEFI muestra el mensaje **Press any key to boot from CD or DVD...**. Hay que pulsar una tecla en pocos segundos; si no, intenta arrancar desde el disco vacío y falla.

> **Captura 04-04** · `imagenes/capturas/tema04/04-04_arranque_iso.png`
>
> **Cómo obtenerla:** enciende la máquina virtual con la ISO conectada, haz clic dentro de su ventana y pulsa una tecla en cuanto aparezca el mensaje.
>
> **Debe verse:** el mensaje *Press any key to boot from CD or DVD...* y, justo después, el logotipo de Windows y la pantalla del instalador.

> **Nota:** Si se pierde la ventana de tiempo, apaga la VM y vuelve a encenderla. Si ya hay un sistema instalado, el equipo arrancará desde el disco; para volver a la ISO hay que entrar en el menú de arranque UEFI (pulsa `Esc` justo al arrancar la VM de VirtualBox, antes de que aparezca el mensaje de arranque).

### 2.2. Idioma, clave y edición

El instalador muestra una serie de pantallas:

| Pantalla | Qué elegir |
|---|---|
| **Idioma, formato de hora y teclado** | Español (España), formato regional de España y distribución de teclado **Español**. |
| **Instalar ahora** | Pulsar el botón. |
| **Activar Windows** | Escribir la clave de producto si se tiene. Si no, **No tengo una clave de producto** (se activa después, tema 1). |
| **Seleccionar el sistema operativo** | Elegir la edición. Para el laboratorio, **Windows 11 Pro**. Solo aparece con una ISO de varias ediciones y sin clave. |
| **Avisos y términos de licencia** | Aceptar los términos del contrato (EULA). |

> **Captura 04-05** · `imagenes/capturas/tema04/04-05_seleccion_edicion.png`
>
> **Cómo obtenerla:** en el instalador, avanza hasta la pantalla **Seleccionar el sistema operativo** (tras pulsar *No tengo una clave de producto*).
>
> **Debe verse:** la lista de ediciones (Windows 11 Home, Home N, Pro, Pro N, Education…) con **Windows 11 Pro** seleccionada.

> **Importante:** La edición que elijas debe coincidir con la licencia con la que vayas a activar. Si activas con una clave de Home sobre una instalación de Pro, la activación falla.

### 2.3. Tipo de instalación y particionado

Después aparece la pregunta **¿Qué tipo de instalación quieres?**:

| Opción | Cuándo usarla |
|---|---|
| **Actualización** | Para actualizar desde Windows 10 conservando archivos y programas. Solo funciona si se ejecuta el instalador desde dentro de Windows. |
| **Personalizada: instalar solo Windows** | Para una instalación limpia. Es la que se usa. |

La pantalla siguiente, **¿Dónde quieres instalar Windows?**, lista los discos y sus particiones.

> **Captura 04-06** · `imagenes/capturas/tema04/04-06_donde_instalar.png`
>
> **Cómo obtenerla:** en el instalador, tras elegir **Personalizada: instalar solo Windows**, queda la pantalla **¿Dónde quieres instalar Windows?**.
>
> **Debe verse:** **Unidad 0, espacio sin asignar** con el tamaño del disco virtual (por ejemplo, 64,0 GB), y los botones *Nueva*, *Eliminar*, *Formatear*.

Con un disco vacío basta con seleccionar el **espacio sin asignar** y pulsar **Siguiente**. El instalador crea por sí mismo las cuatro particiones del tema 3 (EFI, MSR, Windows, Recuperación).

> **Captura 04-07** · `imagenes/capturas/tema04/04-07_particiones_creadas.png`
>
> **Cómo obtenerla:** repite la pantalla anterior en una instalación sobre un disco ya instalado, o bien, tras instalar, abre `diskmgmt.msc` (`Win + R`).
>
> **Debe verse:** las particiones **Sistema**, **Reservado**, **Principal** y **Recuperación**, según los nombres del instalador.

> **Advertencia:** Si el disco contiene particiones de otro sistema y pulsas **Formatear** o **Eliminar** sobre ellas, se pierden sus datos. En un equipo real, comprueba qué disco es antes de continuar y haz copia de seguridad.

### 2.4. Copia de archivos y reinicios

Pulsado **Siguiente**, el instalador copia archivos, instala características y controladores, y aplica actualizaciones. La máquina se **reinicia varias veces** sola.

> **Importante:** Durante los reinicios, **no** pulses ninguna tecla cuando aparezca *Press any key to boot from CD or DVD...* otra vez, para que continúe desde el disco y no vuelva a iniciar el instalador. Si se vuelve a ver la pantalla de idioma, apaga la VM, desconecta la ISO y arranca de nuevo.

---

## 3. Configuración inicial (OOBE)

Terminada la copia, comienza el **OOBE** (*Out-Of-Box Experience*), una serie de pantallas a pantalla completa para configurar el equipo la primera vez: región, teclado, red, nombre y cuenta.

### 3.1. Cuenta Microsoft o cuenta local

Windows 11 está pensado para usarse con una **cuenta Microsoft** (el correo `@outlook.com`, `@hotmail.com` o el de la organización). Ofrece sincronización de la configuración, recuperación de claves de BitLocker y activación vinculada (tema 1).

| | Cuenta Microsoft | Cuenta local |
|---|---|---|
| Inicio de sesión | Con correo y contraseña de la cuenta (o PIN, tema 8) | Con nombre y contraseña que solo existen en el equipo |
| Requiere Internet en la instalación | Sí | Según la ruta |
| Sincroniza configuración y archivos | Sí | No |
| Recuperación de contraseña | En línea | Con preguntas de seguridad o disco de restablecimiento |
| Uso recomendado | Equipos personales | Aulas, laboratorios, equipos compartidos |

Para el laboratorio suele interesar una **cuenta local**, y Microsoft ha ido dificultando esa opción en sus instalaciones. Qué funciona depende de la **compilación** (tema 1), así que hay que probar con la ISO concreta que se use.

1. **Edición Pro: unirse a un dominio.** En la pantalla de configuración, elige **Configurar para uso en el trabajo o centro educativo**, después **Opciones de inicio de sesión** y por último **Unirse a un dominio en su lugar**. Se crea una cuenta local sin tener que iniciar sesión con Microsoft.
2. **Desde el propio OOBE.** En la pantalla de conexión a la red, pulsa `Shift + F10` para abrir un símbolo del sistema y escribe `start ms-cxh:localonly`. Se abre un asistente para crear un usuario local.
3. **Instalación desatendida del hipervisor.** VirtualBox puede rellenar el usuario y la contraseña al crear la máquina (la opción que omitimos en el tema 2), lo que evita el OOBE interactivo.

> **Captura 04-08** · `imagenes/capturas/tema04/04-08_oobe_cuenta.png`
>
> **Cómo obtenerla:** durante el OOBE, en la pantalla **Vamos a agregar tu cuenta** (o **Inicia sesión**).
>
> **Debe verse:** el campo para escribir el correo de Microsoft y, según la edición y la compilación, la opción **Opciones de inicio de sesión**.

> **Advertencia:** Estos métodos no están documentados oficialmente y Microsoft los ha cambiado o retirado en versiones recientes. Si no funcionan en tu compilación, la solución es crear una cuenta Microsoft y pasarla a local después (tema 8), o usar el método de la instalación desatendida.

> **Nota:** Si usas cuenta local, anota el nombre y la contraseña en la hoja de registro (apartado 4.4). Si olvidas la contraseña de una cuenta local sin disco de restablecimiento, recuperar el acceso es complicado.

### 3.2. Resto de pantallas

| Pantalla | Qué elegir |
|---|---|
| **País o región** y **Distribución del teclado** | España y teclado Español. Se puede añadir un segundo teclado. |
| **Conectar a una red** | La red de la máquina virtual (en modo NAT aparece como Ethernet). |
| **Nombre del dispositivo** | Un nombre claro y sin espacios (por ejemplo, `WIN11-PRO-01`). Se puede cambiar después. |
| **Cómo quieres configurarlo** | Uso **personal** en equipos propios; **trabajo o centro educativo** para equipos con dominio. |
| **Cuenta** | Según el apartado 3.1. |
| **Crear PIN** | Opcional; se estudia en el tema 8. |
| **Configuración de privacidad** | Por privacidad, **desactiva** la ubicación, los datos de diagnóstico opcionales y los anuncios personalizados. |
| **Personalizar la experiencia** y **Microsoft 365** | Se pueden omitir. |

Cuando acaba, Windows prepara el escritorio y muestra el menú Inicio por primera vez.

> **Captura 04-09** · `imagenes/capturas/tema04/04-09_primer_escritorio.png`
>
> **Cómo obtenerla:** cuando el OOBE termine y aparezca el escritorio, haz la captura sin abrir ningún programa.
>
> **Debe verse:** el escritorio de Windows 11 con el fondo predeterminado, la barra de tareas centrada y el icono de la Papelera de reciclaje.

---

## 4. Después de instalar

Un Windows recién instalado no está terminado. Sigue esta lista antes de hacer la instantánea de la «máquina base».

### 4.1. Windows Update

Un sistema recién instalado desde una ISO lleva meses de retraso en parches. Hay que ponerlo al día.

> **Captura 04-10** · `imagenes/capturas/tema04/04-10_windows_update.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Windows Update**. Pulsa **Buscar actualizaciones**.
>
> **Debe verse:** la lista de actualizaciones disponibles o pendientes de reinicio, y el botón **Reiniciar ahora** o **Descargar e instalar todo**.

Repite **Buscar actualizaciones** y reinicia hasta que muestre **Estás al día**. Pueden hacer falta varias pasadas. También se puede consultar el historial desde PowerShell:

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 5
```

`Get-HotFix` lista las actualizaciones de seguridad instaladas. `Sort-Object` ordena por fecha y `Select-Object -First 5` se queda con las cinco últimas.

### 4.2. Controladores

Windows incluye controladores para casi todo el hardware común y descarga otros por Windows Update. La herramienta de referencia es el **Administrador de dispositivos**.

> **Captura 04-11** · `imagenes/capturas/tema04/04-11_administrador_dispositivos.png`
>
> **Cómo obtenerla:** pulsa `Win + X` y elige **Administrador de dispositivos**, o `Win + R` y `devmgmt.msc`.
>
> **Debe verse:** el árbol de dispositivos sin ningún icono amarillo de **advertencia**. Si aparece alguno, indica un controlador que falta.

En una máquina virtual, los controladores que faltan se instalan con las **Guest Additions** de VirtualBox (tema 2). En un equipo real, los facilita el fabricante.

> **Nota:** Con `Get-PnpDevice -Status Error` se listan desde PowerShell los dispositivos con problemas.

### 4.3. Activación y nombre del equipo

La activación (tema 1) se comprueba en **Configuración > Sistema > Activación** o con `slmgr /xpr`. Si el equipo se instaló sin nombre claro, se renombra con:

```powershell
Rename-Computer -NewName "WIN11-PRO-01" -Restart
```

El comando necesita PowerShell como administrador y reinicia el equipo.

### 4.4. Hoja de registro de la instalación

En un aula o una empresa, cada equipo tiene un **registro** que permite reproducir la instalación y encontrar fallos. Rellena una hoja como esta al terminar:

| Dato | Valor |
|---|---|
| Fecha de la instalación | |
| Nombre del equipo | |
| Edición y versión (`winver`) | |
| Origen de la ISO y SHA-256 comprobado | |
| Hipervisor, RAM, procesadores y disco | |
| Particionado resultante | |
| Tipo de cuenta (local o Microsoft) y usuario | |
| Contraseñas | Guardadas en un gestor, no en esta hoja |
| Estado de activación | |
| Actualizaciones instaladas hasta | |
| Controladores adicionales o herramientas del invitado | |
| Incidencias y su solución | |

> **Importante:** La hoja **no debe contener contraseñas en claro**. Anota el nombre del usuario y dónde se guarda la contraseña (un gestor de contraseñas, un sobre cerrado del departamento).

Después de completarla, toma una **instantánea** de la VM con el nombre `Base instalada y actualizada` (tema 2).

---

## 5. Arranque dual con Linux

Un **arranque dual** (*dual boot*) instala Windows y Linux en el mismo equipo y deja elegir cuál arrancar. Se trata aquí solo lo imprescindible; la instalación de Linux está en el apunte 00 del curso de Linux.

El orden de trabajo recomendado:

1. **Instalar primero Windows.** Windows sobrescribe el gestor de arranque, y Linux se adapta al que ya existe; al revés, es más fácil perder el arranque.
2. **Hacer sitio** para Linux: en **Administración de discos** (tema 3), **reduce** el volumen `C:` para dejar espacio sin asignar.
3. **Desactivar el inicio rápido de Windows** y, si lo hay, **BitLocker** (tema 10), antes de tocar el disco.
4. **Instalar Linux** en el espacio libre. Reutilizará la partición **EFI** existente y añadirá su gestor de arranque (GRUB).

Para desactivar el inicio rápido, que mantiene parte del sistema en un estado hibernado y puede dejar el disco bloqueado:

```powershell
powercfg /hibernate off
```

| Opción | Descripción |
|---|---|
| `/hibernate off` | Desactiva la hibernación y con ella el inicio rápido. |
| `/hibernate on` | La vuelve a activar. |

> **Captura 04-12** · `imagenes/capturas/tema04/04-12_inicio_rapido.png`
>
> **Cómo obtenerla:** abre el **Panel de control** (`Win + R`, escribe `control` e Intro), ve a **Hardware y sonido > Opciones de energía > Elegir el comportamiento de los botones de inicio/apagado** y pulsa **Cambiar la configuración actualmente no disponible**.
>
> **Debe verse:** la casilla **Activar inicio rápido (recomendado)** desmarcada.

Después, el firmware UEFI tendrá **dos entradas de arranque**: *Windows Boot Manager* y la de Linux (por ejemplo, *debian*). Se elige una u otra desde el menú de arranque del equipo, o se ordenan desde los ajustes UEFI.

> **Advertencia:** Una actualización grande de Windows puede reordenar las entradas UEFI y arrancar de nuevo directamente Windows. El arranque de Linux no se pierde, pero hay que volver a ponerlo primero. Para repararlo si falla, consulta el tema 5 y el apunte 36 del curso de Linux (secuencia de arranque).

> **Nota:** Linux guarda la hora del reloj en **UTC** y Windows en **hora local**. En un arranque dual, la hora se desajusta al cambiar de sistema. Se corrige con `timedatectl set-local-rtc 1` en Linux, o con el valor de registro `RealTimeIsUniversal` en Windows.

> **Recuerda:** Para practicar, hazlo **solo en una máquina virtual** con instantánea previa, nunca en el equipo real sin copia de seguridad completa.
