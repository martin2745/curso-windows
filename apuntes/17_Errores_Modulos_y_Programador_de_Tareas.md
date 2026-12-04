# Errores, módulos y Programador de tareas

## Índice

1. [Por qué importa la gestión de errores](#1-por-qué-importa-la-gestión-de-errores)
2. [Tipos de error](#2-tipos-de-error)
3. [Controlar el comportamiento ante errores](#3-controlar-el-comportamiento-ante-errores)
   - [ErrorActionPreference y -ErrorAction](#31-erroractionpreference-y--erroraction)
   - [La variable $Error y $?](#32-la-variable-error-y-)
4. [try, catch y finally](#4-try-catch-y-finally)
   - [Estructura](#41-estructura)
   - [Capturar tipos de error concretos](#42-capturar-tipos-de-error-concretos)
   - [Lanzar errores propios con throw](#43-lanzar-errores-propios-con-throw)
   - [Códigos de salida del guion](#44-códigos-de-salida-del-guion)
5. [Registros (logs)](#5-registros-logs)
   - [Una función de registro](#51-una-función-de-registro)
   - [Start-Transcript](#52-start-transcript)
   - [Registrar en el Visor de eventos](#53-registrar-en-el-visor-de-eventos)
6. [Depurar guiones](#6-depurar-guiones)
7. [Módulos propios](#7-módulos-propios)
   - [Qué es un módulo](#71-qué-es-un-módulo)
   - [Crear un módulo de script](#72-crear-un-módulo-de-script)
   - [Dónde se guardan los módulos](#73-dónde-se-guardan-los-módulos)
   - [Manifiesto del módulo](#74-manifiesto-del-módulo)
   - [Documentar el módulo](#75-documentar-el-módulo)
8. [Ejecución remota](#8-ejecución-remota)
9. [El Programador de tareas](#9-el-programador-de-tareas)
   - [Conceptos](#91-conceptos)
   - [Interfaz gráfica](#92-interfaz-gráfica)
   - [Programar un guion de PowerShell](#93-programar-un-guion-de-powershell)
   - [Cuentas y permisos de una tarea](#94-cuentas-y-permisos-de-una-tarea)
   - [Cmdlets ScheduledTasks](#95-cmdlets-scheduledtasks)
   - [schtasks](#96-schtasks)
   - [Problemas habituales](#97-problemas-habituales)
10. [Ejemplo completo: copia programada con registro](#10-ejemplo-completo-copia-programada-con-registro)
11. [Equivalencias con Linux](#11-equivalencias-con-linux)
12. [Resumen](#12-resumen)

---

## 1. Por qué importa la gestión de errores

Un guion que funciona en el equipo del autor puede fallar en otro: un archivo no existe, no hay permisos, el servidor no responde, el disco está lleno. Un guion **profesional** no se limita a funcionar cuando todo va bien: debe **detectar** lo que falla, **actuar** de forma controlada y **dejar constancia** de lo ocurrido.

Esto es especialmente importante en guiones **desatendidos** (programados para ejecutarse de madrugada), donde nadie ve la pantalla. Si falla y no deja rastro, nadie se enterará.

---

## 2. Tipos de error

PowerShell distingue dos tipos de error:

| Tipo | Qué ocurre | Ejemplos |
|---|---|---|
| **No terminante** (*non-terminating*) | Se muestra el error en rojo y el guion **continúa** con lo siguiente | `Get-Item` de un archivo que no existe, `Remove-Item` sin permiso sobre un archivo de una lista |
| **Terminante** (*terminating*) | El guion **se detiene** (salvo que se capture) | `throw`, un error de sintaxis, una excepción de .NET, un `-ErrorAction Stop` |

```powershell
Get-Item C:\NoExiste.txt
Write-Host "Esta línea se ejecuta igualmente"
```

> **Importante:** Casi todos los errores de los cmdlets son **no terminantes**. Eso significa que `try / catch` **no los captura** por defecto: hay que convertirlos en terminantes con `-ErrorAction Stop` (apartado 3).

> **Captura 17-01** · `imagenes/capturas/tema17/17-01_error_no_terminante.png`
>
> **Cómo obtenerla:** ejecuta las dos líneas anteriores.
>
> **Debe verse:** el error en rojo (*No se encuentra la ruta de acceso*) y, a continuación, la línea `Esta línea se ejecuta igualmente`.

---

## 3. Controlar el comportamiento ante errores

### 3.1. ErrorActionPreference y -ErrorAction

La **acción ante errores** se controla para un comando con `-ErrorAction`, o para todo el guion con la variable `$ErrorActionPreference`.

| Valor | Comportamiento |
|---|---|
| `Continue` | Muestra el error y continúa. **Valor por defecto.** |
| `SilentlyContinue` | No muestra el error y continúa (el error sí queda en `$Error`). |
| `Stop` | Lo convierte en **terminante**: detiene el guion o salta al `catch`. |
| `Inquire` | Pregunta qué hacer. |
| `Ignore` | Lo ignora por completo (ni siquiera lo guarda en `$Error`). |

```powershell
Get-Item C:\NoExiste.txt -ErrorAction SilentlyContinue
Get-Item C:\NoExiste.txt -ErrorAction Stop
$ErrorActionPreference = "Stop"
```

> **Recuerda:** Poner `$ErrorActionPreference = "Stop"` al principio de un guion es una buena práctica: hace que **cualquier fallo detenga el guion** en lugar de seguir con datos erróneos. Combinado con `try / catch`, permite tratar los errores donde interesa.

> **Advertencia:** `-ErrorAction SilentlyContinue` oculta el error, pero **no lo soluciona**. Úsalo cuando el error sea esperado (por ejemplo, buscar un usuario que puede no existir), no para «quitar el rojo».

### 3.2. La variable $Error y $?

| Variable | Contenido |
|---|---|
| `$Error` | Lista de errores de la sesión. `$Error[0]` es el **último**. |
| `$?` | `$true` si el último comando **tuvo éxito**, `$false` si falló. |
| `$LASTEXITCODE` | Código de salida del último **programa externo** (`ping`, `robocopy`, `net`). |
| `-ErrorVariable ev` | Guarda los errores de un comando en la variable `$ev`. |

```powershell
Get-Item C:\NoExiste.txt -ErrorAction SilentlyContinue
$?
$Error[0]
$Error[0].Exception.Message
$Error[0].CategoryInfo
$Error[0].TargetObject
$Error.Clear()

ping -n 1 192.168.99.99 | Out-Null
$LASTEXITCODE
```

> **Importante:** Los programas **externos** (`ping`, `robocopy`, `net user`, `icacls`) no generan errores de PowerShell: se comprueban con `$LASTEXITCODE`. Recuerda que `robocopy` considera éxito los valores **menores de 8** (tema 13).

```powershell
net user ana abc123. /add
if ($LASTEXITCODE -ne 0) { Write-Warning "net user falló con código $LASTEXITCODE" }
```

> **Captura 17-02** · `imagenes/capturas/tema17/17-02_variable_error.png`
>
> **Cómo obtenerla:** ejecuta el primer bloque anterior.
>
> **Debe verse:** `False`, el objeto de error con su mensaje, la categoría (`ObjectNotFound`) y el objeto de destino `C:\NoExiste.txt`.

---

## 4. try, catch y finally

### 4.1. Estructura

`try / catch / finally` permite **probar** un bloque, **reaccionar** si falla y **limpiar** siempre.

```powershell
try {
    $contenido = Get-Content C:\Datos\config.txt -ErrorAction Stop
    Write-Host "Leídas $($contenido.Count) líneas"
}
catch {
    Write-Warning "No se pudo leer el archivo: $($_.Exception.Message)"
}
finally {
    Write-Host "Fin del intento"
}
```

| Bloque | Cuándo se ejecuta |
|---|---|
| `try { }` | El código que se quiere proteger. |
| `catch { }` | **Solo si** ocurre un error terminante dentro del `try`. |
| `finally { }` | **Siempre**, haya error o no (para cerrar archivos, borrar temporales…). |

Dentro del `catch`, **`$_`** (o `$PSItem`) es el **error capturado**:

| Expresión | Contenido |
|---|---|
| `$_.Exception.Message` | El texto del error. |
| `$_.Exception.GetType().FullName` | El tipo de excepción. |
| `$_.CategoryInfo.Category` | La categoría (`ObjectNotFound`, `PermissionDenied`...). |
| `$_.TargetObject` | El elemento que causó el error. |
| `$_.InvocationInfo.ScriptLineNumber` | La línea del guion donde ocurrió. |

> **Importante:** Para que `catch` capture el error de un **cmdlet**, este debe ser **terminante**: añade **`-ErrorAction Stop`** al comando dentro del `try`, o pon `$ErrorActionPreference = "Stop"` al principio. Es el fallo más frecuente: un `try / catch` que «no hace nada» porque el error era no terminante.

> **Captura 17-03** · `imagenes/capturas/tema17/17-03_try_catch.png`
>
> **Cómo obtenerla:** ejecuta el bloque `try / catch / finally` anterior sin que exista `C:\Datos\config.txt`, y después créalo con `New-Item C:\Datos\config.txt -Force` y ejecútalo de nuevo.
>
> **Debe verse:** primero el aviso con el mensaje de error y el texto `Fin del intento`; después `Leídas 0 líneas` y `Fin del intento`.

### 4.2. Capturar tipos de error concretos

Se pueden escribir **varios `catch`**, cada uno para un tipo de excepción, y uno general al final:

```powershell
try {
    Copy-Item C:\Origen\datos.xlsx D:\Copia\ -ErrorAction Stop
}
catch [System.UnauthorizedAccessException] {
    Write-Warning "Sin permisos para copiar el archivo"
}
catch [System.IO.DirectoryNotFoundException] {
    Write-Warning "La carpeta de destino no existe"
}
catch [System.IO.IOException] {
    Write-Warning "Error de entrada y salida (¿disco lleno o archivo en uso?)"
}
catch {
    Write-Warning "Error inesperado: $($_.Exception.Message)"
}
```

> **Nota:** PowerShell ejecuta **el primer `catch` que coincida**, por lo que los más específicos van **antes** que los generales. Para ver el tipo exacto de una excepción, provoca el error y consulta `$Error[0].Exception.GetType().FullName`.

### 4.3. Lanzar errores propios con throw

`throw` genera un error terminante propio, útil para **validar** y detener el guion con un mensaje claro:

```powershell
function Copiar-Datos {
    param([string]$Origen, [string]$Destino)

    if (-not (Test-Path $Origen)) {
        throw "El origen '$Origen' no existe"
    }
    if (-not (Test-Path $Destino)) {
        throw "El destino '$Destino' no existe"
    }
    Copy-Item $Origen $Destino -Recurse
}

try {
    Copiar-Datos -Origen C:\Datos -Destino Z:\Copia
}
catch {
    Write-Host "ERROR: $($_.Exception.Message)" -ForegroundColor Red
}
```

> **Nota:** Para errores no terminantes desde una función, existe `Write-Error "mensaje"`: muestra el error y deja que el guion continúe. `throw` lo detiene.

### 4.4. Códigos de salida del guion

Un guion debe informar a quien lo ejecuta (otro guion, el Programador de tareas) de si **terminó bien**. Se hace con `exit`:

```powershell
try {
    # ... trabajo ...
    exit 0
}
catch {
    Write-Error $_.Exception.Message
    exit 1
}
```

| Código | Convención |
|:-:|---|
| `0` | Éxito. |
| Distinto de 0 | Error. Cada valor puede significar un fallo diferente. |

El Programador de tareas muestra ese código en **Último resultado de ejecución** (`0x0` es éxito), y lo que lo ejecuta lo recoge con `$LASTEXITCODE`:

```powershell
powershell.exe -File .\copia.ps1
$LASTEXITCODE
```

> **Importante:** Si un guion programado falla y termina con `exit 0` (o sin `exit`), el Programador de tareas informará de **éxito** y nadie se enterará del fallo. Termina siempre con `exit 1` cuando algo salga mal.

---

## 5. Registros (logs)

Un **registro** es un archivo (o el Visor de eventos) donde el guion anota **qué hizo y qué falló**. Es la única forma de saber qué pasó en un guion desatendido.

### 5.1. Una función de registro

```powershell
$archivoLog = "C:\Logs\copia_$(Get-Date -Format 'yyyy-MM').log"
New-Item -ItemType Directory -Path (Split-Path $archivoLog) -Force | Out-Null

function Write-Log {
    param(
        [Parameter(Mandatory)][string]$Mensaje,
        [ValidateSet("INFO", "AVISO", "ERROR")][string]$Nivel = "INFO"
    )
    $linea = "{0} [{1}] {2}" -f (Get-Date -Format "yyyy-MM-dd HH:mm:ss"), $Nivel, $Mensaje
    Add-Content -Path $archivoLog -Value $linea -Encoding UTF8
    switch ($Nivel) {
        "ERROR" { Write-Host $linea -ForegroundColor Red }
        "AVISO" { Write-Host $linea -ForegroundColor Yellow }
        default { Write-Host $linea }
    }
}

Write-Log "Inicio de la copia"
Write-Log "No se encontró la carpeta Z:\Copia" -Nivel AVISO
Write-Log "Fallo al copiar el archivo" -Nivel ERROR
```

El registro queda así:

```text
2026-12-04 21:30:02 [INFO] Inicio de la copia
2026-12-04 21:30:02 [AVISO] No se encontró la carpeta Z:\Copia
2026-12-04 21:30:03 [ERROR] Fallo al copiar el archivo
```

| Buena práctica | Por qué |
|---|---|
| **Fecha y hora** en cada línea | Permite saber cuándo ocurrió. |
| **Nivel** (INFO, AVISO, ERROR) | Facilita buscar lo grave: `Select-String ERROR *.log`. |
| **Un archivo por mes o por día** | Evita registros enormes. |
| **Registrar el inicio y el fin** | Permite ver si el guion terminó. |
| **Registrar el error completo**, no solo «falló» | Incluye `$_.Exception.Message`. |
| **No registrar contraseñas** | El registro lo puede leer cualquiera con acceso al archivo. |
| **Limpiar registros antiguos** | `Get-ChildItem *.log \| Where-Object LastWriteTime -lt (Get-Date).AddDays(-90) \| Remove-Item` |

> **Captura 17-04** · `imagenes/capturas/tema17/17-04_log.png`
>
> **Cómo obtenerla:** ejecuta el bloque anterior y después `Get-Content C:\Logs\copia_*.log`.
>
> **Debe verse:** las tres líneas con fecha, nivel y mensaje; las de aviso y error, en amarillo y rojo en la ejecución.

### 5.2. Start-Transcript

`Start-Transcript` guarda **todo lo que aparece en la consola** (lo que se escribe y lo que se muestra) en un archivo, sin tener que programarlo:

```powershell
Start-Transcript -Path C:\Logs\sesion_$(Get-Date -Format 'yyyy-MM-dd_HH-mm').txt
Get-Process | Select-Object -First 3
Stop-Transcript
```

| Cmdlet | Descripción |
|---|---|
| `Start-Transcript -Path ruta` | Empieza a grabar la sesión. `-Append` añade a un archivo existente. |
| `Stop-Transcript` | Detiene la grabación. |

Es útil para **documentar** una sesión de administración y para guiones que no tienen un registro propio.

### 5.3. Registrar en el Visor de eventos

Los guiones pueden escribir en el **registro de Aplicación** del Visor de eventos (tema 12), con un **origen** propio:

```powershell
if (-not [System.Diagnostics.EventLog]::SourceExists("MisScripts")) {
    New-EventLog -LogName Application -Source "MisScripts"
}
Write-EventLog -LogName Application -Source "MisScripts" -EntryType Information -EventId 1000 -Message "Copia terminada correctamente"
Write-EventLog -LogName Application -Source "MisScripts" -EntryType Error -EventId 1001 -Message "La copia ha fallado"
Get-WinEvent -FilterHashtable @{ LogName = "Application"; ProviderName = "MisScripts" } -MaxEvents 5
```

| Elemento | Descripción |
|---|---|
| `New-EventLog` | Registra el origen (necesita administrador). |
| `-EntryType` | `Information`, `Warning` o `Error`. |
| `-EventId` | Número que se elige para clasificar el suceso. |

> **Nota:** `New-EventLog` y `Write-EventLog` existen en **Windows PowerShell 5.1**, pero **no en PowerShell 7**. Es una de las diferencias entre ambas versiones.

> **Captura 17-05** · `imagenes/capturas/tema17/17-05_visor_eventos.png`
>
> **Cómo obtenerla:** ejecuta el bloque anterior y abre el **Visor de eventos** (`eventvwr.msc`) en **Registros de Windows > Aplicación**. Filtra por el origen `MisScripts`.
>
> **Debe verse:** los dos eventos (Información, id 1000 y Error, id 1001) con el mensaje y el origen `MisScripts`.

---

## 6. Depurar guiones

Cuando un guion no hace lo que debe, hay varias formas de encontrar el fallo:

| Técnica | Cómo | Para qué |
|---|---|---|
| **Mensajes** | `Write-Host "Valor de x: $x"` | La forma más sencilla de ver qué pasa. |
| **`-Verbose`** | `Write-Verbose` y ejecutar con `-Verbose` | Mensajes de seguimiento que se activan a voluntad. |
| **`Set-PSDebug -Trace 1`** | Muestra cada línea antes de ejecutarla | Seguimiento rápido. Se desactiva con `Set-PSDebug -Off`. |
| **`Set-StrictMode -Version Latest`** | Al principio del guion | Da error al usar una variable **sin definir** o con nombre mal escrito. |
| **Puntos de interrupción** | `Set-PSBreakpoint -Script .\guion.ps1 -Line 10`; o `F9` en ISE y VS Code | Detiene el guion en una línea para inspeccionar las variables. |
| **Ejecución paso a paso** | `F10` y `F11` en ISE y VS Code | Avanza línea a línea. |
| **`$Error[0]`** | Después de un fallo | Detalle completo del último error. |
| **`Get-Variable`** | En un punto de interrupción | Valor de todas las variables. |

```powershell
Set-StrictMode -Version Latest
$total = 5
Write-Host $totl
```

Con `Set-StrictMode`, la tercera línea da un **error** (`$totl` no está definida). Sin él, escribiría una línea vacía y el fallo pasaría desapercibido.

> **Importante:** Pon `Set-StrictMode -Version Latest` y `$ErrorActionPreference = "Stop"` al principio de los guiones de producción: detectan muchos errores de escritura y evitan que el guion siga trabajando con datos incorrectos.

> **Captura 17-06** · `imagenes/capturas/tema17/17-06_depuracion.png`
>
> **Cómo obtenerla:** abre un guion de varias líneas en **ISE**, pulsa `F9` sobre una línea para poner un punto de interrupción y ejecútalo con `F5`.
>
> **Debe verse:** la línea resaltada en rojo (punto de interrupción), la ejecución detenida (amarillo) y en la consola el prompt `[DBG]:`.

---

## 7. Módulos propios

### 7.1. Qué es un módulo

Un **módulo** es un paquete de funciones relacionadas que se **instala, carga y comparte** como si fuesen cmdlets. Es el paso natural cuando una colección de funciones (apartado 6.6 del tema 16) crece.

| | Guion `.ps1` | Módulo `.psm1` |
|---|---|---|
| Se ejecuta | Haciéndolo explícitamente | Se **importa** y deja disponibles sus funciones |
| Contiene | Una tarea | Varias funciones relacionadas |
| Se localiza | Por su ruta | **Automáticamente** por su nombre (si está en una ruta de módulos) |
| Ayuda | Con comentarios | `Get-Help` de cada función |

### 7.2. Crear un módulo de script

Un módulo de script es un archivo **`.psm1`** con funciones. Ejemplo `AdminAula.psm1`:

```powershell
function Get-InfoDisco {
    [CmdletBinding()]
    param([string]$Unidad = "C")
    $v = Get-Volume -DriveLetter $Unidad
    [pscustomobject]@{
        Unidad  = $Unidad
        TotalGB = [math]::Round($v.Size / 1GB, 1)
        LibreGB = [math]::Round($v.SizeRemaining / 1GB, 1)
    }
}

function New-UsuarioAula {
    [CmdletBinding(SupportsShouldProcess)]
    param(
        [Parameter(Mandatory)][string]$Nombre,
        [string]$Grupo = "Alumnos"
    )
    $clave = ConvertTo-SecureString "abc123." -AsPlainText -Force
    if ($PSCmdlet.ShouldProcess($Nombre, "Crear usuario")) {
        New-LocalUser -Name $Nombre -Password $clave -PasswordNeverExpires | Out-Null
        Add-LocalGroupMember -Group $Grupo -Member $Nombre
    }
}

function Write-LogAula {
    param([string]$Mensaje)
    Add-Content "C:\Logs\aula.log" "$(Get-Date -Format 's') $Mensaje"
}

Export-ModuleMember -Function Get-InfoDisco, New-UsuarioAula
```

| Elemento | Descripción |
|---|---|
| `AdminAula.psm1` | El archivo del módulo. |
| `Export-ModuleMember -Function ...` | Indica qué funciones son **públicas**. `Write-LogAula` queda **privada**: solo la usan las demás funciones del módulo. |

Se prueba importándolo por su ruta:

```powershell
Import-Module C:\Scripts\AdminAula\AdminAula.psm1 -Force
Get-Command -Module AdminAula
Get-InfoDisco
Get-Help New-UsuarioAula -Examples
Remove-Module AdminAula
```

> **Nota:** `-Force` recarga el módulo si ya estaba cargado, lo que es necesario después de **modificar** el archivo mientras se desarrolla.

### 7.3. Dónde se guardan los módulos

PowerShell busca los módulos por nombre en las rutas de `$env:PSModulePath`:

```powershell
$env:PSModulePath -split ";"
```

| Ruta | Alcance |
|---|---|
| `C:\Users\<usuario>\Documents\WindowsPowerShell\Modules` | Solo el **usuario actual**. No necesita administrador. |
| `C:\Program Files\WindowsPowerShell\Modules` | **Todos los usuarios**. Necesita administrador. |
| `C:\Windows\System32\WindowsPowerShell\v1.0\Modules` | Módulos del propio Windows. **No tocar.** |

Un módulo debe estar en una **carpeta con su mismo nombre**:

```text
C:\Users\admin\Documents\WindowsPowerShell\Modules\
    AdminAula\
        AdminAula.psm1
        AdminAula.psd1
```

```powershell
$destino = "$HOME\Documents\WindowsPowerShell\Modules\AdminAula"
New-Item -ItemType Directory -Path $destino -Force | Out-Null
Copy-Item C:\Scripts\AdminAula\* $destino
Get-Module -ListAvailable AdminAula
Get-InfoDisco
```

Una vez ahí, el módulo se **carga automáticamente** al usar cualquiera de sus funciones exportadas, sin `Import-Module`.

> **Captura 17-07** · `imagenes/capturas/tema17/17-07_modulo_propio.png`
>
> **Cómo obtenerla:** crea `AdminAula.psm1`, cópialo a la carpeta de módulos del usuario y ejecuta `Get-Module -ListAvailable AdminAula`, `Get-Command -Module AdminAula` y `Get-InfoDisco`.
>
> **Debe verse:** el módulo listado, las dos funciones exportadas y el objeto con `Unidad`, `TotalGB` y `LibreGB`.

### 7.4. Manifiesto del módulo

El **manifiesto** (`.psd1`) describe el módulo: versión, autor, requisitos y qué exporta. Se genera con:

```powershell
New-ModuleManifest -Path "$destino\AdminAula.psd1" -RootModule "AdminAula.psm1" -ModuleVersion "1.0.0" -Author "IES Monte da Vila" -Description "Funciones de administración del aula" -PowerShellVersion "5.1" -FunctionsToExport "Get-InfoDisco", "New-UsuarioAula"
Test-ModuleManifest "$destino\AdminAula.psd1"
```

| Parámetro | Descripción |
|---|---|
| `-RootModule` | El `.psm1` principal. |
| `-ModuleVersion` | Versión del módulo (para actualizaciones y dependencias). |
| `-FunctionsToExport` | Lista de funciones públicas. **Mejor que `*`**, porque acelera la carga. |
| `-PowerShellVersion` | Versión mínima necesaria. |
| `-RequiredModules` | Otros módulos de los que depende. |

### 7.5. Documentar el módulo

Cada función se documenta con **ayuda basada en comentarios** (tema 15, apartado 2.4), que se muestra con `Get-Help`:

```powershell
function Get-InfoDisco {
    <#
    .SYNOPSIS
    Devuelve el espacio total y libre de una unidad.
    .PARAMETER Unidad
    Letra de la unidad (por defecto, C).
    .EXAMPLE
    Get-InfoDisco -Unidad D
    #>
    [CmdletBinding()]
    param([string]$Unidad = "C")
    # ...
}
```

> **Recuerda:** Un módulo bien documentado se usa como cualquier cmdlet: `Get-Help Get-InfoDisco -Examples`.

---

## 8. Ejecución remota

Con **PowerShell Remoting** (basado en **WinRM**), se ejecutan comandos en **otros equipos** sin iniciar sesión en ellos. Es la base de la administración de muchos equipos a la vez.

En el equipo **destino**, se habilita (como administrador):

```powershell
Enable-PSRemoting -Force
```

| Qué hace `Enable-PSRemoting` | Detalle |
|---|---|
| Inicia y configura el servicio **WinRM** | Escucha en el puerto **5985** (HTTP). |
| Crea una excepción en el cortafuegos | Solo funciona si la red es **Privada** (tema 9). |
| Registra los puntos de conexión | Para aceptar sesiones remotas. |

Desde el equipo **origen**:

```powershell
Test-WSMan SERVIDOR
Invoke-Command -ComputerName SERVIDOR -ScriptBlock { Get-Service Spooler } -Credential SERVIDOR\admin
Enter-PSSession -ComputerName SERVIDOR -Credential SERVIDOR\admin
```

| Comando | Descripción |
|---|---|
| `Test-WSMan` | Comprueba que el destino acepta conexiones remotas. |
| `Invoke-Command -ComputerName x -ScriptBlock { ... }` | Ejecuta un **bloque** de código en el equipo remoto y devuelve el resultado. |
| `Enter-PSSession` | Abre una consola **interactiva** en el equipo remoto (se sale con `Exit-PSSession`). |
| `-Credential` | Credenciales con las que se conecta. |

Para equipos que **no están en un dominio** (como las VM del laboratorio), el cliente debe confiar en el destino:

```powershell
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "192.168.56.10" -Force
Enter-PSSession -ComputerName 192.168.56.10 -Credential SERVIDOR\admin
```

> **Advertencia:** `TrustedHosts` desactiva la comprobación de identidad del destino y las credenciales viajan sin cifrar en HTTP cuando no hay dominio. Solo se hace en el laboratorio. En producción se usa **HTTPS** o un **dominio** con Kerberos. Nunca pongas `*`.

> **Captura 17-08** · `imagenes/capturas/tema17/17-08_enter_pssession.png`
>
> **Cómo obtenerla:** con las VM `SERVIDOR` y `CLIENTE` del tema 9, ejecuta `Enable-PSRemoting -Force` en `SERVIDOR`, el `Set-Item ... TrustedHosts` en `CLIENTE` y después `Enter-PSSession -ComputerName 192.168.56.10 -Credential SERVIDOR\admin`.
>
> **Debe verse:** el prompt cambia a `[192.168.56.10]: PS C:\Users\admin\Documents>`, y `hostname` devuelve `SERVIDOR`.

> **Nota:** Si el cliente es de la red Privada y falla con *WinRM no puede procesar la solicitud*, comprueba que **el perfil de red del servidor sea Privado**: con perfil Público `Enable-PSRemoting` falla salvo que se use `-SkipNetworkProfileCheck`.

---

## 9. El Programador de tareas

### 9.1. Conceptos

El **Programador de tareas** (*Task Scheduler*) ejecuta programas y guiones **automáticamente**: a una hora, cada día, al iniciar el equipo, al iniciar sesión o cuando ocurre un suceso. Es el equivalente de `cron` y `systemd timers` en Linux.

Una **tarea** tiene cuatro partes:

| Parte | Pregunta | Ejemplos |
|---|---|---|
| **Desencadenador** (*trigger*) | **¿Cuándo?** | Diario a las 02:00; al iniciar el equipo; al iniciar sesión; semanal; cuando ocurra el evento 7036 |
| **Acción** (*action*) | **¿Qué?** | Ejecutar `powershell.exe -File copia.ps1`; mostrar un mensaje |
| **Condiciones** | **¿En qué situación?** | Solo si el equipo está con corriente; solo si hay red; solo si está inactivo |
| **Configuración** | **¿Cómo se comporta?** | Ejecutar lo antes posible si se perdió; reintentar si falla; detener si dura más de 1 hora |

Y además, **la cuenta** con la que se ejecuta (apartado 9.4).

### 9.2. Interfaz gráfica

Se abre con `Win + R`, `taskschd.msc`, o buscando **Programador de tareas** en Inicio.

> **Captura 17-09** · `imagenes/capturas/tema17/17-09_taskschd.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `taskschd.msc` y pulsa Intro.
>
> **Debe verse:** el panel izquierdo con **Biblioteca del Programador de tareas**, el central con la lista de tareas (nombre, estado, desencadenadores, última ejecución, último resultado) y el derecho con las acciones.

Para crear una tarea hay dos asistentes: **Crear tarea básica** (sencillo) y **Crear tarea...** (completo, con todas las opciones). Se recomienda **Crear tarea...**.

**Crear una tarea, paso a paso:**

1. En el panel derecho, pulsa **Crear tarea...**
2. Pestaña **General**: escribe el **Nombre** (`Copia diaria`) y la descripción. Elige la cuenta (apartado 9.4) y marca **Ejecutar con los privilegios más altos** si hace falta ser administrador.
3. Pestaña **Desencadenadores** > **Nuevo...**: elige **Diariamente**, la hora (`02:00`) y pulsa **Aceptar**.
4. Pestaña **Acciones** > **Nueva...**: **Iniciar un programa**. En **Programa o script**: `powershell.exe`. En **Agregar argumentos**: `-NoProfile -ExecutionPolicy Bypass -File "C:\Scripts\copia.ps1"`.
5. Pestaña **Condiciones**: desmarca **Iniciar la tarea solo si el equipo está conectado a la corriente alterna** si es un portátil que debe ejecutarla siempre.
6. Pestaña **Configuración**: marca **Ejecutar la tarea lo antes posible si se pasó la hora programada** y **Si la tarea ya se está ejecutando: no iniciar una nueva instancia**.
7. Pulsa **Aceptar**. Si la tarea corre con otra cuenta, pedirá su contraseña.

> **Captura 17-10** · `imagenes/capturas/tema17/17-10_crear_tarea_general.png`
>
> **Cómo obtenerla:** en el Programador de tareas, **Crear tarea...** y pestaña **General** con los datos del paso 2.
>
> **Debe verse:** el nombre, las opciones de cuenta (**Ejecutar tanto si el usuario inició sesión como si no**) y **Ejecutar con los privilegios más altos**.

> **Captura 17-11** · `imagenes/capturas/tema17/17-11_crear_tarea_accion.png`
>
> **Cómo obtenerla:** pestaña **Acciones** > **Nueva...** con los datos del paso 4.
>
> **Debe verse:** **Iniciar un programa**, `powershell.exe` y los argumentos con `-File` y la ruta del guion.

Para **probar** la tarea sin esperar a la hora, se selecciona en la lista y se pulsa **Ejecutar** en el panel derecho. En la pestaña **Historial** (hay que activarla en **Acción > Habilitar el historial de todas las tareas**) se ven los sucesos de cada ejecución.

> **Captura 17-12** · `imagenes/capturas/tema17/17-12_tarea_ejecutada.png`
>
> **Cómo obtenerla:** selecciona la tarea `Copia diaria`, pulsa **Ejecutar** y actualiza la vista con `F5`.
>
> **Debe verse:** el estado **En ejecución** o **Listo**, la **Hora de la última ejecución** y **Último resultado de ejecución** con `(0x0)`.

### 9.3. Programar un guion de PowerShell

La acción correcta para ejecutar un `.ps1`:

| Campo | Valor |
|---|---|
| **Programa o script** | `powershell.exe` (o la ruta completa `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`) |
| **Argumentos** | `-NoProfile -ExecutionPolicy Bypass -File "C:\Scripts\copia.ps1"` |
| **Iniciar en** | `C:\Scripts` (para que las rutas relativas funcionen) |

> **Importante:** Pon la ruta del guion **entre comillas** si tiene espacios, y usa **rutas absolutas** dentro del guion (o `$PSScriptRoot`). En una tarea programada, la carpeta actual **no es** la del guion.

> **Advertencia:** `-ExecutionPolicy Bypass` evita que la política bloquee el guion, pero también significa que **cualquiera que pueda modificar ese archivo puede hacer que se ejecute con los privilegios de la tarea**. Protege la carpeta del guion con permisos NTFS (tema 8): que solo `Administradores` pueda escribir.

### 9.4. Cuentas y permisos de una tarea

La **cuenta** con la que se ejecuta determina lo que la tarea puede hacer:

| Opción | Efecto | Cuándo |
|---|---|---|
| **Ejecutar solo cuando el usuario haya iniciado sesión** | Se ejecuta en el escritorio del usuario. Puede mostrar ventanas. | Tareas interactivas |
| **Ejecutar tanto si el usuario inició sesión como si no** | Se ejecuta en segundo plano, **sin ventana**. Necesita guardar la contraseña. | Tareas desatendidas |
| **SYSTEM** (`NT AUTHORITY\SYSTEM`) | Control total del equipo local, **sin acceso a la red con credenciales de usuario**. Sin contraseña. | Mantenimiento local |
| **Cuenta de servicio dedicada** | Solo los permisos mínimos que necesita. | Lo recomendado en entornos reales |
| **Ejecutar con los privilegios más altos** | Token completo (sin filtrar por el UAC). | Si el guion necesita ser administrador |

> **Advertencia:** Una tarea que se ejecuta como **SYSTEM** puede hacer **cualquier cosa** en el equipo. Si el guion que lanza puede ser modificado por usuarios, es una vía de **escalada de privilegios**. Aplica el **principio de mínimo privilegio**: la cuenta con menos permisos que permita hacer el trabajo.

> **Nota:** Una tarea que se ejecuta como SYSTEM **no ve las unidades de red** (`Z:`) de los usuarios: usa rutas UNC (`\\SERVIDOR\Copias`) con credenciales explícitas, o una cuenta de usuario.

### 9.5. Cmdlets ScheduledTasks

El módulo **ScheduledTasks** permite crear y gestionar tareas desde PowerShell, lo que permite **automatizar su despliegue** en muchos equipos.

```powershell
$accion = New-ScheduledTaskAction -Execute "powershell.exe" -Argument '-NoProfile -ExecutionPolicy Bypass -File "C:\Scripts\copia.ps1"' -WorkingDirectory "C:\Scripts"
$disparador = New-ScheduledTaskTrigger -Daily -At 2:00AM
$config = New-ScheduledTaskSettingsSet -StartWhenAvailable -ExecutionTimeLimit (New-TimeSpan -Hours 1) -MultipleInstances IgnoreNew
$principal = New-ScheduledTaskPrincipal -UserId "SYSTEM" -LogonType ServiceAccount -RunLevel Highest

Register-ScheduledTask -TaskName "Copia diaria" -Action $accion -Trigger $disparador -Settings $config -Principal $principal -Description "Copia de C:\Datos a D:\Copia"
```

| Cmdlet | Descripción |
|---|---|
| `New-ScheduledTaskAction` | Define **qué** se ejecuta. |
| `New-ScheduledTaskTrigger` | Define **cuándo**: `-Daily`, `-Weekly -DaysOfWeek Monday`, `-AtStartup`, `-AtLogOn`, `-Once -At ...`. |
| `New-ScheduledTaskSettingsSet` | Define el **comportamiento**. |
| `New-ScheduledTaskPrincipal` | Define **con qué cuenta**. `-RunLevel Highest` = privilegios más altos. |
| `Register-ScheduledTask` | **Crea** la tarea. |
| `Get-ScheduledTask` | Lista las tareas. |
| `Get-ScheduledTaskInfo` | Última ejecución y último resultado. |
| `Start-ScheduledTask` / `Stop-ScheduledTask` | Ejecuta o detiene ahora. |
| `Disable-ScheduledTask` / `Enable-ScheduledTask` | Deshabilita o habilita. |
| `Unregister-ScheduledTask -Confirm:$false` | **Elimina** la tarea. |
| `Set-ScheduledTask` | Modifica una tarea existente. |
| `Export-ScheduledTask` | Exporta la definición como XML. |

```powershell
Get-ScheduledTask -TaskName "Copia diaria"
Start-ScheduledTask -TaskName "Copia diaria"
Get-ScheduledTaskInfo -TaskName "Copia diaria" | Select-Object LastRunTime, LastTaskResult, NextRunTime
Get-ScheduledTask | Where-Object { $_.State -ne "Disabled" -and $_.TaskPath -eq "\" } | Select-Object TaskName, State
Unregister-ScheduledTask -TaskName "Copia diaria" -Confirm:$false
```

> **Importante:** `LastTaskResult` igual a `0` es éxito. Un valor como `267011` (`0x41303`) significa que la tarea **aún no se ha ejecutado**, y `2147942402` (`0x80070002`) que **no se encontró el archivo** (ruta incorrecta del programa o del guion).

> **Captura 17-13** · `imagenes/capturas/tema17/17-13_register_scheduledtask.png`
>
> **Cómo obtenerla:** en PowerShell **como administrador**, ejecuta el bloque de `Register-ScheduledTask` y después `Get-ScheduledTask -TaskName "Copia diaria"` y `Get-ScheduledTaskInfo -TaskName "Copia diaria"`.
>
> **Debe verse:** la tarea `Copia diaria` en estado **Ready** (Listo) y los datos de su próxima ejecución. Después de `Start-ScheduledTask`, `LastTaskResult` en `0`.

### 9.6. schtasks

`schtasks.exe` es la herramienta clásica de CMD para lo mismo. Sigue siendo útil porque funciona en cualquier versión de Windows y en archivos `.bat` antiguos.

```cmd
schtasks /create /tn "Copia diaria" /tr "powershell.exe -NoProfile -File C:\Scripts\copia.ps1" /sc daily /st 02:00 /ru SYSTEM /rl HIGHEST
schtasks /query /tn "Copia diaria" /v /fo list
schtasks /run /tn "Copia diaria"
schtasks /delete /tn "Copia diaria" /f
```

| Opción | Descripción |
|---|---|
| `/create` | Crea una tarea. |
| `/tn` | Nombre de la tarea (*task name*). |
| `/tr` | Programa y argumentos que se ejecutan (*task run*). |
| `/sc` | Frecuencia: `minute`, `hourly`, `daily`, `weekly`, `monthly`, `onstart`, `onlogon`. |
| `/st` | Hora de inicio (HH:mm). |
| `/ru` | Cuenta con la que se ejecuta (`SYSTEM` o un usuario). |
| `/rl HIGHEST` | Privilegios más altos. |
| `/query` | Consulta tareas (`/v` detallado, `/fo` formato). |
| `/run` | Ejecuta ahora. |
| `/delete /f` | Elimina sin confirmación. |

### 9.7. Problemas habituales

| Síntoma | Causa probable | Solución |
|---|---|---|
| Resultado `0x80070002` | No se encuentra el programa o el guion | Ruta absoluta y entre comillas |
| Resultado `0x1` | El guion devolvió error | Revisa el registro del guion; `exit 1` |
| La tarea parece ejecutarse pero no hace nada | Se ejecuta con otra cuenta sin permisos o sin acceso a la ruta | Prueba el guion con esa cuenta (`runas`) |
| No ve `Z:` | Las unidades de red son **por usuario** y por sesión | Usa rutas UNC |
| No se ejecuta con el equipo apagado | La tarea necesita el equipo encendido | Marca **Ejecutar lo antes posible si se pasó la hora** |
| La tarea no corre sin sesión iniciada | Marcada «solo cuando el usuario haya iniciado sesión» | Cambia a «tanto si ha iniciado sesión como si no» |
| Error de contraseña al guardar | La cuenta no tiene contraseña, o la política impide guardarla | Usa SYSTEM o una cuenta con contraseña |
| Muestra `-ExecutionPolicy` bloqueado | Una directiva de grupo la fija | Firma el guion o ajusta la política |
| Se acumulan instancias | La tarea tarda más que el intervalo | **No iniciar una nueva instancia** y límite de tiempo |

> **Nota:** Para depurar, ejecuta el guion **manualmente con la misma cuenta y los mismos argumentos** que la tarea. Con `runas /user:... cmd` o `psexec -s -i powershell` (para SYSTEM) se reproduce el entorno. Y revisa el **historial** de la tarea y el **registro** del propio guion.

---

## 10. Ejemplo completo: copia programada con registro

Un guion que reúne **parámetros, errores, registro, código de salida y programación**. Hace una copia de una carpeta, la comprime con fecha, limpia las antiguas y deja constancia.

Archivo `C:\Scripts\copia.ps1`:

```powershell
<#
.SYNOPSIS
Comprime una carpeta con fecha en un destino y borra las copias antiguas.
.PARAMETER Origen
Carpeta que se copia.
.PARAMETER Destino
Carpeta donde se guardan los .zip.
.PARAMETER Dias
Días que se conservan las copias.
.EXAMPLE
.\copia.ps1 -Origen C:\Datos -Destino D:\Copias -Dias 14
#>
[CmdletBinding()]
param(
    [Parameter(Mandatory)][ValidateScript({ Test-Path $_ -PathType Container })][string]$Origen,
    [Parameter(Mandatory)][string]$Destino,
    [ValidateRange(1, 3650)][int]$Dias = 14
)

Set-StrictMode -Version Latest
$ErrorActionPreference = "Stop"

$logDir = "C:\Logs"
$log = Join-Path $logDir ("copia_{0}.log" -f (Get-Date -Format "yyyy-MM"))
New-Item -ItemType Directory -Path $logDir -Force | Out-Null

function Write-Log {
    param([string]$Mensaje, [ValidateSet("INFO", "AVISO", "ERROR")][string]$Nivel = "INFO")
    Add-Content -Path $log -Value ("{0} [{1}] {2}" -f (Get-Date -Format "yyyy-MM-dd HH:mm:ss"), $Nivel, $Mensaje) -Encoding UTF8
}

try {
    Write-Log "Inicio de la copia de $Origen"

    New-Item -ItemType Directory -Path $Destino -Force | Out-Null
    $zip = Join-Path $Destino ("copia_{0}.zip" -f (Get-Date -Format "yyyy-MM-dd_HH-mm"))
    Compress-Archive -Path (Join-Path $Origen "*") -DestinationPath $zip
    $mb = [math]::Round((Get-Item $zip).Length / 1MB, 1)
    Write-Log "Creado $zip ($mb MB)"

    $limite = (Get-Date).AddDays(-$Dias)
    $viejas = Get-ChildItem -Path $Destino -Filter "copia_*.zip" -File | Where-Object LastWriteTime -lt $limite
    foreach ($v in $viejas) {
        Remove-Item -LiteralPath $v.FullName
        Write-Log "Borrada copia antigua $($v.Name)" -Nivel AVISO
    }

    Write-Log "Copia terminada correctamente"
    exit 0
}
catch {
    Write-Log "FALLO: $($_.Exception.Message)" -Nivel ERROR
    exit 1
}
```

Y su programación **cada noche a las 02:00**, con la cuenta SYSTEM:

```powershell
$arg = '-NoProfile -ExecutionPolicy Bypass -File "C:\Scripts\copia.ps1" -Origen "C:\Datos" -Destino "D:\Copias" -Dias 14'
$accion = New-ScheduledTaskAction -Execute "powershell.exe" -Argument $arg -WorkingDirectory "C:\Scripts"
$disparador = New-ScheduledTaskTrigger -Daily -At 2:00AM
$config = New-ScheduledTaskSettingsSet -StartWhenAvailable -MultipleInstances IgnoreNew
$principal = New-ScheduledTaskPrincipal -UserId "SYSTEM" -LogonType ServiceAccount -RunLevel Highest
Register-ScheduledTask -TaskName "Copia nocturna" -Action $accion -Trigger $disparador -Settings $config -Principal $principal
Start-ScheduledTask -TaskName "Copia nocturna"
Get-Content "C:\Logs\copia_$(Get-Date -Format 'yyyy-MM').log"
```

| Elemento | Qué aporta |
|---|---|
| `Set-StrictMode` y `$ErrorActionPreference = "Stop"` | Cualquier fallo o variable mal escrita detiene el guion. |
| `try / catch` con `exit 1` | El Programador de tareas ve el **error**. |
| `Write-Log` | Deja constancia de cada paso. |
| `-LiteralPath` en `Remove-Item` | Borra solo ese archivo exacto. |
| Parámetros validados | Falla al principio si el origen no existe. |
| `-StartWhenAvailable` | Si el equipo estaba apagado a las 02:00, se ejecuta al volver. |
| `-MultipleInstances IgnoreNew` | No se solapa con una ejecución anterior. |

> **Captura 17-14** · `imagenes/capturas/tema17/17-14_copia_programada.png`
>
> **Cómo obtenerla:** crea `C:\Datos` con algún archivo y `D:\Copias` si tienes otro disco (o usa `C:\Copias`). Guarda el guion, registra la tarea y ejecútala. Muestra el registro y la carpeta de destino.
>
> **Debe verse:** el log con *Inicio*, *Creado ... .zip* y *Copia terminada correctamente*, y el `.zip` en la carpeta de destino.

> **Captura 17-15** · `imagenes/capturas/tema17/17-15_copia_error.png`
>
> **Cómo obtenerla:** ejecuta `.\copia.ps1 -Origen C:\NoExiste -Destino C:\Copias`.
>
> **Debe verse:** el error de validación del parámetro, antes de hacer nada; y, con un origen válido pero un destino inválido (por ejemplo, `Q:\Copias`), la línea `[ERROR] FALLO:` en el registro y `$LASTEXITCODE` igual a `1`.

---

## 11. Equivalencias con Linux

| Concepto | Linux | Windows |
|---|---|---|
| Programar tareas | `cron`, `crontab -e` | Programador de tareas, `Register-ScheduledTask` |
| Tareas con más control | `systemd` timers | Programador de tareas (desencadenadores por evento) |
| Ver las tareas | `crontab -l`, `systemctl list-timers` | `Get-ScheduledTask`, `taskschd.msc` |
| Ejecutar una vez | `at` | `New-ScheduledTaskTrigger -Once` |
| Registros | `/var/log`, `journalctl`, `logger` | Visor de eventos, `Write-EventLog`, `Get-WinEvent` |
| Captura de la sesión | `script` | `Start-Transcript` |
| Gestión de errores | `set -e`, `trap`, `$?` | `$ErrorActionPreference`, `try / catch`, `$?` |
| Código de salida | `exit N`, `$?` | `exit N`, `$LASTEXITCODE` |
| Depurar | `bash -x`, `set -x` | `Set-PSDebug -Trace 1`, puntos de interrupción |
| Variables sin definir | `set -u` | `Set-StrictMode -Version Latest` |
| Biblioteca de funciones | `source archivo.sh` | Módulo `.psm1` |
| Ejecución remota | `ssh usuario@host comando` | `Invoke-Command`, `Enter-PSSession` |

---

## 12. Resumen

| Concepto | Resumen |
|---|---|
| Error terminante / no terminante | Los cmdlets suelen dar no terminantes: `try / catch` solo captura los terminantes. |
| `-ErrorAction Stop` | Convierte un error en terminante para capturarlo. |
| `$ErrorActionPreference = "Stop"` | Detiene el guion en cualquier error. Buena práctica. |
| `try / catch / finally` | Probar, reaccionar y limpiar siempre. `$_` es el error. |
| `throw` | Lanza un error propio. |
| `exit 0` / `exit 1` | Éxito o error: lo ve el Programador de tareas. |
| Registro | Archivo con fecha, nivel y mensaje; `Start-Transcript`; Visor de eventos. |
| `Set-StrictMode` | Detecta variables sin definir. |
| Módulo | `.psm1` en `Documents\WindowsPowerShell\Modules\Nombre\`; `Export-ModuleMember`. |
| Manifiesto | `.psd1` con `New-ModuleManifest`. |
| Remoting | `Enable-PSRemoting`, `Invoke-Command`, `Enter-PSSession`. |
| Programador de tareas | Desencadenador + acción + condiciones + configuración + cuenta. |
| Programar un `.ps1` | `powershell.exe -NoProfile -ExecutionPolicy Bypass -File "ruta"`. |
| `Register-ScheduledTask` | Crea la tarea desde PowerShell. |
| Mínimo privilegio | La cuenta con menos permisos posible; no SYSTEM por costumbre. |
