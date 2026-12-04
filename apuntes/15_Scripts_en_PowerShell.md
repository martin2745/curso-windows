# Scripts en PowerShell

## Índice

1. [Del comando suelto al guion](#1-del-comando-suelto-al-guion)
2. [Crear y ejecutar un guion](#2-crear-y-ejecutar-un-guion)
   - [Crear el archivo](#21-crear-el-archivo)
   - [Ejecutarlo](#22-ejecutarlo)
   - [Ejecutarlo desde fuera de PowerShell](#23-ejecutarlo-desde-fuera-de-powershell)
   - [Comentarios](#24-comentarios)
3. [Variables](#3-variables)
   - [Crear y usar variables](#31-crear-y-usar-variables)
   - [Tipos de datos](#32-tipos-de-datos)
   - [Variables automáticas](#33-variables-automáticas)
   - [Ámbito](#34-ámbito)
4. [Cadenas de texto](#4-cadenas-de-texto)
5. [Operadores](#5-operadores)
   - [Aritméticos y de asignación](#51-aritméticos-y-de-asignación)
   - [Operadores de texto y de lista](#52-operadores-de-texto-y-de-lista)
6. [Entrada y salida](#6-entrada-y-salida)
   - [Mostrar información](#61-mostrar-información)
   - [Pedir datos al usuario](#62-pedir-datos-al-usuario)
   - [Contraseñas](#63-contraseñas)
7. [Parámetros del guion](#7-parámetros-del-guion)
   - [El bloque param](#71-el-bloque-param)
   - [Atributos de validación](#72-atributos-de-validación)
   - [Parámetros obligatorios, valores por defecto y switch](#73-parámetros-obligatorios-valores-por-defecto-y-switch)
8. [Fechas y horas](#8-fechas-y-horas)
9. [Trabajar con archivos y texto](#9-trabajar-con-archivos-y-texto)
10. [Trabajar con CSV](#10-trabajar-con-csv)
11. [Ejemplo completo: informe del sistema](#11-ejemplo-completo-informe-del-sistema)
12. [Buenas prácticas](#12-buenas-prácticas)
13. [Equivalencias con Bash](#13-equivalencias-con-bash)
14. [Resumen](#14-resumen)

---

## 1. Del comando suelto al guion

Un **guion** (*script*) es un archivo de texto con extensión `.ps1` que contiene comandos de PowerShell para ejecutarlos **en secuencia**. Se usa cuando una tarea:

- se **repite** (altas de usuarios cada septiembre, copias cada noche);
- tiene **varios pasos** que no conviene teclear a mano;
- debe ser **reproducible**: da el mismo resultado en cualquier equipo;
- necesita **decisiones** (si existe el archivo, si falla la copia).

> **Recuerda:** Antes de ejecutar un `.ps1` hay que permitir los guiones con `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` (tema 14, apartado 14). Sin esto, el guion no se ejecuta aunque esté bien escrito.

---

## 2. Crear y ejecutar un guion

### 2.1. Crear el archivo

Un guion es un **archivo de texto**. Se puede escribir con el Bloc de notas, con ISE o con Visual Studio Code. Ejemplo `hola.ps1`:

```powershell
# hola.ps1 - Primer guion
Write-Host "Hola, soy $env:USERNAME y estoy en $env:COMPUTERNAME"
Get-Date
```

> **Captura 15-01** · `imagenes/capturas/tema15/15-01_hola_ps1.png`
>
> **Cómo obtenerla:** crea la carpeta `C:\Scripts`. Abre **PowerShell ISE** (`Win`, escribe `ISE`), escribe el contenido anterior y guarda con `Ctrl + S` como `C:\Scripts\hola.ps1`.
>
> **Debe verse:** ISE con el guion en el panel superior, resaltado en colores, y la barra de título con `hola.ps1`.

> **Importante:** Guarda los guiones en **UTF-8 con BOM** si llevan acentos y se ejecutan con Windows PowerShell 5.1: sin BOM, 5.1 lee el archivo con la codificación ANSI y los acentos salen mal. ISE y Visual Studio Code (con la codificación `UTF-8 with BOM`) lo hacen correctamente; el Bloc de notas de Windows 11 guarda en UTF-8 sin BOM salvo que se elija otra opción en **Guardar como**.

### 2.2. Ejecutarlo

Desde la consola, situado en la carpeta del guion:

```powershell
Set-Location C:\Scripts
.\hola.ps1
C:\Scripts\hola.ps1
& "C:\Mis Scripts\hola.ps1"
```

| Forma | Detalle |
|---|---|
| `.\hola.ps1` | Ruta **relativa**. El `.\` (carpeta actual) es **obligatorio**. |
| `C:\Scripts\hola.ps1` | Ruta absoluta. |
| `& "ruta con espacios\guion.ps1"` | El operador `&` (llamada) permite ejecutar rutas entre comillas. |

> **Importante:** Escribir solo `hola.ps1` **no funciona**: PowerShell no busca en la carpeta actual por seguridad, para que nadie pueda hacer pasar un archivo por un comando del sistema. Hay que escribir `.\hola.ps1`.

> **Captura 15-02** · `imagenes/capturas/tema15/15-02_ejecutar_script.png`
>
> **Cómo obtenerla:** en una consola, ejecuta `cd C:\Scripts` y `.\hola.ps1`.
>
> **Debe verse:** el saludo con el nombre del usuario y del equipo, y la fecha.

En ISE y VS Code se ejecuta con `F5` y se ejecuta **solo la selección** con `F8`.

### 2.3. Ejecutarlo desde fuera de PowerShell

```powershell
powershell.exe -File C:\Scripts\hola.ps1
powershell.exe -ExecutionPolicy Bypass -NoProfile -File C:\Scripts\hola.ps1
powershell.exe -NoExit -File C:\Scripts\hola.ps1
```

| Parámetro | Descripción |
|---|---|
| `-File ruta` | Ejecuta ese guion. |
| `-ExecutionPolicy Bypass` | Salta la política **solo en esta ejecución**. |
| `-NoProfile` | No carga el perfil de usuario (más rápido y predecible, útil en tareas programadas). |
| `-NoExit` | Deja la consola abierta al terminar. |
| `-WindowStyle Hidden` | Oculta la ventana. |
| `-Command "..."` | Ejecuta un comando en lugar de un archivo. |

> **Nota:** Un doble clic sobre un `.ps1` **no lo ejecuta**: lo abre en el Bloc de notas. Es una medida de seguridad. Para ejecutarlo con el ratón, clic derecho > **Ejecutar con PowerShell**.

### 2.4. Comentarios

```powershell
# Esto es un comentario de una línea

<#
   Comentario de varias líneas.
   Se usa para la cabecera del guion.
#>

Get-Date   # también se puede comentar al final de una línea
```

Una cabecera completa se escribe con **ayuda basada en comentarios**, que luego aparece al hacer `Get-Help .\guion.ps1`:

```powershell
<#
.SYNOPSIS
Crea un informe del estado del equipo.
.DESCRIPTION
Guarda en un archivo de texto los datos básicos del sistema.
.PARAMETER Ruta
Carpeta donde se guarda el informe.
.EXAMPLE
.\informe.ps1 -Ruta C:\Informes
#>
```

---

## 3. Variables

### 3.1. Crear y usar variables

Una **variable** guarda un valor con un nombre. En PowerShell **empieza siempre por `$`** y no se declara: se crea al asignarle algo.

```powershell
$nombre = "Ana"
$edad = 17
$fecha = Get-Date
$procesos = Get-Process
"Hola $nombre, tienes $edad años"
$nombre
$edad + 1
```

| Regla | Detalle |
|---|---|
| Nombre | Letras, números y `_`. No distingue mayúsculas (`$Nombre` y `$nombre` son la misma). |
| Se crea al asignar | `$x = 5`. No hay que declararla. |
| Guarda **cualquier cosa** | Números, texto, fechas, y **objetos completos** (como el resultado de un cmdlet). |
| Se muestra escribiéndola | `$x` imprime su valor. |
| Se borra con | `Remove-Variable x` o `$x = $null`. |

```powershell
Get-Variable
$servicios = Get-Service
$servicios.Count
$servicios[0]
$servicios | Where-Object Status -eq Running
```

> **Nota:** La variable `$procesos = Get-Process` guarda una **fotografía**: no se actualiza sola. Para ver los procesos actuales hay que volver a ejecutar `Get-Process`.

### 3.2. Tipos de datos

PowerShell **deduce el tipo** del valor, pero se puede **forzar** escribiendo el tipo entre corchetes:

```powershell
[int]$edad = 17
[string]$texto = "abc"
[double]$precio = 9.99
[bool]$activo = $true
[datetime]$dia = "2026-12-25"
[int[]]$numeros = 1,2,3
$edad.GetType()
$edad.GetType().Name
```

| Tipo | Contiene | Ejemplo |
|---|---|---|
| `[string]` | Texto | `"hola"` |
| `[int]` | Entero | `42` |
| `[long]` | Entero grande | `3000000000` |
| `[double]` | Decimal | `3.14` |
| `[bool]` | Verdadero o falso | `$true`, `$false` |
| `[datetime]` | Fecha y hora | `Get-Date` |
| `[array]` | Lista | `1,2,3` o `@(1,2,3)` |
| `[hashtable]` | Pares clave y valor | `@{a=1; b=2}` |
| `[char]` | Un carácter | `[char]"a"` |

```powershell
[int]$n = "25"
$n + 5
[int]$m = "abc"
```

La penúltima línea convierte el texto `"25"` en el número 25 y suma 5 (30). La última da error, porque `"abc"` no es un número.

> **Importante:** Un valor numérico **entre comillas es texto**: `"5" + "5"` da `"55"` y `5 + 5` da `10`. Cuando se leen datos de `Read-Host` o de un CSV, **son texto**, y hay que convertirlos con `[int]` antes de operar o comparar.

Los valores especiales:

| Valor | Significado |
|---|---|
| `$true` / `$false` | Booleanos. |
| `$null` | «Nada»: variable sin valor. |

> **Captura 15-03** · `imagenes/capturas/tema15/15-03_variables_tipos.png`
>
> **Cómo obtenerla:** ejecuta `$a = 5; $b = "5"; $a.GetType().Name; $b.GetType().Name; $a + $a; $b + $b`.
>
> **Debe verse:** `Int32`, `String`, `10` y `55`.

### 3.3. Variables automáticas

PowerShell crea variables propias, de **solo lectura o con significado especial**:

| Variable | Contenido |
|---|---|
| `$_` o `$PSItem` | Objeto actual en una tubería. |
| `$?` | `$true` si el último comando tuvo éxito. |
| `$LASTEXITCODE` | Código de salida del último programa **externo** (`ping`, `robocopy`). |
| `$Error` | Lista de los errores de la sesión (`$Error[0]` es el último). |
| `$args` | Argumentos sin nombre que recibe el guion. |
| `$PSScriptRoot` | Carpeta donde está el guion en ejecución. |
| `$PSCommandPath` | Ruta completa del guion. |
| `$HOME` | Carpeta personal. |
| `$PID` | Identificador del proceso de PowerShell. |
| `$PWD` | Carpeta actual. |
| `$PROFILE` | Ruta del perfil. |
| `$PSVersionTable` | Datos de la versión. |
| `$true`, `$false`, `$null` | Constantes. |
| `$env:NOMBRE` | Variable de entorno. |

> **Importante:** `$PSScriptRoot` es la forma correcta de referirse a **archivos junto al guion**: `Import-Csv "$PSScriptRoot\usuarios.csv"`. Así el guion funciona se ejecute desde donde se ejecute, y no depende de la carpeta actual.

### 3.4. Ámbito

El **ámbito** (*scope*) es la zona del código donde existe una variable:

| Ámbito | Dónde vive |
|---|---|
| **Global** | Toda la sesión de PowerShell. |
| **Script** | El guion en ejecución. |
| **Local** | Dentro de una función o de un bloque. Es el predeterminado. |

Las variables creadas **dentro de una función** no existen fuera. Se pueden indicar con prefijo: `$global:x`, `$script:x`. Se amplía en el tema 16 (funciones).

---

## 4. Cadenas de texto

Hay dos tipos de comillas, con comportamiento distinto:

| Comillas | Comportamiento | Ejemplo | Resultado |
|---|---|---|---|
| **Dobles** `" "` | **Sustituyen** variables y expresiones | `"Hola $nombre"` | `Hola Ana` |
| **Simples** `' '` | Texto **literal**, sin sustituir | `'Hola $nombre'` | `Hola $nombre` |

```powershell
$nombre = "Ana"
"Hola $nombre"
'Hola $nombre'
"Tiene $($nombre.Length) letras"
"Procesos: $((Get-Process).Count)"
"Precio: `$5"
"Línea 1`nLínea 2"
"Columna 1`tColumna 2"
```

| Secuencia | Significado |
|---|---|
| `$(...)` | Evalúa una expresión dentro de la cadena. Necesario para propiedades: `"$($x.Name)"`. |
| `` `$ `` | El carácter `$` literal. |
| `` `n `` | Salto de línea. |
| `` `t `` | Tabulador. |
| `` `" `` | Comilla doble literal. |
| `` ` `` al final de línea | Continuación de línea (el **acento grave**, no la comilla simple). |

> **Importante:** Para usar una **propiedad** dentro de una cadena hay que envolverla: `"$($usuario.Name)"`. Si se escribe `"$usuario.Name"`, PowerShell sustituye solo la variable y deja `.Name` como texto.

Las cadenas **de varias líneas** (*here-strings*) respetan los saltos de línea y las comillas:

```powershell
$texto = @"
Informe de $env:COMPUTERNAME
Usuario: $env:USERNAME
"@
$literal = @'
Aquí $no se sustituye nada
'@
```

> **Advertencia:** En un *here-string*, la línea de cierre `"@` o `'@` debe estar **en la primera columna**, sin espacios delante. Si no, da error.

Métodos de texto útiles:

```powershell
$t = "  Windows 11 Pro  "
$t.Trim()
$t.ToUpper()
$t.Replace("11", "10")
$t.Contains("Pro")
$t.Split(" ")
"a,b,c" -split ","
"uno", "dos", "tres" -join "; "
$t.Substring(2, 7)
$t.Length
```

---

## 5. Operadores

### 5.1. Aritméticos y de asignación

| Operador | Operación | Ejemplo | Resultado |
|:-:|---|---|:-:|
| `+` | Suma (y concatena texto) | `5 + 3` | `8` |
| `-` | Resta | `5 - 3` | `2` |
| `*` | Multiplicación (y repite texto) | `"ab" * 3` | `ababab` |
| `/` | División | `7 / 2` | `3,5` |
| `%` | Resto | `7 % 2` | `1` |
| `=` | Asignación | `$x = 5` | |
| `+=`, `-=`, `*=`, `/=` | Asigna operando | `$x += 2` | |
| `++`, `--` | Suma o resta uno | `$x++` | |

```powershell
[math]::Round(7 / 3, 2)
[math]::Floor(7 / 2)
[math]::Sqrt(81)
[math]::Max(3, 9)
[int](7 / 2)
```

> **Nota:** `7 / 2` da `3,5` (decimal), a diferencia de lenguajes que dividen enteros. Para obtener la parte entera hay que usar `[math]::Floor` o convertir con `[int]`, que **redondea** (`[int](7/2)` da `4`, no `3`).

Los **operadores de comparación y lógicos** (`-eq`, `-gt`, `-like`, `-match`, `-and`, `-or`, `-not`) están en la tabla del tema 14 (apartado 10).

### 5.2. Operadores de texto y de lista

| Operador | Descripción | Ejemplo |
|:-:|---|---|
| `-like` | Comodines `*` y `?` | `"informe.txt" -like "*.txt"` |
| `-match` | Expresión regular (resultados en `$Matches`) | `"ana@correo.es" -match "@"` |
| `-replace` | Sustituye con expresión regular | `"a1b2" -replace "\d", "#"` |
| `-split` | Divide un texto | `"a,b,c" -split ","` |
| `-join` | Une una lista en un texto | `1,2,3 -join "-"` |
| `-contains` | La lista contiene el valor | `$lista -contains "x"` |
| `-in` | El valor está en la lista | `"x" -in $lista` |
| `-f` | Da formato a texto | `"{0} tiene {1} años" -f "Ana", 17` |

```powershell
"{0} tiene {1} años" -f "Ana", 17
"{0:N2}" -f 1234.5678
"{0:P0}" -f 0.756
"{0:dd/MM/yyyy}" -f (Get-Date)
```

| Formato | Resultado |
|---|---|
| `{0:N2}` | Número con 2 decimales y separador de miles. |
| `{0:P0}` | Porcentaje sin decimales (`76 %`). |
| `{0:dd/MM/yyyy}` | Fecha con formato. |
| `{0,10}` | Alineado a la derecha en 10 caracteres. |
| `{0,-10}` | Alineado a la izquierda. |

---

## 6. Entrada y salida

### 6.1. Mostrar información

| Cmdlet | Destino | Cuándo usarlo |
|---|---|---|
| `Write-Output` (o dejar el valor suelto) | **Salida estándar**: se puede enviar por la tubería o guardar | Resultado **de datos** del guion. |
| `Write-Host` | **Pantalla** directamente. No va por la tubería | Mensajes **para la persona** (menús, avisos). Admite colores. |
| `Write-Warning` | Aviso amarillo | Algo que no es un error pero importa. |
| `Write-Error` | Error | Algo ha fallado. |
| `Write-Verbose` | Mensajes detallados, **solo con `-Verbose`** | Información de seguimiento. |
| `Write-Debug` | Depuración, solo con `-Debug` | Para el desarrollador. |
| `Write-Progress` | Barra de progreso | Tareas largas. |

```powershell
Write-Host "Copia terminada" -ForegroundColor Green
Write-Host "Atención" -ForegroundColor Yellow -BackgroundColor DarkRed
Write-Warning "El disco está al 90 %"
Write-Verbose "Procesando archivo 1" -Verbose
1..5 | ForEach-Object { Write-Progress -Activity "Contando" -Status "Paso $_ de 5" -PercentComplete ($_ * 20); Start-Sleep -Milliseconds 400 }
```

> **Importante:** Distingue **datos** de **mensajes**. Los datos van a la salida (`Write-Output` o simplemente el valor), para que otro comando pueda recogerlos. Los mensajes para el usuario van con `Write-Host`. Si un guion mezcla ambos, quien lo use no podrá reutilizar sus resultados.

> **Captura 15-04** · `imagenes/capturas/tema15/15-04_write_host.png`
>
> **Cómo obtenerla:** ejecuta las cuatro primeras líneas del bloque anterior.
>
> **Debe verse:** el mensaje en verde, el segundo con fondo rojo, y el aviso `ADVERTENCIA: El disco está al 90 %`.

### 6.2. Pedir datos al usuario

```powershell
$nombre = Read-Host "¿Cómo te llamas?"
$edad = [int](Read-Host "¿Cuántos años tienes?")
$resp = Read-Host "¿Continuar? (S/N)"
"Hola $nombre, el año que viene tendrás $($edad + 1)"
```

| Cmdlet | Descripción |
|---|---|
| `Read-Host "mensaje"` | Pide un texto por teclado. **Siempre devuelve texto.** |
| `Read-Host -AsSecureString` | Pide una contraseña **sin mostrarla**. |
| `Get-Credential` | Abre una ventana para usuario y contraseña. |
| `$Host.UI.PromptForChoice(...)` | Menú con opciones. |
| `Out-GridView -PassThru` | Muestra una lista gráfica para elegir. |
| `Read-Host` + `[Console]::ReadKey()` | Leer una sola tecla. |

> **Recuerda:** `Read-Host` devuelve siempre **texto**. Para operar con números hay que convertir: `[int](Read-Host "...")`. Sin esto, `"5" + "5"` da `55` en vez de `10`.

Una **confirmación** con menú, más robusta que un `S/N` escrito:

```powershell
$si = New-Object System.Management.Automation.Host.ChoiceDescription "&Sí", "Continúa"
$no = New-Object System.Management.Automation.Host.ChoiceDescription "&No", "Cancela"
$opciones = [System.Management.Automation.Host.ChoiceDescription[]]($si, $no)
$res = $Host.UI.PromptForChoice("Confirmación", "¿Borrar los archivos temporales?", $opciones, 1)
if ($res -eq 0) { "Borrando..." } else { "Cancelado" }
```

### 6.3. Contraseñas

Las contraseñas **nunca** se escriben en el guion ni se leen como texto normal:

```powershell
$clave = Read-Host "Contraseña" -AsSecureString
$cred = Get-Credential -Message "Credenciales de administrador"
New-LocalUser -Name "ana" -Password $clave
```

| Tipo | Descripción |
|---|---|
| `SecureString` | Texto cifrado en memoria. Lo exigen cmdlets como `New-LocalUser`. |
| `PSCredential` | Usuario y contraseña juntos: lo piden muchos cmdlets con `-Credential`. |

> **Advertencia:** En el laboratorio se usa `ConvertTo-SecureString "abc123." -AsPlainText -Force` por comodidad (tema 8). Esto deja la contraseña **en claro dentro del guion**: no se debe hacer fuera del laboratorio. En un entorno real se pide con `Read-Host -AsSecureString` o se guarda con un almacén de secretos.

---

## 7. Parámetros del guion

Un guion se hace **reutilizable** cuando recibe sus datos por **parámetros**, en lugar de tenerlos fijos en el código.

### 7.1. El bloque param

El bloque `param()` debe ser **lo primero** del guion (tras los comentarios):

```powershell
# saludo.ps1
param(
    [string]$Nombre = "mundo",
    [int]$Veces = 1
)

1..$Veces | ForEach-Object { "Hola, $Nombre" }
```

Se llama así:

```powershell
.\saludo.ps1
.\saludo.ps1 -Nombre Ana
.\saludo.ps1 -Nombre Ana -Veces 3
.\saludo.ps1 Ana 3
```

| Elemento | Descripción |
|---|---|
| `[string]$Nombre` | Parámetro de tipo texto. |
| `= "mundo"` | **Valor por defecto**: si no se indica, se usa este. |
| `-Nombre Ana` | Se pasa **por nombre**. Es lo más legible. |
| `Ana 3` | **Por posición**: en el orden en que están declarados. |

> **Importante:** Al declarar el tipo (`[int]$Veces`), PowerShell **comprueba y convierte** el valor. Si se escribe `-Veces abc`, el error aparece al principio, antes de que el guion haga nada.

### 7.2. Atributos de validación

Los **atributos de validación** ponen condiciones a los valores de un parámetro:

```powershell
param(
    [Parameter(Mandatory)]
    [string]$Usuario,

    [ValidateRange(1, 100)]
    [int]$Cantidad = 10,

    [ValidateSet("Alumnos", "Profesores", "Secretaria")]
    [string]$Grupo = "Alumnos",

    [ValidateScript({ Test-Path $_ })]
    [string]$Ruta,

    [ValidateNotNullOrEmpty()]
    [string]$Descripcion = "Sin descripción"
)
```

| Atributo | Comprueba |
|---|---|
| `[Parameter(Mandatory)]` | Es **obligatorio**: si falta, PowerShell lo pide. |
| `[ValidateRange(min, max)]` | Valor numérico dentro de un rango. |
| `[ValidateSet("a","b")]` | El valor es uno de una lista. **Se autocompleta con Tab.** |
| `[ValidateScript({ ... })]` | Cumple una condición propia (`$_` es el valor). |
| `[ValidatePattern("regex")]` | Coincide con una expresión regular. |
| `[ValidateLength(min, max)]` | Longitud del texto. |
| `[ValidateNotNullOrEmpty()]` | No vacío. |

### 7.3. Parámetros obligatorios, valores por defecto y switch

Un parámetro **`[switch]`** es una opción sin valor: está presente o no.

```powershell
param(
    [Parameter(Mandatory)][string]$Carpeta,
    [switch]$Recursivo
)

if ($Recursivo) {
    Get-ChildItem $Carpeta -Recurse
} else {
    Get-ChildItem $Carpeta
}
```

```powershell
.\listar.ps1 -Carpeta C:\Windows
.\listar.ps1 -Carpeta C:\Windows -Recursivo
```

> **Captura 15-05** · `imagenes/capturas/tema15/15-05_param.png`
>
> **Cómo obtenerla:** guarda `saludo.ps1` con el bloque `param` de este apartado, y ejecútalo como `.\saludo.ps1 -Nombre Ana -Veces 3` y después como `.\saludo.ps1 -Veces abc`.
>
> **Debe verse:** tres saludos en el primer caso y un error de conversión de tipo en el segundo.

> **Nota:** Un guion con `param` y `[CmdletBinding()]` se comporta como un cmdlet: admite `-Verbose`, `-WhatIf` y `-Confirm` (tema 16, funciones).

---

## 8. Fechas y horas

`Get-Date` devuelve un objeto `DateTime`, con propiedades y métodos para calcular:

```powershell
$ahora = Get-Date
$ahora.Year
$ahora.Month
$ahora.DayOfWeek
$ahora.AddDays(7)
$ahora.AddHours(-3)
Get-Date -Format "yyyy-MM-dd_HH-mm"
(Get-Date).ToString("dd/MM/yyyy HH:mm")
$fin = Get-Date "2027-06-30"
($fin - $ahora).Days
New-TimeSpan -Start $ahora -End $fin
```

| Formato | Resultado |
|:-:|---|
| `yyyy` | Año con 4 dígitos. |
| `MM` | Mes con 2 dígitos. (**Mayúsculas**: `mm` son minutos.) |
| `dd` | Día. |
| `HH` | Hora en 24 horas. |
| `mm` | Minutos. |
| `ss` | Segundos. |

Un patrón muy habitual es **añadir la fecha al nombre de un archivo**:

```powershell
$archivo = "C:\Copias\copia_$(Get-Date -Format 'yyyy-MM-dd_HH-mm').zip"
Compress-Archive -Path C:\Datos -DestinationPath $archivo
```

> **Importante:** En los formatos, `MM` es el **mes** y `mm` los **minutos**. Es un error clásico: `yyyy-mm-dd` da una fecha con minutos en lugar del mes.

> **Captura 15-06** · `imagenes/capturas/tema15/15-06_fechas.png`
>
> **Cómo obtenerla:** ejecuta `Get-Date -Format "yyyy-MM-dd_HH-mm"` y `((Get-Date "2027-06-30") - (Get-Date)).Days`.
>
> **Debe verse:** la fecha y hora actuales con ese formato, y el número de días que faltan hasta el 30 de junio de 2027.

---

## 9. Trabajar con archivos y texto

```powershell
Test-Path C:\Datos
Test-Path C:\Datos -PathType Container
New-Item -ItemType Directory -Path C:\Scripts\Salida -Force
"línea 1" | Out-File C:\Scripts\Salida\log.txt
"línea 2" | Out-File C:\Scripts\Salida\log.txt -Append
Get-Content C:\Scripts\Salida\log.txt
Get-Content C:\Scripts\Salida\log.txt | Select-String "2"
Get-ChildItem C:\Scripts -Filter *.ps1 | Select-Object Name, Length, LastWriteTime
Get-ChildItem C:\Windows -File | Where-Object Length -gt 5MB
Copy-Item C:\Scripts\hola.ps1 C:\Scripts\Salida\
Compress-Archive -Path C:\Scripts\Salida -DestinationPath C:\Scripts\salida.zip -Force
Expand-Archive -Path C:\Scripts\salida.zip -DestinationPath C:\Scripts\Descomprimido -Force
Get-FileHash C:\Scripts\hola.ps1
Join-Path C:\Scripts "Salida"
Split-Path C:\Scripts\hola.ps1 -Leaf
```

| Cmdlet | Descripción |
|---|---|
| `Test-Path` | Devuelve `$true` o `$false` según exista la ruta. `-PathType Container` comprueba que sea una carpeta. |
| `New-Item -Force` | Crea la ruta y las carpetas intermedias; no falla si ya existe. |
| `Select-String` | Busca texto (como `grep`). `-Pattern`, `-CaseSensitive`, `-Context N`. |
| `Compress-Archive` / `Expand-Archive` | Crea y descomprime `.zip`. |
| `Get-FileHash` | Calcula el *hash* (SHA-256 por defecto). |
| `Join-Path` | Une rutas con la barra correcta. |
| `Split-Path` | Extrae partes: `-Leaf` el nombre, `-Parent` la carpeta. |
| `Rename-Item` | Renombra. |

> **Nota:** Usa `Join-Path` en lugar de concatenar rutas con `+ "\"`. Evita errores de barras duplicadas o ausentes.

> **Captura 15-07** · `imagenes/capturas/tema15/15-07_archivos.png`
>
> **Cómo obtenerla:** ejecuta, en orden, los comandos del bloque anterior y después `Get-ChildItem C:\Scripts`.
>
> **Debe verse:** el listado de `C:\Scripts` con `hola.ps1`, la carpeta `Salida`, el archivo `salida.zip` y la carpeta `Descomprimido`.

---

## 10. Trabajar con CSV

Los **CSV** son la forma habitual de dar datos a un guion (lista de alumnos, equipos, usuarios). `Import-Csv` convierte cada fila en un **objeto** cuyas propiedades son las columnas.

Archivo `equipos.csv`:

```text
nombre,ip,aula
PC01,192.168.56.21,Informatica1
PC02,192.168.56.22,Informatica1
PC03,192.168.56.23,Informatica2
```

```powershell
$equipos = Import-Csv "$PSScriptRoot\equipos.csv"
$equipos | Format-Table
$equipos.Count
$equipos | Where-Object aula -eq "Informatica1"
foreach ($e in $equipos) {
    "{0,-6} {1,-16} {2}" -f $e.nombre, $e.ip, $e.aula
}
```

Y para **generar** un CSV desde cualquier resultado:

```powershell
Get-Service | Where-Object Status -eq Running | Select-Object Name, DisplayName, StartType | Export-Csv C:\Scripts\servicios.csv -NoTypeInformation -Encoding UTF8
```

> **Advertencia:** `Import-Csv` espera la **coma** como separador. Los CSV guardados desde Excel en español usan el **punto y coma**: se indica con `-Delimiter ";"`. Y en 5.1 usa `-Encoding UTF8` si hay acentos.

> **Recuerda:** Los valores de un CSV son **texto**. Para comparar números hay que convertirlos: `[int]$fila.edad -gt 17`.

Ejemplo de uso real: probar la conectividad de todos los equipos de una lista.

```powershell
Import-Csv "$PSScriptRoot\equipos.csv" | ForEach-Object {
    $ok = Test-Connection -ComputerName $_.ip -Count 1 -Quiet
    [pscustomobject]@{ Equipo = $_.nombre; IP = $_.ip; Responde = $ok }
}
```

`[pscustomobject]@{...}` crea un **objeto propio** con las propiedades que se indican, lo que permite devolver resultados ordenados y exportables.

---

## 11. Ejemplo completo: informe del sistema

Un guion que reúne lo visto: parámetros, variables, fechas, cadenas, archivos y salida. Crea un informe de texto con los datos básicos del equipo.

```powershell
<#
.SYNOPSIS
Genera un informe con los datos básicos del equipo.
.PARAMETER Carpeta
Carpeta donde se guarda el informe.
.EXAMPLE
.\informe.ps1 -Carpeta C:\Informes
#>
param(
    [string]$Carpeta = "C:\Informes"
)

# Preparar la carpeta y el nombre del archivo
if (-not (Test-Path $Carpeta)) {
    New-Item -ItemType Directory -Path $Carpeta | Out-Null
}
$marca = Get-Date -Format "yyyy-MM-dd_HH-mm"
$archivo = Join-Path $Carpeta "informe_${env:COMPUTERNAME}_$marca.txt"

# Recoger los datos
$so   = Get-CimInstance Win32_OperatingSystem
$disco = Get-Volume -DriveLetter C
$mem  = [math]::Round($so.TotalVisibleMemorySize / 1MB, 1)
$libre = [math]::Round($disco.SizeRemaining / 1GB, 1)
$total = [math]::Round($disco.Size / 1GB, 1)
$arranque = $so.LastBootUpTime

# Montar el texto
$informe = @"
INFORME DEL EQUIPO $env:COMPUTERNAME
Fecha del informe : $(Get-Date -Format 'dd/MM/yyyy HH:mm')
Usuario           : $env:USERNAME
Sistema           : $($so.Caption) (compilación $($so.BuildNumber))
Memoria           : $mem GB
Disco C:          : $libre GB libres de $total GB
Último arranque   : $arranque
"@

# Guardar y avisar
$informe | Out-File -FilePath $archivo -Encoding UTF8
Write-Host "Informe guardado en $archivo" -ForegroundColor Green
```

Se ejecuta con `.\informe.ps1` o con `.\informe.ps1 -Carpeta D:\Otros`.

| Elemento | Qué hace |
|---|---|
| `param([string]$Carpeta = "C:\Informes")` | Parámetro con valor por defecto. |
| `if (-not (Test-Path ...))` | Crea la carpeta solo si no existe. |
| `"informe_${env:COMPUTERNAME}_$marca.txt"` | Las llaves `${...}` delimitan el nombre de la variable cuando va seguido de `_`. |
| `[math]::Round(..., 1)` | Redondea a un decimal. |
| `1MB`, `1GB` | Sufijos que convierten a megabytes y gigabytes. |
| `@" ... "@` | *Here-string* con sustituciones. |

> **Captura 15-08** · `imagenes/capturas/tema15/15-08_informe.png`
>
> **Cómo obtenerla:** guarda el guion como `C:\Scripts\informe.ps1`, ejecútalo y abre el informe con `notepad` (o `Get-Content`).
>
> **Debe verse:** el mensaje verde con la ruta, y el informe con el equipo, el usuario, el sistema, la memoria, el disco y el último arranque.

> **Nota:** En el nombre `"informe_$env:COMPUTERNAME_$marca"` PowerShell interpretaría `COMPUTERNAME_` como parte del nombre. Por eso se usa `${env:COMPUTERNAME}`.

---

## 12. Buenas prácticas

| Práctica | Por qué |
|---|---|
| **Escribe nombres completos de cmdlets** (nada de alias) | Se entienden y funcionan en cualquier equipo. |
| **Nombres claros** para variables y parámetros | `$carpetaOrigen` explica más que `$c`. |
| **Parámetros en lugar de valores fijos** | El guion sirve en otros equipos y casos. |
| **Valida los datos de entrada** | Detecta errores antes de actuar. |
| **Comprueba antes de actuar** (`Test-Path`, `Get-X`) | Evita fallos y borrados erróneos. |
| **Usa `-WhatIf` mientras pruebas** | Simula las acciones destructivas. |
| **Comenta el porqué**, no el qué | `# Esperamos porque el servicio tarda` ayuda; `# suma 1` no. |
| **Una tarea por guion o función** | Más fácil de probar y de reutilizar. |
| **Registra lo que haces** (tema 17) | Permite saber qué pasó cuando algo falla. |
| **Rutas con `$PSScriptRoot` y `Join-Path`** | El guion no depende de la carpeta desde donde se lanza. |
| **No incluyas contraseñas en el guion** | Quedan visibles para cualquiera que lo lea. |
| **Prueba primero en una VM** | Con instantánea previa (tema 2). |

> **Importante:** Un guion con `Remove-Item -Recurse -Force` y una variable mal calculada puede borrar la carpeta equivocada. Comprueba siempre el valor de la variable (`Write-Host $ruta`) o usa `-WhatIf` antes de ejecutar de verdad.

---

## 13. Equivalencias con Bash

| Concepto | Bash (Linux) | PowerShell |
|---|---|---|
| Extensión | `.sh` | `.ps1` |
| Primera línea | `#!/bin/bash` | No se usa (no hay *shebang*) |
| Ejecutar | `./script.sh` (con `chmod +x`) | `.\script.ps1` (con política de ejecución) |
| Comentario | `# texto` | `# texto` o `<# bloque #>` |
| Variable | `x=5` y `$x` | `$x = 5` y `$x` |
| Texto con variables | `"Hola $x"` | `"Hola $x"` |
| Texto literal | `'Hola $x'` | `'Hola $x'` |
| Argumentos | `$1`, `$2`, `$@` | `param(...)` o `$args` |
| Número de argumentos | `$#` | `$args.Count` |
| Leer teclado | `read -p "..." x` | `$x = Read-Host "..."` |
| Mostrar texto | `echo` | `Write-Host` o `Write-Output` |
| Código de salida | `$?` | `$LASTEXITCODE` (programas) y `$?` |
| Salir | `exit 1` | `exit 1` |
| Sustitución de comandos | `$(comando)` | `$(comando)` |
| Aritmética | `$((5+3))` | `5 + 3` |
| Comparar números | `[ $a -gt 5 ]` | `$a -gt 5` |
| Directorio del script | `$(dirname "$0")` | `$PSScriptRoot` |

> **Recuerda:** Los operadores de comparación tienen los mismos nombres (`-eq`, `-gt`, `-lt`) pero en PowerShell **valen para todo tipo de datos**, no solo para números, y se pueden usar directamente, sin corchetes.

---

## 14. Resumen

| Concepto | Resumen |
|---|---|
| Guion | Archivo `.ps1`; se ejecuta con `.\guion.ps1` y necesita política de ejecución. |
| Variables | `$nombre = valor`. Se pueden tipar con `[int]`, `[string]`… |
| Comillas | Dobles sustituyen variables; simples son literales. |
| Propiedad en texto | `"$($obj.Prop)"`. |
| `Read-Host` | Devuelve siempre texto: convertir con `[int]`. |
| `param()` | Primera instrucción del guion; admite validaciones y `switch`. |
| `$PSScriptRoot` | Carpeta del guion; sirve para rutas relativas. |
| `Write-Host` / `Write-Output` | Mensajes a la persona / datos para la tubería. |
| `Get-Date -Format` | `yyyy-MM-dd_HH-mm`, con `MM` mes y `mm` minutos. |
| CSV | `Import-Csv` (valores en texto) y `Export-Csv -NoTypeInformation -Encoding UTF8`. |
