# Gestión de equipos: directivas locales, Sysprep, instalación de software y tareas programadas

## Índice

1. [Directivas de grupo locales (`gpedit.msc`)](#1-directivas-de-grupo-locales-gpeditmsc)
   - [Cómo funcionan](#11-cómo-funcionan)
   - [Ejemplos útiles](#12-ejemplos-útiles)
   - [Aplicar y comprobar](#13-aplicar-y-comprobar)
2. [Sysprep: preparar una plantilla](#2-sysprep-preparar-una-plantilla)
3. [Instalar software desde la consola: Winget y Chocolatey](#3-instalar-software-desde-la-consola-winget-y-chocolatey)
   - [Winget](#31-winget)
   - [Chocolatey](#32-chocolatey)
4. [Tareas programadas](#4-tareas-programadas)
   - [Con `schtasks`](#41-con-schtasks)
   - [Con PowerShell](#42-con-powershell)

---

## 1. Directivas de grupo locales (`gpedit.msc`)

### 1.1. Cómo funcionan

Una **directiva de grupo** (*Group Policy*, GPO) es un conjunto de ajustes de configuración que Windows aplica automáticamente. La **directiva de grupo local** afecta solo al equipo donde se edita y está disponible en las ediciones **Pro, Enterprise y Education** (no en Home).

Se abre con `Win + R` y `gpedit.msc`. Tiene dos ramas:

| Rama | Se aplica | Ejemplos |
|---|---|---|
| **Configuración del equipo** | Al **equipo**, sea cual sea el usuario. | Actualizaciones, firewall, contraseñas, directivas de seguridad. |
| **Configuración de usuario** | Al **usuario** que inicia sesión. | Aspecto del escritorio, restricciones del Panel de control. |

Cada rama tiene tres carpetas: **Configuración de software**, **Configuración de Windows** y **Plantillas administrativas** (las más numerosas, que modifican valores del registro). Cada directiva puede estar **No configurada**, **Habilitada** o **Deshabilitada**.

> **Nota:** En un dominio, las directivas de grupo se aplican desde el servidor y **prevalecen** sobre las locales. La directiva local es la de menor prioridad. El dominio queda fuera de este curso.

> **Captura 07-01** · `imagenes/capturas/tema07/07-01_gpedit.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `gpedit.msc` y pulsa Intro.
>
> **Debe verse:** el **Editor de directivas de grupo local** con las dos ramas (equipo y usuario) en el árbol.

### 1.2. Ejemplos útiles

| Objetivo | Ruta de la directiva | Valor |
|---|---|---|
| Desactivar las actualizaciones automáticas (solo laboratorio) | **Configuración del equipo > Plantillas administrativas > Componentes de Windows > Windows Update > Administrar la experiencia del usuario final > Configurar Actualizaciones automáticas** | Deshabilitada |
| No buscar en la web desde el buscador | **... > Componentes de Windows > Buscar > No permitir búsquedas en la Web** | Habilitada |
| Impedir el acceso al Panel de control | **Configuración de usuario > Plantillas administrativas > Panel de control > Prohibir el acceso al Panel de control y a Configuración del equipo** | Habilitada |
| Exigir contraseñas de 8 caracteres | **Configuración del equipo > Configuración de Windows > Configuración de seguridad > Directivas de cuenta > Directiva de contraseñas > Longitud mínima de la contraseña** | 8 |
| Bloquear la cuenta tras intentos fallidos | **... > Directivas de cuenta > Directiva de bloqueo de cuenta > Umbral de bloqueo de la cuenta** | 5 |

Para cambiar una directiva, se hace doble clic sobre ella, se elige **Habilitada** o **Deshabilitada** y se pulsa **Aplicar**.

> **Captura 07-02** · `imagenes/capturas/tema07/07-02_gpedit_directiva.png`
>
> **Cómo obtenerla:** en `gpedit.msc`, abre la directiva **Longitud mínima de la contraseña** o **Configurar Actualizaciones automáticas**.
>
> **Debe verse:** la ventana de la directiva con su estado y el texto de ayuda.

### 1.3. Aplicar y comprobar

Las directivas se aplican solas cada cierto tiempo y al reiniciar. Para forzarlo y consultarlo:

```powershell
gpupdate /force
gpresult /r
gpresult /h C:\Temp\informe.html
```

| Orden | Descripción |
|---|---|
| `gpupdate /force` | Reaplica **todas** las directivas ahora, sin esperar. |
| `gpresult /r` | Muestra en consola las directivas aplicadas al equipo y al usuario. |
| `gpresult /h archivo.html` | Genera un informe detallado en HTML. |

Algunas directivas necesitan **cerrar sesión o reiniciar** para surtir efecto.

> **Advertencia:** Una directiva mal configurada puede bloquear el acceso al equipo o a herramientas. En el laboratorio, toma una **instantánea** antes de experimentar.

---

## 2. Sysprep: preparar una plantilla

Cuando se quiere **instalar muchos equipos iguales**, se prepara uno (con el sistema actualizado, el software instalado y los ajustes aplicados) y se usa como **plantilla**. El problema es que cada instalación de Windows tiene un **identificador de seguridad único** (SID) y datos propios de la máquina: si se clona sin más, aparecen equipos con la misma identidad.

**Sysprep** (*System Preparation Tool*) **generaliza** la instalación: elimina los datos únicos del equipo (SID, nombre, controladores específicos del hardware) para que cada copia los regenere al arrancar por primera vez.

```powershell
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown
```

| Opción | Descripción |
|---|---|
| `/generalize` | Elimina la información única del equipo (SID, etc.). |
| `/oobe` | La próxima vez que arranque mostrará la configuración inicial (OOBE). |
| `/shutdown` | Apaga el equipo al terminar (recomendado en una VM, para clonarla o hacer una instantánea). |
| `/audit` | Reinicia en modo auditoría para añadir controladores o software antes del OOBE. |
| `/unattend:archivo.xml` | Aplica un archivo de respuestas para automatizar el OOBE. |

> **Recuerda:** El procedimiento completo para la plantilla de VirtualBox (qué es el SID, archivo de respuestas, instantánea y prueba) está en el tema 00, apartado 7: [Sysprep: preparar la plantilla para clonarla](./00_Instalacion_de_Windows_11.md#7-sysprep-preparar-la-plantilla-para-clonarla).

El flujo habitual con VirtualBox es: preparar la máquina, ejecutar Sysprep con `/generalize /oobe /shutdown`, **no volver a arrancarla** y **clonarla** (o exportarla) para crear los equipos nuevos. Cada clon pasa por el OOBE al encenderse.

> **Captura 07-03** · `imagenes/capturas/tema07/07-03_sysprep.png`
>
> **Cómo obtenerla:** ejecuta `sysprep.exe` desde `Win + R` (como administrador).
>
> **Debe verse:** la ventana de **Herramienta de preparación del sistema** con **Entrar en la Configuración rápida de Windows (OOBE)**, **Generalizar** y **Apagar**.

> **Advertencia:** Después de generalizar, **no arranques la máquina plantilla**: se perdería la generalización. Toma una instantánea antes de ejecutar Sysprep. Además, algunas aplicaciones de la Microsoft Store instaladas solo para un usuario pueden hacer fallar Sysprep: el registro está en `C:\Windows\System32\Sysprep\Panther`.

---

## 3. Instalar software desde la consola: Winget y Chocolatey

Instalar programas a mano, uno a uno y con asistentes, no escala. Los **gestores de paquetes** instalan, actualizan y desinstalan programas desde la consola, y permiten **automatizar** la instalación del software de una plantilla. Necesitan conexión a Internet.

### 3.1. Winget

**Winget** (*Windows Package Manager*) es el gestor oficial de Microsoft; viene incluido en Windows 11.

```powershell
winget search 7zip
winget install --id 7zip.7zip -e --silent --accept-package-agreements --accept-source-agreements
winget list
winget upgrade --all
winget uninstall --id 7zip.7zip
```

| Orden | Descripción |
|---|---|
| `winget search nombre` | Busca paquetes en el repositorio. |
| `winget install --id Id -e` | Instala el paquete con ese identificador exacto (`-e`). |
| `--silent` | Instalación sin ventanas. |
| `--accept-package-agreements` y `--accept-source-agreements` | Aceptan las licencias para que no pregunte. |
| `winget list` | Lista el software instalado. |
| `winget upgrade --all` | Actualiza todos los programas que tengan versión nueva. |
| `winget uninstall --id Id` | Desinstala el paquete. |
| `winget export -o apps.json` y `winget import -i apps.json` | Guardan y reinstalan una lista de programas: útil para equipos iguales. |

> **Captura 07-04** · `imagenes/capturas/tema07/07-04_winget.png`
>
> **Cómo obtenerla:** abre PowerShell como administrador y ejecuta `winget search 7zip` y después la instalación.
>
> **Debe verse:** la tabla de resultados y la barra de progreso de la instalación.

### 3.2. Chocolatey

**Chocolatey** es un gestor de paquetes de terceros, muy usado en administración por su gran catálogo. No viene con Windows: se instala con una orden de PowerShell que figura en su página oficial (`chocolatey.org/install`).

> **Advertencia:** El comando de instalación **descarga y ejecuta un script de Internet**. Copia la orden siempre desde la **página oficial**, léela antes de ejecutarla y úsala solo en máquinas de laboratorio o que administres tú.

Una vez instalado se usa así, siempre como administrador:

```powershell
choco install 7zip -y
choco upgrade all -y
choco list
choco uninstall 7zip -y
```

| Orden | Descripción |
|---|---|
| `choco install paquete -y` | Instala el paquete; `-y` acepta todas las preguntas. |
| `choco upgrade all -y` | Actualiza todos los paquetes instalados con Chocolatey. |
| `choco list` | Lista los paquetes instalados con Chocolatey. |
| `choco uninstall paquete -y` | Desinstala el paquete. |

| | Winget | Chocolatey |
|---|---|---|
| Origen | Microsoft | Terceros |
| Incluido en Windows 11 | Sí | No |
| Catálogo | Grande, en crecimiento | Muy grande y consolidado |
| Uso en empresas | Cada vez más | Muy extendido |

---

## 4. Tareas programadas

El **Programador de tareas** ejecuta un programa o un script **automáticamente**: a una hora, al iniciar el equipo, al iniciar sesión o cuando ocurre un evento. Es el equivalente en Windows a `cron` en Linux. Se abre con `taskschd.msc`.

> **Captura 07-05** · `imagenes/capturas/tema07/07-05_programador_tareas.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `taskschd.msc` y pulsa Intro.
>
> **Debe verse:** el **Programador de tareas** con la **Biblioteca del Programador de tareas** en el árbol.

Una tarea tiene tres partes: un **desencadenador** (cuándo), una **acción** (qué) y unas **condiciones y opciones** (con qué cuenta y con qué permisos).

### 4.1. Con `schtasks`

```powershell
schtasks /create /tn "Copia diaria" /tr "powershell.exe -NoProfile -File C:\Scripts\copia.ps1" /sc daily /st 22:00 /ru SYSTEM
schtasks /query /tn "Copia diaria"
schtasks /run /tn "Copia diaria"
schtasks /delete /tn "Copia diaria" /f
```

| Opción | Descripción |
|---|---|
| `/create` | Crea la tarea. |
| `/tn` | Nombre de la tarea. |
| `/tr` | Programa o comando que se ejecuta. |
| `/sc` | Frecuencia: `minute`, `hourly`, `daily`, `weekly`, `onstart`, `onlogon`. |
| `/st` | Hora de inicio (`HH:MM`). |
| `/ru` | Cuenta con la que se ejecuta (`SYSTEM` tiene todos los permisos). |
| `/query`, `/run`, `/delete` | Consulta, ejecuta ahora o borra la tarea. |

### 4.2. Con PowerShell

```powershell
$accion = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -File C:\Scripts\copia.ps1"
$disparador = New-ScheduledTaskTrigger -Daily -At 22:00
Register-ScheduledTask -TaskName "Copia diaria" -Action $accion -Trigger $disparador -User "SYSTEM" -RunLevel Highest

Get-ScheduledTask -TaskName "Copia diaria"
Start-ScheduledTask -TaskName "Copia diaria"
Unregister-ScheduledTask -TaskName "Copia diaria" -Confirm:$false
```

| Cmdlet | Descripción |
|---|---|
| `New-ScheduledTaskAction` | Define **qué** se ejecuta. |
| `New-ScheduledTaskTrigger` | Define **cuándo** (`-Daily`, `-Weekly`, `-AtStartup`, `-AtLogOn`). |
| `Register-ScheduledTask` | Crea la tarea con la acción y el desencadenador. |
| `Get-ScheduledTask`, `Start-ScheduledTask` | Consulta y ejecuta la tarea. |
| `Unregister-ScheduledTask` | La elimina. |

> **Nota:** Las tareas se ejecutan **aunque nadie haya iniciado sesión** si se configuran con una cuenta y su contraseña, o con `SYSTEM`. Si el script depende de una unidad de red o de la sesión del usuario, puede fallar.

> **Recuerda:** Para registrar tareas hace falta PowerShell **como administrador**. La ruta del script debe ser absoluta, y conviene probar el script a mano antes de programarlo (tema 9).
