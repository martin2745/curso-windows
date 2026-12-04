# Introducción a PowerShell

## Índice

1. [Qué es PowerShell](#1-qué-es-powershell)
   - [Por qué es distinto de CMD](#11-por-qué-es-distinto-de-cmd)
   - [Ediciones y versiones](#12-ediciones-y-versiones)
2. [Abrir PowerShell y el entorno](#2-abrir-powershell-y-el-entorno)
   - [Consola, Terminal e ISE](#21-consola-terminal-e-ise)
   - [Visual Studio Code](#22-visual-studio-code)
   - [Comprobar la versión](#23-comprobar-la-versión)
3. [Cmdlets: verbo-sustantivo](#3-cmdlets-verbo-sustantivo)
   - [Estructura y verbos](#31-estructura-y-verbos)
   - [Alias](#32-alias)
   - [Descubrir comandos con Get-Command](#33-descubrir-comandos-con-get-command)
4. [La ayuda de PowerShell](#4-la-ayuda-de-powershell)
5. [Parámetros](#5-parámetros)
   - [Tipos de parámetros](#51-tipos-de-parámetros)
   - [Parámetros comunes](#52-parámetros-comunes)
   - [Autocompletado](#53-autocompletado)
6. [Objetos y la tubería](#6-objetos-y-la-tubería)
   - [Todo es un objeto](#61-todo-es-un-objeto)
   - [Propiedades y métodos con Get-Member](#62-propiedades-y-métodos-con-get-member)
   - [La tubería de objetos](#63-la-tubería-de-objetos)
7. [Filtrar, ordenar y seleccionar](#7-filtrar-ordenar-y-seleccionar)
   - [Where-Object](#71-where-object)
   - [Select-Object](#72-select-object)
   - [Sort-Object y Group-Object](#73-sort-object-y-group-object)
   - [Measure-Object](#74-measure-object)
   - [ForEach-Object](#75-foreach-object)
8. [Dar formato a la salida](#8-dar-formato-a-la-salida)
9. [Exportar y guardar datos](#9-exportar-y-guardar-datos)
10. [Operadores de comparación](#10-operadores-de-comparación)
11. [Navegación por proveedores (PSDrives)](#11-navegación-por-proveedores-psdrives)
12. [Cmdlets de administración habituales](#12-cmdlets-de-administración-habituales)
13. [Módulos](#13-módulos)
14. [Política de ejecución](#14-política-de-ejecución)
15. [Perfil de PowerShell](#15-perfil-de-powershell)
16. [Equivalencias con CMD y Linux](#16-equivalencias-con-cmd-y-linux)
17. [Resumen de comandos](#17-resumen-de-comandos)

---

## 1. Qué es PowerShell

**PowerShell** es el intérprete de comandos y el lenguaje de programación con el que Microsoft administra Windows desde 2006. Combina una consola interactiva, para ejecutar órdenes sueltas, con un lenguaje de *scripting* completo (temas 15 a 17) y está construido sobre **.NET**, la plataforma de desarrollo de Microsoft.

### 1.1. Por qué es distinto de CMD

La diferencia clave está en lo que circula entre los comandos:

| | CMD | PowerShell |
|---|---|---|
| **Lo que se transmite** | **Texto** | **Objetos** con propiedades y métodos |
| **Nombres de comandos** | Irregulares (`dir`, `ipconfig`, `tasklist`) | Regulares: **Verbo-Sustantivo** (`Get-Process`) |
| **Procesar resultados** | Hay que analizar texto (`findstr`, cortar columnas) | Se accede a propiedades (`.Name`, `.Length`) |
| **Lenguaje** | Muy limitado | Variables, tipos, funciones, errores, módulos, clases |
| **Administra** | Sistema de archivos y utilidades | **Todo**: archivos, registro, servicios, usuarios, red, certificados, Active Directory… |
| **Ayuda** | `/?` | `Get-Help` con ejemplos, descargable y completa |

Un ejemplo. Para ver el tamaño de los procesos de más memoria:

```powershell
Get-Process | Sort-Object WS -Descending | Select-Object -First 5 Name, WS
```

No se ha cortado ningún texto: `Sort-Object` ordena por la **propiedad** `WS` (memoria) y `Select-Object` elige las **propiedades** `Name` y `WS`.

> **Recuerda:** Si vienes de Linux, PowerShell se parece a `bash` en las tuberías, pero se parece más a Python o a un lenguaje con objetos: lo que pasa de un comando a otro no son líneas de texto, sino objetos.

### 1.2. Ediciones y versiones

Existen **dos** PowerShell que conviven en Windows 11:

| Edición | Programa | Versión | Basado en | Incluido en Windows |
|---|---|---|---|---|
| **Windows PowerShell** | `powershell.exe` | **5.1** | .NET Framework | **Sí**, en todas las ediciones |
| **PowerShell 7** | `pwsh.exe` | 7.x | .NET moderno | No, se instala aparte |

El curso usa **Windows PowerShell 5.1**, porque está en cualquier equipo sin instalar nada. PowerShell 7 es multiplataforma (Windows, Linux, macOS), más rápido, y añade `&&`, `||`, el operador ternario y mejoras en los bucles, pero **no incluye algunos módulos de Windows** (aunque hay mecanismos de compatibilidad).

PowerShell 7 se instala con `winget`:

```powershell
winget install --id Microsoft.PowerShell -e
```

> **Nota:** Las dos pueden estar instaladas a la vez sin interferir. Windows PowerShell 5.1 **no se actualiza** a 7: son programas distintos.

---

## 2. Abrir PowerShell y el entorno

### 2.1. Consola, Terminal e ISE

| Forma | Cómo |
|---|---|
| **Terminal** (por defecto en Windows 11) | `Win + X` > **Terminal** (usuario) o **Terminal (administrador)**, o `Win + X` y `I` / `A`. |
| **Inicio** | `Win`, escribe `powershell` y pulsa `Ctrl + Shift + Intro` para elevar. |
| **Ejecutar** | `Win + R`, escribe `powershell`. |
| **Explorador** | **Archivo > Abrir Windows PowerShell** en una carpeta. |
| **PowerShell ISE** | `Win`, escribe `ise`. Es un editor integrado, **obsoleto**: se mantiene pero no recibe novedades. |

> **Captura 14-01** · `imagenes/capturas/tema14/14-01_powershell_abierto.png`
>
> **Cómo obtenerla:** pulsa `Win + X` y elige **Terminal (administrador)**. Acepta el aviso del UAC.
>
> **Debe verse:** la pestaña con **Windows PowerShell**, el texto `PS C:\Windows\system32>` y el título **Administrador**.

El prompt `PS C:\Users\admin>` empieza con `PS` para distinguirlo de CMD.

> **Captura 14-02** · `imagenes/capturas/tema14/14-02_ise.png`
>
> **Cómo obtenerla:** pulsa `Win`, escribe `PowerShell ISE` y ábrelo. Escribe `Get-Date` en el panel de script y pulsa `F5`.
>
> **Debe verse:** los tres paneles: el editor de scripts (arriba), la consola (abajo) y la lista de comandos (derecha), con la fecha como resultado.

### 2.2. Visual Studio Code

El editor recomendado hoy es **Visual Studio Code** con la extensión **PowerShell**: resalta la sintaxis, autocompleta, depura paso a paso y se integra con Git.

```powershell
winget install --id Microsoft.VisualStudioCode -e
code --install-extension ms-vscode.PowerShell
```

> **Nota:** En clase, `ISE` es suficiente y viene instalado. VS Code es lo que se encontrará cualquiera que trabaje con PowerShell fuera del aula.

### 2.3. Comprobar la versión

```powershell
$PSVersionTable
```

> **Captura 14-03** · `imagenes/capturas/tema14/14-03_psversiontable.png`
>
> **Cómo obtenerla:** en PowerShell, ejecuta `$PSVersionTable`.
>
> **Debe verse:** `PSVersion` 5.1.xxxxx, `PSEdition` **Desktop** y la versión de `WSManStackVersion`. En PowerShell 7, `PSEdition` es **Core**.

---

## 3. Cmdlets: verbo-sustantivo

### 3.1. Estructura y verbos

Los comandos de PowerShell se llaman **cmdlets** (se pronuncia *comandlet*). Siguen un nombre regular **Verbo-Sustantivo**: la acción y el objeto sobre el que actúa.

```text
Get-Process        Stop-Service       New-Item         Remove-LocalUser
 │    └ sustantivo   │    └ sustantivo
 └ verbo             └ verbo
```

Los verbos son un conjunto reducido y aprobado. Los más habituales:

| Verbo | Acción | Ejemplo |
|---|---|---|
| `Get` | Obtiene información. **No cambia nada.** | `Get-Service` |
| `Set` | Modifica algo existente. | `Set-Location` |
| `New` | Crea algo nuevo. | `New-Item` |
| `Remove` | Elimina. | `Remove-Item` |
| `Add` | Añade a un conjunto. | `Add-LocalGroupMember` |
| `Start` / `Stop` | Inicia / detiene. | `Stop-Process` |
| `Enable` / `Disable` | Habilita / deshabilita. | `Disable-LocalUser` |
| `Copy` / `Move` / `Rename` | Copia, mueve, renombra. | `Copy-Item` |
| `Test` | Comprueba una condición. | `Test-Path`, `Test-NetConnection` |
| `Out` | Envía la salida a un destino. | `Out-File` |
| `Export` / `Import` | Guarda en / lee de un archivo. | `Export-Csv` |

> **Importante:** Los **nombres no distinguen mayúsculas**: `get-process` y `Get-Process` son lo mismo. Por claridad se escriben en forma `Verbo-Sustantivo` con iniciales mayúsculas.

> **Nota:** Gracias a esta regularidad se puede **adivinar** un comando. Si `Get-LocalUser` lista usuarios, es de esperar `New-LocalUser`, `Remove-LocalUser` y `Set-LocalUser`.

### 3.2. Alias

Un **alias** es un nombre corto para un cmdlet. PowerShell incluye alias que reproducen los comandos de CMD y de Linux, para facilitar la transición.

| Alias | Cmdlet |
|---|---|
| `dir`, `ls`, `gci` | `Get-ChildItem` |
| `cd`, `sl` | `Set-Location` |
| `pwd`, `gl` | `Get-Location` |
| `cat`, `type`, `gc` | `Get-Content` |
| `cp`, `copy` | `Copy-Item` |
| `mv`, `move` | `Move-Item` |
| `rm`, `del` | `Remove-Item` |
| `cls`, `clear` | `Clear-Host` |
| `echo` | `Write-Output` |
| `ps` | `Get-Process` |
| `kill` | `Stop-Process` |
| `%` | `ForEach-Object` |
| `?` | `Where-Object` |

```powershell
Get-Alias
Get-Alias ls
Get-Alias -Definition Get-ChildItem
```

> **Advertencia:** Los alias son cómodos en la consola, pero **no se usan en los guiones**: son menos legibles y pueden cambiar entre equipos. En un `.ps1` se escribe siempre el nombre completo.

> **Importante:** Un alias solo cambia el **nombre**, no las opciones. `ls -l` funciona en Linux pero no en PowerShell, y `dir /s` en CMD tampoco: hay que usar `Get-ChildItem -Recurse`.

> **Captura 14-04** · `imagenes/capturas/tema14/14-04_get_alias.png`
>
> **Cómo obtenerla:** en PowerShell, ejecuta `Get-Alias -Definition Get-ChildItem, Get-Content, Remove-Item`.
>
> **Debe verse:** una tabla con los alias de cada cmdlet (`dir`, `gci`, `ls`; `cat`, `gc`, `type`; `rm`, `del`, `rd`...).

### 3.3. Descubrir comandos con Get-Command

`Get-Command` busca los comandos disponibles: es la forma de **descubrir** qué se puede hacer.

```powershell
Get-Command
Get-Command -Verb Get -Noun *Process*
Get-Command -Noun Local*
Get-Command *service*
Get-Command -Module NetTCPIP
(Get-Command).Count
```

| Parámetro | Descripción |
|---|---|
| `-Verb` | Filtra por verbo. |
| `-Noun` | Filtra por sustantivo (admite comodines). |
| `-Module` | Muestra los comandos de un módulo. |
| `-CommandType` | `Cmdlet`, `Function`, `Alias` o `Application`. |

> **Captura 14-05** · `imagenes/capturas/tema14/14-05_get_command.png`
>
> **Cómo obtenerla:** ejecuta `Get-Command -Noun Local*`.
>
> **Debe verse:** una tabla con `Get-LocalUser`, `New-LocalUser`, `Get-LocalGroup`, `Add-LocalGroupMember`…, con su versión y el módulo `Microsoft.PowerShell.LocalAccounts`.

---

## 4. La ayuda de PowerShell

PowerShell tiene un sistema de ayuda muy completo, pero la **primera vez** hay que descargarlo, porque no viene incluido en la instalación.

```powershell
Update-Help -Force -ErrorAction SilentlyContinue
Get-Help Get-Process
Get-Help Get-Process -Examples
Get-Help Get-Process -Detailed
Get-Help Get-Process -Full
Get-Help Get-Process -Online
Get-Help Get-Process -Parameter Name
Get-Help about_*
Get-Help about_Operators
```

| Comando | Qué muestra |
|---|---|
| `Update-Help` | Descarga y actualiza los archivos de ayuda (necesita consola **elevada** e Internet). |
| `Get-Help cmdlet` | Descripción básica y sintaxis. |
| `-Examples` | **Solo los ejemplos.** Es lo más útil para empezar. |
| `-Detailed` | Ayuda con la descripción de cada parámetro. |
| `-Full` | Toda la información. |
| `-Online` | Abre la página del cmdlet en Microsoft Learn. |
| `-Parameter nombre` | Detalle de un parámetro. |
| `Get-Help about_*` | Temas conceptuales (`about_Operators`, `about_Variables`, `about_If`...). |

También se puede usar `help` (que pagina) o `man` (alias de `help`), y `cmdlet -?`.

> **Importante:** Si no se ejecuta `Update-Help`, `Get-Help` muestra solo la sintaxis y un aviso. Hay que ejecutarlo en una consola **como administrador**.

La **sintaxis** que muestra `Get-Help` se lee así:

```text
Get-Process [[-Name] <string[]>] [-ComputerName <string[]>] [-FileVersionInfo] [<CommonParameters>]
```

| Notación | Significado |
|---|---|
| `[ ]` | Lo que va entre corchetes es **opcional**. |
| `[-Name]` | El nombre del parámetro es **opcional** (se puede dar solo el valor: es **posicional**). |
| `<string[]>` | Tipo del valor: `string[]` es una **lista** de textos. |
| `[-FileVersionInfo]` | Un parámetro **sin valor** (`switch`): se pone o no. |
| `[<CommonParameters>]` | Admite los parámetros comunes (apartado 5.2). |

> **Captura 14-06** · `imagenes/capturas/tema14/14-06_get_help.png`
>
> **Cómo obtenerla:** ejecuta `Update-Help -Force` (como administrador) y después `Get-Help Get-Process -Examples`.
>
> **Debe verse:** los ejemplos numerados, cada uno con su comando y su explicación.

> **Nota:** `Get-Help` se complementa con `Get-Command` (¿qué comando uso?) y con `Get-Member` (¿qué propiedades tiene el resultado?).

---

## 5. Parámetros

### 5.1. Tipos de parámetros

Los parámetros modifican el comportamiento de un cmdlet. Se escriben con **guion** y el nombre, seguidos del valor.

```powershell
Get-ChildItem -Path C:\Windows -Filter *.exe -Recurse -ErrorAction SilentlyContinue
Get-ChildItem C:\Windows *.exe
Remove-Item .\prueba.txt -WhatIf
```

| Tipo | Descripción | Ejemplo |
|---|---|---|
| **Con nombre** | Se indica el nombre y el valor. | `-Path C:\Windows` |
| **Posicional** | Se da solo el valor, por su posición. | `Get-ChildItem C:\Windows` |
| **Switch** | Sin valor: activa una opción. | `-Recurse` |
| **Obligatorio** | Hay que darlo, o PowerShell lo pide. | `-Name` en `New-LocalGroup` |

> **Nota:** Los nombres de los parámetros se pueden **abreviar** mientras no sean ambiguos (`-Rec` por `-Recurse`). Es cómodo en la consola, pero en guiones se escriben completos.

### 5.2. Parámetros comunes

Todos los cmdlets avanzados admiten los **parámetros comunes**, que sirven para controlar la ejecución. Los más útiles:

| Parámetro | Efecto |
|---|---|
| `-WhatIf` | **Simula** la acción y muestra qué haría, sin ejecutarla. |
| `-Confirm` | **Pide confirmación** antes de ejecutar. |
| `-Verbose` | Muestra mensajes detallados del proceso. |
| `-Debug` | Muestra información de depuración. |
| `-ErrorAction` | Qué hacer ante un error: `Continue`, `SilentlyContinue`, `Stop`, `Inquire`. |
| `-ErrorVariable` | Guarda el error en una variable. |
| `-OutVariable` | Guarda la salida en una variable (además de mostrarla). |

```powershell
Remove-Item C:\Prueba\* -Recurse -WhatIf
Stop-Service -Name Spooler -Confirm
Get-ChildItem C:\Windows -Recurse -ErrorAction SilentlyContinue
```

> **Advertencia:** Antes de ejecutar un comando que **borra o modifica** muchos elementos, añade `-WhatIf`. Si la lista es la esperada, quítalo y ejecuta. Es el equivalente del `/l` de `robocopy` (tema 13).

> **Captura 14-07** · `imagenes/capturas/tema14/14-07_whatif.png`
>
> **Cómo obtenerla:** crea la carpeta `C:\Prueba` con `New-Item -ItemType Directory C:\Prueba` y dentro varios archivos con `1..3 | ForEach-Object { New-Item "C:\Prueba\f$_.txt" }`. Ejecuta `Remove-Item C:\Prueba\* -WhatIf`.
>
> **Debe verse:** tres líneas del tipo `What if: Performing the operation "Remove File" on target "C:\Prueba1.txt"` (en un Windows en español, el aviso aparece traducido), y los archivos siguen existiendo.

### 5.3. Autocompletado

La tecla `Tab` completa **cmdlets, parámetros y rutas**. Pulsándola repetidamente se recorren las opciones. `Ctrl + Espacio` muestra la lista completa de opciones. También hay **predicciones** (PSReadLine) que se aceptan con la flecha derecha.

```powershell
Get-Pro<Tab>
Get-Process -Na<Tab>
Get-Service -Name Win<Ctrl+Espacio>
```

> **Recuerda:** El autocompletado ahorra errores de escritura y es la mejor forma de **descubrir** los parámetros de un cmdlet.

---

## 6. Objetos y la tubería

### 6.1. Todo es un objeto

Cuando un cmdlet devuelve algo, no devuelve texto sino **objetos**: estructuras con **propiedades** (datos) y **métodos** (acciones). La consola los muestra como tabla por comodidad, pero esa tabla es solo una presentación de **algunas** de sus propiedades.

```powershell
Get-Process -Name explorer
Get-Process -Name explorer | Select-Object *
```

El primero muestra unas pocas columnas. El segundo muestra **todas** las propiedades del objeto (decenas).

### 6.2. Propiedades y métodos con Get-Member

`Get-Member` revela de qué está hecho un objeto: es la herramienta de exploración más importante.

```powershell
Get-Process | Get-Member
Get-Process | Get-Member -MemberType Property
Get-Service | Get-Member -MemberType Method
```

Se accede a una propiedad con un punto:

```powershell
(Get-Date).Year
(Get-Process -Name explorer).WorkingSet
"hola".Length
"hola".ToUpper()
```

| Elemento | Qué es | Ejemplo |
|---|---|---|
| **Propiedad** | Un dato del objeto. | `.Length`, `.Name`, `.Year` |
| **Método** | Una acción del objeto, con paréntesis. | `.ToUpper()`, `.Kill()`, `.Split(",")` |
| **TypeName** | El tipo del objeto (primera línea de `Get-Member`). | `System.Diagnostics.Process` |

> **Captura 14-08** · `imagenes/capturas/tema14/14-08_get_member.png`
>
> **Cómo obtenerla:** ejecuta `Get-Service | Get-Member`.
>
> **Debe verse:** la línea `TypeName: System.ServiceProcess.ServiceController` y una tabla con propiedades (`Name`, `Status`, `DisplayName`, `StartType`) y métodos (`Start`, `Stop`, `Pause`...).

### 6.3. La tubería de objetos

La **tubería** (`|`) pasa los objetos que produce un comando al siguiente, **sin perder sus propiedades**.

```mermaid
flowchart LR
    A["Get-Service"] -->|"objetos<br/>ServiceController"| B["Where-Object<br/>Status -eq 'Running'"]
    B -->|"solo los<br/>que cumplen"| C["Sort-Object<br/>DisplayName"]
    C --> D["Select-Object<br/>Name, DisplayName"]
    D --> E["Out-Host<br/>(pantalla)"]
```

```powershell
Get-Service | Where-Object Status -eq Running | Sort-Object DisplayName | Select-Object Name, DisplayName
```

> **Importante:** Un comando puede enviar a otro **solo si el siguiente acepta ese tipo de objeto**. PowerShell empareja lo que llega con los parámetros del cmdlet de destino, por **valor** o por **nombre de propiedad**. Por eso `Get-Process -Name notepad | Stop-Process` funciona sin escribir nada más.

```powershell
Get-Process -Name notepad | Stop-Process
Get-Service -Name Spooler | Restart-Service
Get-LocalUser -Name invitado1 | Remove-LocalUser
```

---

## 7. Filtrar, ordenar y seleccionar

### 7.1. Where-Object

`Where-Object` (alias `?` y `where`) deja pasar **solo los objetos que cumplen una condición**.

```powershell
Get-Service | Where-Object Status -eq "Running"
Get-Service | Where-Object { $_.Status -eq "Running" -and $_.StartType -eq "Automatic" }
Get-ChildItem C:\Windows | Where-Object Length -gt 1MB
Get-Process | Where-Object { $_.CPU -gt 100 }
```

| Forma | Cuándo |
|---|---|
| `Where-Object Propiedad -operador Valor` | Condición simple (una sola). Más legible. |
| `Where-Object { $_.Propiedad -operador valor }` | Condiciones complejas, con `-and` y `-or`. |

`$_` representa **el objeto actual** que está pasando por la tubería (en versiones nuevas también `$PSItem`).

> **Importante:** `1MB`, `1KB`, `1GB` son **sufijos numéricos** válidos en PowerShell: `1MB` vale 1.048.576. Son muy cómodos para filtrar por tamaño.

> **Recuerda:** Filtra **lo antes posible**. Es más eficiente que un cmdlet reciba lo justo mediante sus propios parámetros (`Get-Process -Name chrome`) que traerlo todo y descartar después con `Where-Object`.

### 7.2. Select-Object

`Select-Object` (alias `select`) **elige propiedades** y **recorta** el número de objetos.

```powershell
Get-Process | Select-Object Name, Id, CPU
Get-Process | Select-Object -First 5
Get-Process | Sort-Object WS -Descending | Select-Object -First 3
Get-ChildItem | Select-Object -Last 2
Get-Process | Select-Object -ExpandProperty Name
```

| Parámetro | Descripción |
|---|---|
| `-Property` (o directamente nombres) | Elige las propiedades que se mantienen. |
| `-First N` / `-Last N` | Se queda con los N primeros o últimos. |
| `-Skip N` | Salta los N primeros. |
| `-Unique` | Elimina duplicados. |
| `-ExpandProperty` | Devuelve **solo el valor** de una propiedad, sin la cabecera. |

Además se pueden crear **propiedades calculadas**:

```powershell
Get-Process | Select-Object Name, @{Name="MB"; Expression={[math]::Round($_.WS / 1MB, 1)}} -First 5
```

La propiedad calculada es un **bloque** `@{Name="..."; Expression={...}}`: `Name` es el título de la columna y `Expression` el cálculo (`[math]::Round(número, decimales)` redondea).

> **Captura 14-09** · `imagenes/capturas/tema14/14-09_select_object.png`
>
> **Cómo obtenerla:** ejecuta el comando con la propiedad calculada anterior.
>
> **Debe verse:** una tabla con las columnas `Name` y `MB`, con los tamaños en megabytes redondeados.

### 7.3. Sort-Object y Group-Object

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5
Get-ChildItem C:\Windows | Sort-Object Extension, Name
Get-ChildItem C:\Windows -File | Group-Object Extension | Sort-Object Count -Descending | Select-Object -First 5
```

| Cmdlet | Descripción |
|---|---|
| `Sort-Object propiedad` | Ordena de menor a mayor. `-Descending` invierte. Se pueden dar varias propiedades. |
| `Group-Object propiedad` | Agrupa y cuenta: devuelve `Count`, `Name` y `Group`. |

### 7.4. Measure-Object

```powershell
Get-ChildItem C:\Windows -File | Measure-Object
Get-ChildItem C:\Windows -File | Measure-Object Length -Sum -Average -Maximum -Minimum
Get-Content C:\Windows\WindowsUpdate.log -ErrorAction SilentlyContinue | Measure-Object -Line -Word
```

`Measure-Object` cuenta y calcula (`-Sum`, `-Average`, `-Maximum`, `-Minimum`) sobre una propiedad. Con `-Line`, `-Word`, `-Character` se comporta como `wc` de Linux.

### 7.5. ForEach-Object

`ForEach-Object` (alias `%` y `foreach`) ejecuta un bloque **para cada objeto** que llega por la tubería.

```powershell
1..5 | ForEach-Object { $_ * 2 }
Get-ChildItem C:\Prueba | ForEach-Object { "$($_.Name) pesa $($_.Length) bytes" }
Get-Service | ForEach-Object { $_.Name.ToUpper() }
```

| Elemento | Descripción |
|---|---|
| `1..5` | El **operador de rango**: genera 1, 2, 3, 4, 5. |
| `$_` | El elemento actual. |
| `"$($_.Name)"` | Dentro de comillas dobles, una **expresión** se escribe como `$(...)`. |

> **Nota:** `ForEach-Object` (en la tubería) y la instrucción `foreach` (apartado del tema 16) se parecen pero no son lo mismo. La primera procesa cada objeto conforme llega; la segunda recorre una colección ya cargada.

---

## 8. Dar formato a la salida

PowerShell decide el formato de la salida, pero se puede cambiar con los cmdlets `Format-*`.

| Cmdlet | Formato | Cuándo |
|---|---|---|
| `Format-Table` (`ft`) | Tabla | Pocos campos, muchas filas. |
| `Format-List` (`fl`) | Lista, un campo por línea | Muchos campos. |
| `Format-Wide` (`fw`) | Columnas de un solo campo | Solo nombres. |
| `Out-GridView` | Ventana interactiva con filtro y orden | Explorar datos (necesita entorno gráfico). |

```powershell
Get-Process | Format-Table Name, Id, CPU -AutoSize
Get-Service Spooler | Format-List *
Get-Process | Format-Wide Name -Column 4
Get-Process | Out-GridView
```

> **Advertencia:** Los cmdlets `Format-*` generan **objetos de formato**, no datos. **Deben ir al final de la tubería**: después de un `Format-Table` ya no se puede filtrar ni exportar. Lo correcto es `Get-X | Where-Object ... | Select-Object ... | Format-Table`, y nunca `Get-X | Format-Table | Export-Csv`.

> **Captura 14-10** · `imagenes/capturas/tema14/14-10_out_gridview.png`
>
> **Cómo obtenerla:** ejecuta `Get-Process | Out-GridView -Title "Procesos"`.
>
> **Debe verse:** una ventana con la tabla de procesos, el cuadro **Filtrar** y las columnas que se pueden ordenar con un clic.

---

## 9. Exportar y guardar datos

PowerShell convierte los objetos a distintos formatos y los guarda o los lee.

```powershell
Get-Process | Out-File C:\procesos.txt
Get-Service | Export-Csv C:\servicios.csv -NoTypeInformation -Encoding UTF8
Import-Csv C:\servicios.csv | Select-Object -First 3
Get-Process | Select-Object Name, Id | ConvertTo-Json
Get-Process | Select-Object Name, Id | ConvertTo-Html | Out-File C:\procesos.html
Get-Process | Export-Clixml C:\procesos.xml
"texto" | Set-Content C:\nota.txt
Add-Content C:\nota.txt "otra línea"
Get-Content C:\nota.txt
Get-Content C:\Windows\System32\drivers\etc\hosts -Tail 5
```

| Cmdlet | Descripción |
|---|---|
| `Out-File` | Guarda **la salida tal como se ve** en un archivo de texto. `-Append` añade; `-Encoding` fija la codificación. |
| `Set-Content` / `Add-Content` | Escribe / añade texto al archivo. |
| `Get-Content` | Lee un archivo línea a línea. `-Tail N` las últimas, `-Wait` las sigue en vivo (como `tail -f`). |
| `Export-Csv` / `Import-Csv` | Guarda / lee objetos como CSV. `-NoTypeInformation` quita la línea de tipo (en PowerShell 5.1). |
| `ConvertTo-Json` / `ConvertFrom-Json` | Convierte a JSON y de vuelta. |
| `ConvertTo-Html` | Genera una tabla HTML. |
| `Export-Clixml` / `Import-Clixml` | Guarda los objetos completos para recuperarlos tal cual. |
| `Out-Null` | Descarta la salida. |
| `Tee-Object` | Muestra y guarda a la vez. |

> **Importante:** `>` y `>>` también funcionan en PowerShell, pero en Windows PowerShell 5.1 `>` escribe en **UTF-16**, lo que confunde a otros programas. Usa `Out-File -Encoding UTF8`, `Set-Content` o `Export-Csv -Encoding UTF8`.

> **Captura 14-11** · `imagenes/capturas/tema14/14-11_export_csv.png`
>
> **Cómo obtenerla:** ejecuta `Get-Service | Export-Csv C:\servicios.csv -NoTypeInformation -Encoding UTF8` y después `Import-Csv C:\servicios.csv | Select-Object -First 3`. Abre también el CSV con el Bloc de notas.
>
> **Debe verse:** el CSV con la cabecera `"Name","DisplayName","Status"...` y tres servicios leídos de vuelta.

---

## 10. Operadores de comparación

PowerShell **no usa** los símbolos `>`, `<` ni `==` para comparar (esos son redirecciones). Usa **operadores con guion**:

| Operador | Significado | Ejemplo |
|:-:|---|---|
| `-eq` | Igual | `5 -eq 5` |
| `-ne` | Distinto | `5 -ne 3` |
| `-gt` | Mayor que | `10 -gt 3` |
| `-ge` | Mayor o igual | `10 -ge 10` |
| `-lt` | Menor que | `2 -lt 3` |
| `-le` | Menor o igual | `2 -le 2` |
| `-like` | Coincide con comodines | `"Windows" -like "Win*"` |
| `-notlike` | No coincide | `"Linux" -notlike "Win*"` |
| `-match` | Coincide con **expresión regular** | `"abc123" -match "\d+"` |
| `-contains` | La colección **contiene** el valor | `@(1,2,3) -contains 2` |
| `-in` | El valor está **en** la colección | `2 -in @(1,2,3)` |
| `-and` / `-or` / `-not` (o `!`) | Lógicos | `($a -gt 1) -and ($a -lt 5)` |

Todos los operadores de texto **ignoran mayúsculas** por defecto. Para distinguirlas, se les antepone `c`: `-ceq`, `-clike`, `-cmatch`.

```powershell
"Hola" -eq "hola"
"Hola" -ceq "hola"
(Get-Service).Count -gt 100
```

> **Advertencia:** Es un error muy común escribir `if ($a > 5)`. Eso **no compara**: redirige la salida a un archivo llamado `5`. Se escribe `-gt`.

> **Nota:** Los operadores y su uso en `if` y bucles se amplían en los temas 15 y 16.

---

## 11. Navegación por proveedores (PSDrives)

PowerShell trata muchos almacenes de datos **como si fueran unidades de disco**, mediante **proveedores**. Los mismos cmdlets (`Get-ChildItem`, `Set-Location`, `New-Item`…) sirven para el sistema de archivos, el registro, las variables o los certificados.

```powershell
Get-PSDrive
Set-Location HKLM:\SOFTWARE\Microsoft
Get-ChildItem
Set-Location Env:
Get-ChildItem
Get-ChildItem Cert:\LocalMachine\Root | Select-Object -First 3
Set-Location C:\
```

| Unidad | Almacén |
|---|---|
| `C:`, `D:`… | Sistema de archivos |
| `HKLM:` | Registro: `HKEY_LOCAL_MACHINE` |
| `HKCU:` | Registro: `HKEY_CURRENT_USER` |
| `Env:` | Variables de entorno |
| `Variable:` | Variables de PowerShell |
| `Cert:` | Almacenes de certificados |
| `Alias:` y `Function:` | Alias y funciones definidos |

Las **variables de entorno** se leen y escriben con `$env:`:

```powershell
$env:USERNAME
$env:COMPUTERNAME
$env:PATH -split ";"
$env:MIVAR = "hola"
```

Y el **registro** se lee igual que si fuesen carpetas:

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion" | Select-Object ProductName, DisplayVersion, CurrentBuild
```

> **Captura 14-12** · `imagenes/capturas/tema14/14-12_psdrive_registro.png`
>
> **Cómo obtenerla:** ejecuta `Get-PSDrive` y después el `Get-ItemProperty` anterior.
>
> **Debe verse:** la lista de unidades (`C`, `Env`, `HKCU`, `HKLM`, `Cert`, `Variable`...) y una fila con `ProductName` (Windows 10 Pro: es un valor histórico que Windows 11 mantiene), `DisplayVersion` (por ejemplo, `24H2`) y `CurrentBuild`.

> **Advertencia:** Cambiar el registro con `Set-ItemProperty` o `Remove-Item` puede **dejar el sistema inestable**. Haz una instantánea de la VM y exporta la clave antes (`reg export`).

> **Nota:** Que la clave de Windows 11 siga diciendo «Windows 10» en `ProductName` es un detalle conocido: `ProductName` no se actualizó. Para identificar Windows 11 se usa el número de compilación (22000 o superior).

---

## 12. Cmdlets de administración habituales

Una pequeña colección de cmdlets que se usan a diario. Muchos se han visto ya en otros temas:

| Área | Cmdlets | Tema |
|---|---|---|
| **Archivos** | `Get-ChildItem`, `Copy-Item`, `Move-Item`, `Remove-Item`, `New-Item`, `Test-Path`, `Get-Content`, `Get-FileHash` | 3, 7 |
| **Procesos** | `Get-Process`, `Start-Process`, `Stop-Process`, `Wait-Process` | 12 |
| **Servicios** | `Get-Service`, `Start-Service`, `Stop-Service`, `Restart-Service`, `Set-Service` | 12 |
| **Usuarios y grupos** | `Get-LocalUser`, `New-LocalUser`, `Get-LocalGroup`, `Add-LocalGroupMember` | 8 |
| **Permisos** | `Get-Acl`, `Set-Acl` | 8 |
| **Red** | `Get-NetIPAddress`, `New-NetIPAddress`, `Test-NetConnection`, `Get-NetAdapter` | 9 |
| **Recursos compartidos** | `Get-SmbShare`, `New-SmbShare`, `Get-SmbShareAccess` | 9 |
| **Cortafuegos** | `Get-NetFirewallRule`, `New-NetFirewallRule` | 9, 10 |
| **Discos** | `Get-Disk`, `Get-Partition`, `Get-Volume`, `New-Partition`, `Format-Volume` | 3 |
| **Eventos** | `Get-WinEvent`, `Get-EventLog` | 12 |
| **Sistema** | `Get-ComputerInfo`, `Get-CimInstance`, `Restart-Computer`, `Stop-Computer`, `Rename-Computer` | 4, 12 |
| **Actualizaciones** | `Get-HotFix` | 10 |
| **Seguridad** | `Get-BitLockerVolume`, `Get-MpComputerStatus`, `Get-ExecutionPolicy` | 10 |

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber, CsTotalPhysicalMemory
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, LastBootUpTime
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 3
Get-Volume | Format-Table DriveLetter, FileSystemLabel, Size, SizeRemaining
```

> **Captura 14-13** · `imagenes/capturas/tema14/14-13_get_computerinfo.png`
>
> **Cómo obtenerla:** ejecuta los dos primeros comandos anteriores.
>
> **Debe verse:** el nombre del producto (**Windows 11 Pro**), la versión, el número de compilación, la memoria y la fecha del último arranque.

> **Nota:** `Get-WmiObject` es la forma antigua de consultar WMI y está **obsoleta**. En su lugar se usa `Get-CimInstance`, que es la que funciona también en PowerShell 7. De igual modo, `wmic` (CMD) está retirado de Windows 11 24H2.

---

## 13. Módulos

Un **módulo** es un paquete de cmdlets, funciones y otros elementos. Windows 11 incluye muchos (`Microsoft.PowerShell.LocalAccounts`, `NetTCPIP`, `Storage`, `SmbShare`…), y se cargan **automáticamente** al usar uno de sus comandos.

```powershell
Get-Module
Get-Module -ListAvailable
Get-Module -ListAvailable | Measure-Object
Get-Command -Module Storage | Select-Object -First 5
Import-Module Storage
Find-Module -Name PSWindowsUpdate
Install-Module -Name PSWindowsUpdate -Scope CurrentUser
```

| Cmdlet | Descripción |
|---|---|
| `Get-Module` | Módulos **cargados** en la sesión. |
| `Get-Module -ListAvailable` | Módulos **instalados** y disponibles. |
| `Import-Module` | Carga un módulo (casi nunca hace falta: se carga solo). |
| `Find-Module` | Busca módulos en la **PowerShell Gallery** (repositorio público). |
| `Install-Module` | Descarga e instala un módulo de la Gallery. |
| `Update-Module` / `Uninstall-Module` | Actualiza y desinstala. |
| `Remove-Module` | Descarga el módulo de la sesión (no lo desinstala). |

> **Captura 14-14** · `imagenes/capturas/tema14/14-14_get_module.png`
>
> **Cómo obtenerla:** ejecuta `Get-Module -ListAvailable | Select-Object Name, Version | Sort-Object Name | Select-Object -First 15`.
>
> **Debe verse:** una lista de módulos con su versión, entre ellos `Microsoft.PowerShell.Management`, `NetAdapter`, `SmbShare` y `Storage`.

> **Advertencia:** `Install-Module` instala software de terceros desde Internet con permisos del usuario. Instala solo módulos de autores fiables, y revisa su página en la PowerShell Gallery (descargas, autor, código) antes de hacerlo. La primera vez, PowerShell pedirá instalar el proveedor **NuGet** y confiar en el repositorio **PSGallery**.

> **Nota:** En Windows PowerShell 5.1, `Install-Module` puede fallar con un error de conexión si el sistema no usa TLS 1.2. Se resuelve con `[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12` antes de instalar.

Los módulos propios se estudian en el tema 17.

---

## 14. Política de ejecución

La **política de ejecución** (*execution policy*) decide **qué guiones `.ps1` puede ejecutar** PowerShell. Es una **protección contra errores**, no un mecanismo de seguridad contra un atacante: puede esquivarse, y su objetivo es evitar que un usuario ejecute un guion sin querer.

| Política | Comportamiento |
|---|---|
| **Restricted** | No se ejecuta ningún guion. Solo comandos sueltos. **Valor por defecto en Windows cliente.** |
| **AllSigned** | Solo se ejecutan guiones **firmados** por un editor de confianza. |
| **RemoteSigned** | Los guiones **locales** se ejecutan; los **descargados** deben estar firmados. **Valor por defecto en Windows Server.** |
| **Unrestricted** | Se ejecuta todo (avisa con los descargados). |
| **Bypass** | No se bloquea ni se avisa de nada. |
| **Undefined** | No hay política en ese ámbito. |

Y se aplica por **ámbitos** (de mayor a menor prioridad): `MachinePolicy`, `UserPolicy`, `Process`, `CurrentUser`, `LocalMachine`.

```powershell
Get-ExecutionPolicy
Get-ExecutionPolicy -List
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
Set-ExecutionPolicy Bypass -Scope Process
powershell.exe -ExecutionPolicy Bypass -File .\guion.ps1
Unblock-File .\descargado.ps1
```

| Comando | Descripción |
|---|---|
| `Get-ExecutionPolicy -List` | Muestra la política de **cada ámbito**. |
| `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` | Permite guiones locales **solo para el usuario actual**. No necesita administrador. |
| `Set-ExecutionPolicy Bypass -Scope Process` | Se salta la política **solo en esta ventana**. Al cerrar, desaparece. |
| `Unblock-File` | Quita la marca de «descargado de Internet» a un guion. |

> **Captura 14-15** · `imagenes/capturas/tema14/14-15_execution_policy.png`
>
> **Cómo obtenerla:** ejecuta `Get-ExecutionPolicy -List`. Crea un archivo `hola.ps1` con `'Write-Host "Hola"' | Out-File hola.ps1` e intenta ejecutarlo con `.\hola.ps1`. Después ejecuta `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` y repite.
>
> **Debe verse:** la tabla de ámbitos, el error **No se puede cargar el archivo ... porque la ejecución de scripts está deshabilitada en este sistema**, y después la ejecución correcta.

> **Importante:** Para empezar el curso, la opción más segura y cómoda es `RemoteSigned` en el ámbito `CurrentUser`: permite los guiones propios sin necesidad de ser administrador y sigue protegiendo frente a los descargados. Evita `Unrestricted` y no uses `-Scope LocalMachine` salvo necesidad.

> **Advertencia:** Si se descarga un guion de Internet y no se lee antes, la política **no te protege de su contenido**. Lee siempre lo que vas a ejecutar.

---

## 15. Perfil de PowerShell

El **perfil** es un guion `.ps1` que PowerShell ejecuta **al abrirse**. Sirve para definir alias, funciones y ajustes propios. Hay varios, según a quién afecten y qué programa lo use. El más habitual es el del usuario actual en la consola:

```powershell
$PROFILE
Test-Path $PROFILE
New-Item -ItemType File -Path $PROFILE -Force
notepad $PROFILE
```

Se puede añadir, por ejemplo:

```powershell
Set-Alias -Name np -Value notepad
function ll { Get-ChildItem -Force | Format-Table Mode, LastWriteTime, Length, Name -AutoSize }
Set-Location C:\
```

> **Nota:** Si el perfil no se ejecuta al abrir PowerShell, comprueba la **política de ejecución** (apartado 14): con `Restricted` el perfil se ignora.

> **Recuerda:** Es el equivalente de `~/.bashrc` en Linux.

---

## 16. Equivalencias con CMD y Linux

| Tarea | CMD | PowerShell | Linux |
|---|---|---|---|
| Listar | `dir` | `Get-ChildItem` | `ls` |
| Listar recursivo | `dir /s` | `Get-ChildItem -Recurse` | `ls -R` / `find` |
| Ver archivo | `type` | `Get-Content` | `cat` |
| Últimas líneas | no hay | `Get-Content -Tail 5` | `tail -n 5` |
| Seguir un log | no hay | `Get-Content -Wait` | `tail -f` |
| Buscar texto | `findstr` | `Select-String` | `grep` |
| Contar líneas | no hay | `Measure-Object -Line` | `wc -l` |
| Ordenar | `sort` | `Sort-Object` | `sort` |
| Primeras líneas | no hay | `Select-Object -First 5` | `head -n 5` |
| Variables de entorno | `%PATH%` | `$env:PATH` | `$PATH` |
| Procesos | `tasklist` | `Get-Process` | `ps` |
| Servicios | `sc query` | `Get-Service` | `systemctl` |
| Ayuda | `comando /?` | `Get-Help` | `man` |
| Historial | `F7` | `Get-History` | `history` |
| Tuberías | Texto | **Objetos** | Texto |
| Descartar salida | `> nul` | `Out-Null` o `$null` | `> /dev/null` |

> **Recuerda:** Aunque los alias hagan que `ls`, `cat` o `grep` parezcan existir, **`grep` no existe** en PowerShell. Su equivalente es `Select-String`.

---

## 17. Resumen de comandos

| Tarea | Comando |
|---|---|
| Versión de PowerShell | `$PSVersionTable` |
| Buscar un comando | `Get-Command *nombre*` |
| Ayuda con ejemplos | `Get-Help cmdlet -Examples` |
| Actualizar la ayuda | `Update-Help` (como administrador) |
| Ver propiedades de un objeto | `... \| Get-Member` |
| Ver todas las propiedades | `... \| Select-Object *` |
| Filtrar | `... \| Where-Object Propiedad -eq valor` |
| Elegir columnas | `... \| Select-Object Prop1, Prop2` |
| Ordenar | `... \| Sort-Object Prop -Descending` |
| Contar y sumar | `... \| Measure-Object Prop -Sum` |
| Recorrer objetos | `... \| ForEach-Object { $_.Prop }` |
| Simular | `-WhatIf` |
| Pedir confirmación | `-Confirm` |
| Guardar a texto | `... \| Out-File archivo -Encoding UTF8` |
| Guardar a CSV | `... \| Export-Csv archivo -NoTypeInformation -Encoding UTF8` |
| Leer un CSV | `Import-Csv archivo` |
| Unidades de PowerShell | `Get-PSDrive` |
| Variable de entorno | `$env:NOMBRE` |
| Módulos instalados | `Get-Module -ListAvailable` |
| Instalar un módulo | `Install-Module nombre -Scope CurrentUser` |
| Ver la política | `Get-ExecutionPolicy -List` |
| Permitir guiones propios | `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` |
| Ver el perfil | `$PROFILE` |
