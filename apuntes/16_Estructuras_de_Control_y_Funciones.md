# Estructuras de control y funciones

## Índice

1. [Qué son las estructuras de control](#1-qué-son-las-estructuras-de-control)
2. [Condicionales](#2-condicionales)
   - [if, elseif y else](#21-if-elseif-y-else)
   - [Condiciones compuestas](#22-condiciones-compuestas)
   - [Qué es verdadero y qué es falso](#23-qué-es-verdadero-y-qué-es-falso)
   - [switch](#24-switch)
3. [Arrays y tablas hash](#3-arrays-y-tablas-hash)
   - [Arrays](#31-arrays)
   - [ArrayList y listas genéricas](#32-arraylist-y-listas-genéricas)
   - [Tablas hash](#33-tablas-hash)
4. [Bucles](#4-bucles)
   - [foreach](#41-foreach)
   - [for](#42-for)
   - [while y do](#43-while-y-do)
   - [break y continue](#44-break-y-continue)
   - [ForEach-Object frente a foreach](#45-foreach-object-frente-a-foreach)
5. [Menús interactivos](#5-menús-interactivos)
6. [Funciones](#6-funciones)
   - [Definir y llamar a una función](#61-definir-y-llamar-a-una-función)
   - [Parámetros](#62-parámetros)
   - [Devolver valores](#63-devolver-valores)
   - [Funciones avanzadas](#64-funciones-avanzadas)
   - [Ámbito de las variables](#65-ámbito-de-las-variables)
   - [Funciones en un archivo aparte](#66-funciones-en-un-archivo-aparte)
7. [Ejemplo completo: alta de usuarios desde un CSV](#7-ejemplo-completo-alta-de-usuarios-desde-un-csv)
8. [Errores habituales](#8-errores-habituales)
9. [Equivalencias con Bash](#9-equivalencias-con-bash)
10. [Resumen](#10-resumen)

---

## 1. Qué son las estructuras de control

Un guion sin estructuras se ejecuta de arriba abajo, línea a línea. Las **estructuras de control** permiten cambiar ese orden:

| Estructura | Para qué | Pregunta que responde |
|---|---|---|
| **Condicional** (`if`, `switch`) | Elegir entre caminos | ¿Hago esto **o** aquello? |
| **Bucle** (`foreach`, `for`, `while`, `do`) | Repetir | ¿Lo hago **varias veces**? |
| **Función** | Reutilizar un bloque con nombre | ¿Lo he escrito **ya** en otro sitio? |

```mermaid
flowchart TB
    A["Inicio"] --> B{"¿Existe la carpeta?"}
    B -->|"sí"| C["Usarla"]
    B -->|"no"| D["Crearla"]
    C --> E["Para cada archivo de la lista"]
    D --> E
    E --> F["Copiarlo"]
    F --> G{"¿Quedan archivos?"}
    G -->|"sí"| E
    G -->|"no"| H["Fin"]
```

---

## 2. Condicionales

### 2.1. if, elseif y else

```powershell
$edad = [int](Read-Host "¿Cuántos años tienes?")

if ($edad -ge 18) {
    Write-Host "Eres mayor de edad"
}
elseif ($edad -ge 14) {
    Write-Host "Eres adolescente"
}
else {
    Write-Host "Eres menor de 14 años"
}
```

| Parte | Descripción |
|---|---|
| `if (condición) { ... }` | Ejecuta el bloque si la condición es verdadera. |
| `elseif (condición) { ... }` | Prueba otra condición si la anterior fue falsa. Puede haber varias. |
| `else { ... }` | Se ejecuta si ninguna condición fue verdadera. |

> **Importante:** La condición va **entre paréntesis** y el bloque **entre llaves**, incluso si es una sola línea. Las llaves **no** pueden omitirse como en otros lenguajes.

> **Advertencia:** En la consola interactiva, `else` y `elseif` deben escribirse **en la misma línea que la `}`** del bloque anterior (`} else {`). Si se escriben en una línea aparte, la consola ya ha ejecutado el `if` y da error. En un guion pueden ir en línea aparte, pero se recomienda mantener la costumbre de `} else {`.

Ejemplos habituales:

```powershell
if (Test-Path C:\Datos) { "Existe" } else { "No existe" }
if (-not (Test-Path C:\Datos)) { New-Item -ItemType Directory C:\Datos | Out-Null }
if ((Get-Service Spooler).Status -eq "Running") { "El servicio está activo" }
if (Get-LocalUser -Name ana -ErrorAction SilentlyContinue) { "ana existe" }
```

> **Captura 16-01** · `imagenes/capturas/tema16/16-01_if_elseif.png`
>
> **Cómo obtenerla:** guarda el primer ejemplo como `C:\Scripts\edad.ps1`, ejecútalo con `.\edad.ps1` tres veces con los valores `10`, `15` y `20`.
>
> **Debe verse:** los tres mensajes distintos, uno por cada ejecución.

### 2.2. Condiciones compuestas

| Operador | Significado | Ejemplo |
|:-:|---|---|
| `-and` | **Y**: las dos son verdaderas | `($a -gt 0) -and ($a -lt 10)` |
| `-or` | **O**: al menos una | `($x -eq "s") -or ($x -eq "S")` |
| `-not` o `!` | **No**: invierte | `-not (Test-Path $ruta)` |
| `-xor` | O exclusivo | `($a) -xor ($b)` |

```powershell
if (($edad -ge 18) -and ($pais -eq "España")) { "Puede votar" }
if (($resp -eq "s") -or ($resp -eq "S")) { "Continuando" }
if ($resp -in "s", "S", "si", "sí") { "Continuando" }
```

> **Importante:** Cada comparación va en su **propio paréntesis**: `($a -gt 0) -and ($a -lt 10)`. Si se omiten, PowerShell puede interpretar mal la expresión.

> **Nota:** Los operadores de texto **ignoran las mayúsculas**: `"S" -eq "s"` es verdadero. Por eso en el ejemplo anterior `$resp -eq "s"` ya vale para `S`; se muestra con `-or` solo para ilustrar la sintaxis.

### 2.3. Qué es verdadero y qué es falso

PowerShell convierte cualquier valor a `$true` o `$false` cuando se usa en una condición:

| Se considera **falso** | Se considera **verdadero** |
|---|---|
| `$false` | `$true` |
| `$null` | Cualquier objeto |
| `0` | Cualquier número distinto de 0 |
| `""` (texto vacío) | Cualquier texto no vacío (incluso `"0"` o `"false"`) |
| `@()` (lista vacía) | Una lista con elementos |

Esto permite escribir condiciones breves:

```powershell
if ($usuario) { "Hay usuario" }
if (-not $lista) { "La lista está vacía" }
if (Get-Process -Name notepad -ErrorAction SilentlyContinue) { "Notepad está abierto" }
```

> **Importante:** Un texto no vacío es **verdadero siempre**, incluso `"false"` o `"0"`. Si se lee un valor de `Read-Host` y se usa directamente en un `if`, `"no"` es verdadero.

### 2.4. switch

`switch` compara **un valor** con **varias posibilidades**. Es más claro que muchos `elseif`:

```powershell
$dia = (Get-Date).DayOfWeek

switch ($dia) {
    "Saturday" { "Fin de semana" }
    "Sunday"   { "Fin de semana" }
    "Friday"   { "Casi fin de semana" }
    default    { "Día laborable" }
}
```

| Elemento | Descripción |
|---|---|
| `switch (valor)` | El valor que se compara. |
| `"valor" { ... }` | Bloque que se ejecuta si coincide. |
| `default { ... }` | Si no coincide ninguno. |
| `break` | Sale del `switch` al primer acierto. |

> **Importante:** En PowerShell, `switch` **no se detiene** en la primera coincidencia: si varias coinciden, se ejecutan todas. Para parar en el primer acierto, hay que añadir `break` dentro del bloque.

Opciones útiles:

```powershell
switch -Wildcard ($nombre) {
    "a*"  { "Empieza por a"; break }
    "*z"  { "Termina en z"; break }
    default { "Otro" }
}

switch -Regex ($texto) {
    "^\d+$"      { "Solo números"; break }
    "^[a-z]+$"   { "Solo letras minúsculas"; break }
    default      { "Mezcla" }
}

switch ($numero) {
    { $_ -lt 0 }  { "Negativo"; break }
    { $_ -eq 0 }  { "Cero"; break }
    { $_ -gt 0 }  { "Positivo" }
}
```

| Opción | Efecto |
|---|---|
| `-Wildcard` | Permite `*` y `?` en los valores. |
| `-Regex` | Usa expresiones regulares. |
| `-CaseSensitive` | Distingue mayúsculas. |
| `{ condición con $_ }` | Un bloque de código como «valor»: se ejecuta si devuelve verdadero. |

> **Recuerda:** Es el equivalente de `case ... esac` de Bash.

> **Captura 16-02** · `imagenes/capturas/tema16/16-02_switch.png`
>
> **Cómo obtenerla:** guarda el primer ejemplo de `switch` como `C:\Scripts\dia.ps1` y ejecútalo; después cambia `$dia` a `"Saturday"` y ejecútalo de nuevo.
>
> **Debe verse:** los resultados `Día laborable` (o el que corresponda) y `Fin de semana`.

---

## 3. Arrays y tablas hash

### 3.1. Arrays

Un **array** es una lista ordenada de valores. Los índices empiezan en **0**.

```powershell
$frutas = @("manzana", "pera", "uva")
$numeros = 1, 2, 3, 4, 5
$vacio = @()

$frutas[0]
$frutas[-1]
$frutas[0..1]
$frutas.Count
$frutas += "naranja"
$frutas -contains "pera"
"pera" -in $frutas
$frutas | Sort-Object
[array]::Reverse($frutas)
```

| Operación | Descripción |
|---|---|
| `$a[0]` | Primer elemento. |
| `$a[-1]` | **Último** elemento. |
| `$a[1..3]` | Un rango de elementos. |
| `$a.Count` o `$a.Length` | Cuántos elementos tiene. |
| `$a += valor` | Añade un elemento. |
| `$a[0] = "x"` | Cambia un elemento. |
| `$a -contains v` | Comprueba si lo contiene. |
| `@()` | Array vacío. |
| `@(Get-Process)` | Fuerza que el resultado sea siempre un array (aunque haya 0 o 1). |

> **Advertencia:** `$a += valor` **crea un array nuevo** y copia todos los elementos. Con miles de elementos en un bucle es muy lento. En ese caso usa una lista (apartado 3.2).

> **Importante:** Si un comando devuelve **un solo objeto**, no es un array y `.Count` puede fallar. Se fuerza con `@( ... )`: `$archivos = @(Get-ChildItem C:\Datos)`.

### 3.2. ArrayList y listas genéricas

Para listas que **crecen** dentro de un bucle, se usa una lista genérica, que añade sin copiar:

```powershell
$lista = New-Object System.Collections.Generic.List[string]
$lista.Add("uno")
$lista.Add("dos")
$lista.Remove("uno")
$lista.Count
```

También existe `[System.Collections.ArrayList]`, más antiguo. Las listas genéricas son la opción recomendada.

### 3.3. Tablas hash

Una **tabla hash** (*hashtable*) guarda **pares clave y valor**, como un diccionario:

```powershell
$persona = @{
    Nombre = "Ana"
    Edad   = 17
    Curso  = "1.º SMR"
}

$persona["Nombre"]
$persona.Edad
$persona["Ciudad"] = "Vigo"
$persona.Remove("Curso")
$persona.Keys
$persona.Values
$persona.ContainsKey("Edad")
$persona.GetEnumerator() | Sort-Object Name
```

| Operación | Descripción |
|---|---|
| `@{ clave = valor; ... }` | Crea la tabla. |
| `$h["clave"]` o `$h.clave` | Lee un valor. |
| `$h["clave"] = valor` | Crea o cambia. |
| `$h.Remove("clave")` | Elimina. |
| `$h.Keys` / `$h.Values` | Claves o valores. |
| `$h.ContainsKey("clave")` | ¿Existe la clave? |
| `$h.GetEnumerator()` | Permite recorrerla (y ordenarla). |

Un uso muy común es **pasar varios parámetros a la vez** con *splatting*:

```powershell
$parametros = @{
    Name        = "ana"
    FullName    = "Ana Pérez"
    Description = "Alumna"
    Password    = (ConvertTo-SecureString "abc123." -AsPlainText -Force)
}
New-LocalUser @parametros
```

> **Nota:** En *splatting* se escribe `@parametros` (con **arroba**) en lugar de `$parametros`. Hace el código mucho más legible cuando un comando tiene muchos parámetros.

> **Captura 16-03** · `imagenes/capturas/tema16/16-03_arrays_hash.png`
>
> **Cómo obtenerla:** ejecuta el ejemplo de arrays hasta `$frutas.Count`, y después el de la tabla hash hasta `$persona.Values`.
>
> **Debe verse:** `manzana`, `uva`, `3`, y después la tabla con las claves y sus valores.

---

## 4. Bucles

### 4.1. foreach

`foreach` recorre **cada elemento de una colección** ya cargada:

```powershell
$usuarios = "ana", "bea", "luis"

foreach ($u in $usuarios) {
    Write-Host "Procesando $u"
}

foreach ($f in Get-ChildItem C:\Scripts -Filter *.ps1) {
    "{0,-20} {1,8} bytes" -f $f.Name, $f.Length
}
```

| Parte | Descripción |
|---|---|
| `foreach ($elemento in colección)` | Recorre la colección; `$elemento` toma cada valor. |
| `{ ... }` | Bloque que se repite. |

> **Recuerda:** Es el bucle que más se usa en administración: «para cada usuario, para cada equipo, para cada archivo».

### 4.2. for

`for` repite **un número de veces**, con un contador:

```powershell
for ($i = 1; $i -le 5; $i++) {
    Write-Host "Vuelta $i"
}

for ($i = 10; $i -ge 0; $i -= 2) {
    $i
}
```

| Parte | Descripción |
|---|---|
| `$i = 1` | **Inicio**: se ejecuta una vez al principio. |
| `$i -le 5` | **Condición**: se comprueba antes de cada vuelta. |
| `$i++` | **Paso**: se ejecuta al final de cada vuelta. |

También se puede recorrer un rango con `foreach`: `foreach ($i in 1..5) { ... }`.

### 4.3. while y do

`while` repite **mientras** la condición sea verdadera. Puede no ejecutarse nunca:

```powershell
$n = 1
while ($n -le 5) {
    Write-Host "n vale $n"
    $n++
}
```

`do ... while` y `do ... until` ejecutan el bloque **al menos una vez**, y comprueban la condición **al final**:

```powershell
do {
    $clave = Read-Host "Escribe la contraseña (salir para terminar)"
} while ($clave -ne "salir")

do {
    $n = [int](Read-Host "Número del 1 al 10")
} until (($n -ge 1) -and ($n -le 10))
```

| Estructura | Repite | Comprueba |
|---|---|---|
| `while (cond) { }` | Mientras la condición sea **verdadera** | **Antes**: puede no ejecutarse |
| `do { } while (cond)` | Mientras sea **verdadera** | **Después**: al menos una vez |
| `do { } until (cond)` | Hasta que sea **verdadera** | **Después**: al menos una vez |

Uso típico de `do ... until`: **esperar** a que ocurra algo.

```powershell
$intentos = 0
do {
    Start-Sleep -Seconds 2
    $intentos++
    $responde = Test-Connection 192.168.56.10 -Count 1 -Quiet
} until ($responde -or $intentos -ge 5)

if ($responde) { "El servidor responde" } else { "Sin respuesta tras $intentos intentos" }
```

> **Advertencia:** Un `while` cuya condición **nunca cambia** es un **bucle infinito**. Si ocurre, se interrumpe con `Ctrl + C`. Comprueba siempre que algo dentro del bucle (un contador, una lectura) acabará cambiando la condición.

> **Captura 16-04** · `imagenes/capturas/tema16/16-04_bucles.png`
>
> **Cómo obtenerla:** ejecuta los bloques `for` y `while` de los apartados 4.2 y 4.3.
>
> **Debe verse:** `Vuelta 1` hasta `Vuelta 5`, la cuenta atrás `10 8 6 4 2 0` y `n vale 1` hasta `n vale 5`.

### 4.4. break y continue

| Instrucción | Efecto |
|---|---|
| `break` | **Sale** del bucle por completo. |
| `continue` | **Salta** a la siguiente vuelta, sin terminar la actual. |

```powershell
foreach ($n in 1..10) {
    if ($n -eq 3) { continue }
    if ($n -gt 6) { break }
    Write-Host $n
}
```

Muestra `1 2 4 5 6`: el 3 se salta y al llegar a 7 se sale del bucle.

### 4.5. ForEach-Object frente a foreach

Son dos cosas distintas con nombre parecido:

| | `foreach` (instrucción) | `ForEach-Object` (cmdlet) |
|---|---|---|
| Sintaxis | `foreach ($x in $colección) { }` | `colección \| ForEach-Object { $_ }` |
| Elemento actual | La variable que se elige (`$x`) | `$_` |
| Carga | Toda la colección **en memoria** primero | Procesa **uno a uno** según llegan |
| Velocidad | Más rápida con colecciones pequeñas | Mejor con volúmenes grandes o en tuberías |
| `break` / `continue` | **Sí** | **No** funcionan como se espera |

> **Importante:** Dentro de `ForEach-Object`, `break` y `continue` **no** actúan sobre el bucle: pueden terminar el guion entero. Si se necesita salir antes, usa `foreach`.

---

## 5. Menús interactivos

Los menús combinan un bucle, un `switch` y `Read-Host`. Son un buen ejercicio de integración:

```powershell
function Mostrar-Menu {
    Clear-Host
    Write-Host "=============================="
    Write-Host "   ADMINISTRACIÓN DEL EQUIPO  "
    Write-Host "=============================="
    Write-Host " 1. Ver espacio en disco"
    Write-Host " 2. Ver servicios detenidos"
    Write-Host " 3. Ver los 5 procesos con más memoria"
    Write-Host " 0. Salir"
    Write-Host "------------------------------"
}

do {
    Mostrar-Menu
    $opcion = Read-Host "Elige una opción"

    switch ($opcion) {
        "1" { Get-Volume | Format-Table DriveLetter, FileSystemLabel, Size, SizeRemaining -AutoSize }
        "2" { Get-Service | Where-Object Status -eq Stopped | Select-Object -First 10 Name, DisplayName }
        "3" { Get-Process | Sort-Object WS -Descending | Select-Object -First 5 Name, WS }
        "0" { Write-Host "Hasta pronto" }
        default { Write-Warning "Opción no válida" }
    }

    if ($opcion -ne "0") { Read-Host "Pulsa Intro para continuar" | Out-Null }
} until ($opcion -eq "0")
```

> **Captura 16-05** · `imagenes/capturas/tema16/16-05_menu.png`
>
> **Cómo obtenerla:** guarda el guion como `C:\Scripts\menu.ps1`, ejecútalo y elige la opción `1`.
>
> **Debe verse:** el menú con sus opciones y, tras elegir `1`, la tabla de volúmenes.

---

## 6. Funciones

### 6.1. Definir y llamar a una función

Una **función** es un bloque de código con nombre que se escribe una vez y se llama las veces que haga falta.

```powershell
function Saludar {
    Write-Host "Hola desde una función"
}

Saludar
Saludar
```

Se recomienda el nombre **Verbo-Sustantivo**, como los cmdlets, con un verbo aprobado (`Get-Verb` los lista): `Get-EspacioLibre`, `New-Informe`.

> **Importante:** La función **debe definirse antes** de usarla en el guion: PowerShell lee el archivo de arriba abajo. Por eso las funciones suelen ir al principio.

### 6.2. Parámetros

Las funciones usan el mismo bloque `param` que los guiones:

```powershell
function Get-EspacioLibre {
    param(
        [string]$Unidad = "C",
        [switch]$EnGB
    )
    $v = Get-Volume -DriveLetter $Unidad
    if ($EnGB) {
        [math]::Round($v.SizeRemaining / 1GB, 1)
    } else {
        $v.SizeRemaining
    }
}

Get-EspacioLibre
Get-EspacioLibre -Unidad D
Get-EspacioLibre -EnGB
```

También se puede escribir con los parámetros **entre paréntesis** (estilo corto):

```powershell
function Sumar($a, $b) {
    return $a + $b
}
Sumar 3 4
Sumar -a 3 -b 4
```

> **Importante:** Las funciones de PowerShell se llaman **sin paréntesis ni comas**: `Sumar 3 4`, **no** `Sumar(3, 4)`. Con `Sumar(3, 4)` se pasa una **lista** como primer parámetro, y el resultado es incorrecto. Es el error más común de quien viene de otros lenguajes.

### 6.3. Devolver valores

Una función **devuelve todo lo que emite** (no solo lo que sigue a `return`). `return` además termina la función.

```powershell
function Doble($n) {
    $n * 2
}

function Doble2($n) {
    return $n * 2
}

$x = Doble 5
$y = Doble2 5
```

Las dos devuelven 10. Pero cuidado:

```powershell
function Malo {
    Write-Output "Calculando..."
    return 42
}
$r = Malo
$r
```

`$r` contiene **dos valores**: el texto `Calculando...` **y** el 42, porque `Write-Output` también emite a la salida.

> **Advertencia:** Cualquier comando de la función que **produzca salida** se añade al resultado. Para mensajes usa `Write-Host` (que va a la pantalla, no a la salida), y para descartar la salida de un comando que no interesa, usa `| Out-Null` o `$null = comando`.

```powershell
function Crear-Carpeta($ruta) {
    New-Item -ItemType Directory -Path $ruta -Force | Out-Null
    Write-Host "Carpeta lista: $ruta"
    return $true
}
```

Una función puede devolver **un objeto propio** con varios datos:

```powershell
function Get-InfoDisco {
    param([string]$Unidad = "C")
    $v = Get-Volume -DriveLetter $Unidad
    [pscustomobject]@{
        Unidad  = $Unidad
        TotalGB = [math]::Round($v.Size / 1GB, 1)
        LibreGB = [math]::Round($v.SizeRemaining / 1GB, 1)
        Libre   = "{0:P0}" -f ($v.SizeRemaining / $v.Size)
    }
}
Get-InfoDisco
Get-InfoDisco | Format-List
```

> **Captura 16-06** · `imagenes/capturas/tema16/16-06_funciones.png`
>
> **Cómo obtenerla:** pega en la consola `Get-InfoDisco` (bloque anterior) y ejecútala con y sin `-Unidad D` (si tienes un segundo disco).
>
> **Debe verse:** un objeto con `Unidad`, `TotalGB`, `LibreGB` y `Libre` (porcentaje).

### 6.4. Funciones avanzadas

Con `[CmdletBinding()]`, una función se comporta como un **cmdlet** de pleno derecho: admite `-Verbose`, `-WhatIf`, `-Confirm`, `-ErrorAction`, validaciones y entrada por tubería.

```powershell
function Remove-ArchivosAntiguos {
    [CmdletBinding(SupportsShouldProcess)]
    param(
        [Parameter(Mandatory)]
        [ValidateScript({ Test-Path $_ -PathType Container })]
        [string]$Carpeta,

        [ValidateRange(1, 3650)]
        [int]$Dias = 30
    )

    $limite = (Get-Date).AddDays(-$Dias)
    Write-Verbose "Buscando archivos anteriores a $limite en $Carpeta"

    Get-ChildItem -Path $Carpeta -File -Recurse |
        Where-Object LastWriteTime -lt $limite |
        ForEach-Object {
            if ($PSCmdlet.ShouldProcess($_.FullName, "Borrar")) {
                Remove-Item -LiteralPath $_.FullName
            }
        }
}

Remove-ArchivosAntiguos -Carpeta C:\Temporal -Dias 60 -WhatIf
Remove-ArchivosAntiguos -Carpeta C:\Temporal -Dias 60 -Verbose
```

| Elemento | Qué aporta |
|---|---|
| `[CmdletBinding()]` | Convierte la función en avanzada (parámetros comunes). |
| `SupportsShouldProcess` | Habilita `-WhatIf` y `-Confirm`. |
| `$PSCmdlet.ShouldProcess(destino, acción)` | Devuelve `$true` si se debe ejecutar de verdad; con `-WhatIf` solo informa. |
| `Write-Verbose` | Mensajes visibles solo con `-Verbose`. |
| `[Parameter(Mandatory)]` | Parámetro obligatorio. |
| `-LiteralPath` | Trata la ruta literalmente (sin comodines): más seguro con caracteres como `[ ]`. |

> **Importante:** Una función que **borra o modifica** debe soportar `-WhatIf`. Así quien la use puede **simular** antes de ejecutar. Es la señal de un guion profesional.

La **ayuda** de una función se escribe con comentarios, igual que en un guion (`.SYNOPSIS`, `.PARAMETER`, `.EXAMPLE`) dentro de `<# #>` justo dentro de la función. Se consulta con `Get-Help Remove-ArchivosAntiguos -Examples`.

### 6.5. Ámbito de las variables

Las variables creadas **dentro de una función** son **locales**: desaparecen al terminar. Las del exterior se pueden **leer**, pero si se les asigna un valor dentro, se crea una **copia local**:

```powershell
$contador = 10

function Probar {
    Write-Host "Dentro, antes: $contador"
    $contador = 99
    Write-Host "Dentro, después: $contador"
}

Probar
Write-Host "Fuera: $contador"
```

El resultado es: `Dentro, antes: 10`, `Dentro, después: 99` y `Fuera: 10`. La función cambió su copia local, **no** la variable exterior.

| Prefijo | Efecto |
|---|---|
| `$local:x` | La variable local (por defecto). |
| `$script:x` | La variable del guion. |
| `$global:x` | La variable global de la sesión. |

> **Advertencia:** Evita modificar variables globales desde una función: complica entender y probar el guion. Es mejor **pasar datos por parámetros** y **recibir el resultado con `return`**.

### 6.6. Funciones en un archivo aparte

Para reutilizar funciones en varios guiones se guardan en un archivo `.ps1` propio y se cargan con el **operador punto** (*dot sourcing*):

```powershell
# bibliotecas.ps1
function Get-Marca { Get-Date -Format "yyyy-MM-dd_HH-mm" }
function Write-Log { param([string]$Mensaje) Add-Content "$PSScriptRoot\registro.log" "$(Get-Date -Format s) $Mensaje" }
```

```powershell
# principal.ps1
. "$PSScriptRoot\bibliotecas.ps1"
Write-Log "Inicio del proceso"
Write-Host "Marca: $(Get-Marca)"
```

La construcción `. ruta` (punto, **espacio**, ruta) ejecuta el archivo **en el ámbito actual**, de modo que sus funciones quedan disponibles. Sin el punto, las funciones se crearían en un ámbito que desaparece al terminar.

> **Nota:** Cuando las funciones crecen, lo correcto es empaquetarlas en un **módulo** (tema 17).

---

## 7. Ejemplo completo: alta de usuarios desde un CSV

Un guion que reúne **parámetros, condicionales, bucles, funciones y CSV**. Lee `usuarios.csv`, crea los grupos y usuarios que no existan y los añade a su grupo, informando de cada paso.

Archivo `usuarios.csv`:

```text
nombre,nombrecompleto,grupo
ana,Ana Pérez,Alumnos
bea,Bea Ruiz,Alumnos
luis,Luis Gómez,Profesores
```

Archivo `altas.ps1`:

```powershell
<#
.SYNOPSIS
Da de alta usuarios locales desde un CSV.
.PARAMETER Csv
Ruta del archivo CSV (columnas: nombre, nombrecompleto, grupo).
.EXAMPLE
.\altas.ps1 -Csv .\usuarios.csv -WhatIf
#>
[CmdletBinding(SupportsShouldProcess)]
param(
    [Parameter(Mandatory)]
    [ValidateScript({ Test-Path $_ -PathType Leaf })]
    [string]$Csv
)

function Test-GrupoLocal($nombre) {
    [bool](Get-LocalGroup -Name $nombre -ErrorAction SilentlyContinue)
}

function Test-UsuarioLocal($nombre) {
    [bool](Get-LocalUser -Name $nombre -ErrorAction SilentlyContinue)
}

$clave = ConvertTo-SecureString "abc123." -AsPlainText -Force
$creados = 0
$existentes = 0

foreach ($fila in Import-Csv -Path $Csv -Encoding UTF8) {

    if (-not (Test-GrupoLocal $fila.grupo)) {
        if ($PSCmdlet.ShouldProcess($fila.grupo, "Crear grupo")) {
            New-LocalGroup -Name $fila.grupo | Out-Null
            Write-Host "Grupo creado: $($fila.grupo)" -ForegroundColor Cyan
        }
    }

    if (Test-UsuarioLocal $fila.nombre) {
        Write-Warning "El usuario $($fila.nombre) ya existe: se omite"
        $existentes++
        continue
    }

    if ($PSCmdlet.ShouldProcess($fila.nombre, "Crear usuario")) {
        New-LocalUser -Name $fila.nombre -FullName $fila.nombrecompleto -Password $clave -PasswordNeverExpires | Out-Null
        Add-LocalGroupMember -Group $fila.grupo -Member $fila.nombre
        Write-Host "Usuario creado: $($fila.nombre) en $($fila.grupo)" -ForegroundColor Green
        $creados++
    }
}

Write-Host "Resumen: $creados creados, $existentes ya existían"
```

Se prueba primero con `-WhatIf` y después de verdad:

```powershell
.\altas.ps1 -Csv .\usuarios.csv -WhatIf
.\altas.ps1 -Csv .\usuarios.csv
.\altas.ps1 -Csv .\usuarios.csv
```

La tercera ejecución avisa de que los usuarios ya existen y no los duplica: el guion es **idempotente** (se puede ejecutar varias veces sin efectos duplicados).

> **Captura 16-07** · `imagenes/capturas/tema16/16-07_altas_csv.png`
>
> **Cómo obtenerla:** crea `usuarios.csv` y `altas.ps1` en `C:\Scripts`. Con una consola **como administrador**, ejecuta el guion con `-WhatIf`, después normal y una tercera vez.
>
> **Debe verse:** los mensajes *What if* de la primera ejecución; los grupos y usuarios creados en la segunda; y los avisos `ya existe` en la tercera.

> **Importante:** Este guion usa la contraseña de laboratorio `abc123.` en claro. En un entorno real se pediría con `Read-Host -AsSecureString` o se generaría una aleatoria por usuario.

---

## 8. Errores habituales

| Error | Causa | Solución |
|---|---|---|
| `if ($a > 5)` no compara | `>` es una redirección | Usa `-gt` |
| Falta la llave `}` | Bloque sin cerrar | Revisa que cada `{` tenga su `}` |
| `else` en línea aparte da error en la consola | La consola ejecuta el `if` antes de leer el `else` | Pon `} else {` en la misma línea |
| `Sumar(3,4)` da resultado raro | Se pasa una lista como un único parámetro | `Sumar 3 4` |
| La función devuelve «de más» | Algún comando emite salida | `| Out-Null` o `Write-Host` |
| `$lista.Count` falla con un solo elemento | El resultado no es un array | `@(Get-Algo)` |
| Bucle infinito | La condición nunca cambia | `Ctrl + C` y revisa la condición |
| `switch` ejecuta varios bloques | No se detiene en el primer acierto | Añade `break` |
| `"$obj.Prop"` muestra el objeto y `.Prop` | Falta `$( )` | `"$($obj.Prop)"` |
| Números que se concatenan | Vienen de `Read-Host` o CSV (texto) | `[int]$valor` |
| La función no existe | Se define después de usarla | Define las funciones al principio |
| `break` en `ForEach-Object` termina todo | No es un bucle real | Usa `foreach` |
| Variable que «no cambia» fuera de la función | Ámbito local | Devuelve el valor con `return` |

---

## 9. Equivalencias con Bash

| Concepto | Bash | PowerShell |
|---|---|---|
| Condicional | `if [ $a -gt 5 ]; then ... fi` | `if ($a -gt 5) { ... }` |
| Else | `else`, `elif` | `else`, `elseif` |
| Selección múltiple | `case $x in a) ... ;; esac` | `switch ($x) { "a" { ... } }` |
| Bucle sobre lista | `for x in a b c; do ... done` | `foreach ($x in "a","b","c") { ... }` |
| Bucle con contador | `for ((i=0;i<5;i++))` | `for ($i = 0; $i -lt 5; $i++) { }` |
| Mientras | `while [ cond ]; do ... done` | `while (cond) { ... }` |
| Hasta que | `until [ cond ]; do ... done` | `do { ... } until (cond)` |
| Salir del bucle | `break` | `break` |
| Siguiente vuelta | `continue` | `continue` |
| Función | `mi_func() { ... }` | `function Mi-Func { ... }` |
| Parámetros de función | `$1`, `$2` | `param($a, $b)` |
| Devolver valor | `echo` + `$(...)` o `$?` | `return` o emitir el valor |
| Array | `arr=(a b c)`, `${arr[0]}` | `$arr = "a","b","c"`, `$arr[0]` |
| Array asociativo | `declare -A h` | `$h = @{}` |
| Cargar otro archivo | `source archivo.sh` | `. .\archivo.ps1` |
| Dato de un comando | `$(comando)` | `$(comando)` o `$x = comando` |

---

## 10. Resumen

| Concepto | Resumen |
|---|---|
| `if / elseif / else` | Condición entre `( )` y bloque entre `{ }`. |
| Operadores lógicos | `-and`, `-or`, `-not`; cada comparación en su paréntesis. |
| Falso | `$false`, `$null`, `0`, `""`, `@()`. |
| `switch` | Varias coincidencias posibles: usa `break`. `-Wildcard` y `-Regex`. |
| Array | `@(...)`, índice desde 0, `[-1]` es el último, `+=` crea uno nuevo. |
| Tabla hash | `@{ clave = valor }`; con `@parametros` se pasan como parámetros. |
| `foreach` | Recorre una colección ya cargada. |
| `for` | Repite con contador. |
| `while` / `do ... until` | Repetir mientras o hasta que. |
| `break` / `continue` | Salir del bucle / saltar a la siguiente vuelta. |
| Función | `function Verbo-Sustantivo { param(...) ... }`, se llama **sin paréntesis**. |
| Valor devuelto | Todo lo que emite la función, no solo `return`. |
| `[CmdletBinding()]` | Función avanzada con `-Verbose`, `-WhatIf`, `-Confirm`. |
| Ámbito | Variables locales por defecto; pasar datos con parámetros. |
| Punto de carga | `. .\archivo.ps1` carga funciones de otro archivo. |
