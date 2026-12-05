# Scripts en PowerShell

## Índice

1. [De un comando a un guion](#1-de-un-comando-a-un-guion)
2. [Crear y ejecutar un guion](#2-crear-y-ejecutar-un-guion)
3. [Variables y tipos de datos](#3-variables-y-tipos-de-datos)
4. [Entrada y salida](#4-entrada-y-salida)
5. [Parámetros del guion](#5-parámetros-del-guion)
6. [Condicionales](#6-condicionales)
7. [Arrays y tablas hash](#7-arrays-y-tablas-hash)
8. [Bucles](#8-bucles)
9. [Funciones](#9-funciones)
10. [Gestión de errores](#10-gestión-de-errores)
11. [Ejemplo completo: alta de usuarios desde un CSV](#11-ejemplo-completo-alta-de-usuarios-desde-un-csv)
12. [Buenas prácticas](#12-buenas-prácticas)

---

## 1. De un comando a un guion

Un **guion** (*script*) es un archivo de texto con extensión `.ps1` que contiene comandos de PowerShell. Sirve para **repetir** una tarea sin escribirla cada vez, hacerla igual siempre y programarla para que se ejecute sola (tema 7, apartado 4). Todo lo que se escribe en la consola se puede guardar en un guion; la diferencia es que un guion añade **variables**, **decisiones**, **bucles** y **funciones**.

---

## 2. Crear y ejecutar un guion

Un guion se puede escribir con el **Bloc de notas**, con **PowerShell ISE** o, mejor, con **Visual Studio Code** (con la extensión de PowerShell). Se guarda con la extensión `.ps1`.

```powershell
# informe.ps1 - Muestra un resumen del equipo
Write-Host "Equipo: $env:COMPUTERNAME"
Write-Host "Usuario: $env:USERNAME"
Get-Date
```

Para ejecutarlo hay que dar su **ruta**, aunque esté en la carpeta actual. PowerShell no ejecuta lo que hay en la carpeta actual solo por escribir el nombre:

```powershell
.\informe.ps1
C:\Scripts\informe.ps1
powershell.exe -ExecutionPolicy Bypass -File C:\Scripts\informe.ps1
```

La primera forma ejecuta el guion de la carpeta actual (`.\`). La tercera lo lanza desde fuera de PowerShell, por ejemplo desde el Programador de tareas, saltando la política de ejecución solo para esa ejecución.

> **Importante:** Si el guion no se ejecuta y aparece el error **la ejecución de scripts está deshabilitada en este sistema**, es la política de ejecución (tema 8, apartado 8): `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`.

Los **comentarios** empiezan por `#` (una línea) o van entre `<#` y `#>` (varias). Un guion bien comentado explica **por qué** hace algo, no solo qué hace:

```powershell
<#
.SYNOPSIS
    Crea la estructura de carpetas de un proyecto.
.PARAMETER Nombre
    Nombre del proyecto.
#>
```

> **Captura 09-01** · `imagenes/capturas/tema09/09-01_vscode_script.png`
>
> **Cómo obtenerla:** abre `informe.ps1` en Visual Studio Code y ejecútalo con `F5`.
>
> **Debe verse:** el editor con el código resaltado y, abajo, la terminal integrada con el resultado.

---

## 3. Variables y tipos de datos

Una **variable** guarda un valor con un nombre. Empieza siempre por `$` y no distingue mayúsculas de minúsculas:

```powershell
$nombre = "Ana"
$edad = 30
$activo = $true
$ruta = "C:\Datos"
Write-Host "Hola, $nombre. Tienes $edad años."
```

PowerShell asigna el **tipo** automáticamente, y se puede forzar entre corchetes:

| Tipo | Ejemplo | Uso |
|---|---|---|
| `[string]` | `"texto"` | Cadenas de texto. |
| `[int]` | `42` | Números enteros. |
| `[double]` | `3.14` | Números decimales. |
| `[bool]` | `$true`, `$false` | Verdadero o falso. |
| `[datetime]` | `Get-Date` | Fechas y horas. |
| `[array]` | `@(1,2,3)` | Listas de valores. |
| `[hashtable]` | `@{a=1}` | Pares clave-valor. |

```powershell
[int]$cantidad = "5"
$cantidad.GetType().Name
```

Las comillas **dobles** `"..."` sustituyen las variables (`"Hola $nombre"`), y las **simples** `'...'` las escriben tal cual (`'Hola $nombre'`). Para incluir una expresión dentro de un texto, se usa `$( )`: `"Hay $((Get-Process).Count) procesos"`.

Hay **variables automáticas** que Windows mantiene: `$_` (el objeto actual en una tubería), `$?` (si el último comando tuvo éxito), `$Error` (lista de errores), `$PSScriptRoot` (carpeta del guion) y `$env:` (variables de entorno).

> **Nota:** Las variables creadas dentro de una **función** no existen fuera de ella (**ámbito local**). Las del guion principal sí se leen dentro de las funciones, pero asignarlas dentro crea una copia local.

---

## 4. Entrada y salida

Para mostrar información:

| Cmdlet | Uso |
|---|---|
| `Write-Host` | Escribe en pantalla, con colores (`-ForegroundColor Green`). |
| `Write-Output` | Envía objetos a la **salida**, que pueden recogerse o encadenarse. |
| `Write-Warning` | Muestra un aviso en amarillo. |
| `Write-Error` | Genera un error. |

Para pedir datos al usuario:

```powershell
$nombre = Read-Host "¿Cómo te llamas?"
$clave = Read-Host "Contraseña" -AsSecureString
```

`Read-Host` espera lo que escribe el usuario. Con `-AsSecureString` no se muestra lo escrito (se guarda cifrado, como `SecureString`).

> **Advertencia:** No guardes contraseñas en el texto de un guion. Si hacen falta credenciales, usa `Get-Credential` o `Read-Host -AsSecureString`. En las prácticas del curso se usa `abc123.` solo porque son máquinas de laboratorio.

---

## 5. Parámetros del guion

Un guion puede recibir **parámetros** al ejecutarlo, con un bloque `param` al principio del archivo. Así el mismo guion sirve para casos distintos sin editarlo:

```powershell
param(
    [Parameter(Mandatory = $true)]
    [string]$Nombre,

    [ValidateRange(1, 100)]
    [int]$Cantidad = 5,

    [switch]$Detalle
)

Write-Host "Proyecto: $Nombre, cantidad: $Cantidad"
if ($Detalle) { Write-Host "Modo detallado" }
```

```powershell
.\proyecto.ps1 -Nombre "Web" -Cantidad 10 -Detalle
```

| Elemento | Descripción |
|---|---|
| `[Parameter(Mandatory = $true)]` | El parámetro es **obligatorio**: si falta, PowerShell lo pide. |
| `= 5` | **Valor por defecto**, si no se indica. |
| `[ValidateRange(1,100)]`, `[ValidateSet("a","b")]` | Validan el valor antes de ejecutar el guion. |
| `[switch]` | Parámetro sin valor: está presente o no (`$true` o `$false`). |

---

## 6. Condicionales

Un **condicional** ejecuta un bloque solo si se cumple una condición:

```powershell
$libre = (Get-PSDrive C).Free / 1GB

if ($libre -lt 10) {
    Write-Warning "Queda poco espacio: $([math]::Round($libre,1)) GB"
}
elseif ($libre -lt 30) {
    Write-Host "Espacio justo"
}
else {
    Write-Host "Espacio suficiente"
}
```

Las condiciones usan los operadores del tema 8 (`-eq`, `-gt`, `-like`, `-and`, `-or`). Son **falsos** `$false`, `0`, `""` (texto vacío), `$null` y los arrays vacíos; todo lo demás es verdadero.

Cuando hay muchas opciones sobre una misma variable, es más claro `switch`:

```powershell
switch ($opcion) {
    1 { "Mostrar discos";   Get-Volume }
    2 { "Mostrar procesos"; Get-Process | Select-Object -First 5 }
    3 { "Salir" }
    default { Write-Warning "Opción no válida" }
}
```

> **Importante:** Un error muy común es usar `=` en lugar de `-eq` para comparar. `=` **asigna**; `-eq` compara. Y las comparaciones de texto **no distinguen mayúsculas** por defecto (`-ceq` sí).

---

## 7. Arrays y tablas hash

Un **array** es una lista ordenada de valores; se accede por posición, empezando en 0:

```powershell
$servicios = @("Spooler", "wuauserv", "WinDefend")
$servicios[0]
$servicios.Count
$servicios += "BITS"
```

Una **tabla hash** (*hashtable*) guarda pares **clave-valor**, y se accede por la clave:

```powershell
$usuario = @{ Nombre = "ana"; Grupo = "Alumnos"; Activo = $true }
$usuario["Nombre"]
$usuario.Grupo
$usuario["Equipo"] = "PC01"
```

| Estructura | Se accede por | Ejemplo de uso |
|---|---|---|
| **Array** | Posición (`$a[0]`). | Lista de nombres, de archivos o de servicios. |
| **Tabla hash** | Clave (`$h["clave"]`). | Un registro con campos, o los parámetros de un cmdlet (*splatting*). |

---

## 8. Bucles

Un **bucle** repite un bloque. Los más usados:

```powershell
# foreach: recorre cada elemento de una colección
foreach ($s in $servicios) {
    Get-Service -Name $s
}

# for: se repite un número conocido de veces
for ($i = 1; $i -le 5; $i++) {
    Write-Host "Vuelta $i"
}

# while: se repite mientras la condición sea cierta
$intentos = 0
while ($intentos -lt 3) {
    $intentos++
    Write-Host "Intento $intentos"
}
```

| Bucle | Cuándo usarlo |
|---|---|
| `foreach` | Se recorre una colección. Es el más habitual. |
| `for` | Se necesita un contador. |
| `while` / `do ... while` | No se sabe cuántas veces; depende de una condición. |

Dentro de un bucle, `break` lo termina y `continue` salta a la siguiente vuelta. `ForEach-Object` hace lo mismo **en una tubería** (`Get-Service | ForEach-Object { $_.Name }`).

> **Advertencia:** Un `while` cuya condición nunca se vuelve falsa es un **bucle infinito**. Se detiene con `Ctrl + C`.

---

## 9. Funciones

Una **función** es un bloque de código con nombre que se puede **reutilizar**. Evita repetir y hace el guion más claro:

```powershell
function Get-EspacioLibre {
    param(
        [string]$Unidad = "C"
    )
    $disco = Get-PSDrive -Name $Unidad
    [math]::Round($disco.Free / 1GB, 1)
}

Get-EspacioLibre
Get-EspacioLibre -Unidad "D"
```

Se nombran con el patrón **Verbo-Sustantivo**, como los cmdlets. El valor que **produce** la función es todo lo que se emite a la salida, no solo lo que va tras `return`.

> **Importante:** Todo lo que una función deja en la salida (por ejemplo, un comando suelto como `Get-Date`) forma parte de su resultado. Para mostrar mensajes sin contaminar el resultado, usa `Write-Host`, o `$null = comando` o `| Out-Null` para descartar la salida.

Las funciones se pueden guardar en un **archivo aparte** y cargar al inicio del guion con `. .\funciones.ps1` (punto, espacio, ruta), lo que se llama *dot sourcing*.

---

## 10. Gestión de errores

Un guion debe saber **qué hacer cuando algo falla**, en lugar de continuar con datos incorrectos. PowerShell distingue:

| Tipo | Comportamiento |
|---|---|
| **No terminante** | Muestra el error y **continúa** con el siguiente elemento (por defecto en la mayoría de cmdlets). |
| **Terminante** | **Detiene** el guion. |

Para capturar un error con `try / catch`, el error debe ser terminante: se consigue con `-ErrorAction Stop`.

```powershell
try {
    Get-Content "C:\Datos\falta.txt" -ErrorAction Stop
    Write-Host "Archivo leído"
}
catch {
    Write-Warning "No se pudo leer el archivo: $($_.Exception.Message)"
}
finally {
    Write-Host "Fin del intento"
}
```

| Elemento | Descripción |
|---|---|
| `try { }` | Código que puede fallar. |
| `catch { }` | Se ejecuta si ocurre un error; `$_` contiene el error. |
| `finally { }` | Se ejecuta **siempre**, haya error o no (por ejemplo, para cerrar o limpiar). |
| `-ErrorAction Stop` | Convierte el error de un cmdlet en terminante para que `catch` lo capture. |
| `throw "mensaje"` | Genera un error propio. |
| `$?` | `$true` si el último comando tuvo éxito. |

Para dejar constancia de lo que hace un guion, se escriben **registros** en un archivo:

```powershell
function Write-Log {
    param([string]$Mensaje)
    $linea = "{0:yyyy-MM-dd HH:mm:ss}  {1}" -f (Get-Date), $Mensaje
    Add-Content -Path "C:\Logs\guion.log" -Value $linea
}
Write-Log "Inicio de la copia"
```

También se puede grabar toda la sesión con `Start-Transcript -Path C:\Logs\sesion.txt` y `Stop-Transcript`.

> **Nota:** El código de salida de un guion se fija con `exit 0` (éxito) o `exit 1` (error). El Programador de tareas y otros programas lo usan para saber si el guion falló.

---

## 11. Ejemplo completo: alta de usuarios desde un CSV

Un caso muy típico en administración: crear varias cuentas a partir de un listado. Dado `usuarios.csv`:

```text
Nombre,Descripcion,Grupo
ana,Alumna de 1º,Alumnos
luis,Alumno de 1º,Alumnos
marta,Profesora,Profesores
```

```powershell
param(
    [Parameter(Mandatory = $true)]
    [string]$Archivo
)

$clave = ConvertTo-SecureString "abc123." -AsPlainText -Force

foreach ($fila in Import-Csv -Path $Archivo) {
    try {
        if (-not (Get-LocalGroup -Name $fila.Grupo -ErrorAction SilentlyContinue)) {
            New-LocalGroup -Name $fila.Grupo | Out-Null
        }
        New-LocalUser -Name $fila.Nombre -Password $clave -Description $fila.Descripcion -ErrorAction Stop | Out-Null
        Add-LocalGroupMember -Group $fila.Grupo -Member $fila.Nombre
        Write-Host "Creado: $($fila.Nombre)" -ForegroundColor Green
    }
    catch {
        Write-Warning "No se pudo crear $($fila.Nombre): $($_.Exception.Message)"
    }
}
```

| Parte | Qué hace |
|---|---|
| `param` | Recibe la ruta del CSV. |
| `Import-Csv` | Lee el archivo y produce un objeto por fila, con las columnas como propiedades. |
| `foreach` | Procesa cada usuario. |
| `Get-LocalGroup`, `New-LocalGroup` | Crea el grupo solo si no existe. |
| `New-LocalUser`, `Add-LocalGroupMember` | Crean la cuenta y la añaden al grupo. |
| `try / catch` | Si un usuario falla (por ejemplo, ya existe), avisa y sigue con el siguiente. |

> **Importante:** Ejecuta el guion en **PowerShell como administrador**. Antes de lanzarlo con datos reales, pruébalo con unos pocos usuarios y toma una instantánea de la VM.

---

## 12. Buenas prácticas

| Práctica | Por qué |
|---|---|
| **Comenta** el propósito y las decisiones. | Dentro de seis meses no recordarás por qué lo hiciste. |
| Usa **nombres claros** para variables y funciones (`$archivoCsv`, no `$a`). | Hace el código legible. |
| Valida los **parámetros** y las entradas. | Evita acciones destructivas con datos erróneos. |
| Controla los **errores** con `try / catch` y escribe un **registro**. | Un guion que falla en silencio es peligroso. |
| Prueba primero con **`-WhatIf`** y en una VM con instantánea. | Los cambios masivos son difíciles de deshacer. |
| No dejes **contraseñas** en el código. | Quedan visibles para cualquiera que lea el archivo. |
| Usa **rutas absolutas** o `$PSScriptRoot`. | Un guion programado no tiene la misma carpeta actual. |

> **Recuerda:** Un guion se escribe una vez y se ejecuta muchas. El tiempo extra de dejarlo claro, validado y con registro se recupera la primera vez que algo sale mal.
