# La línea de comandos: CMD y PowerShell

## Índice

1. [CMD y PowerShell: qué son](#1-cmd-y-powershell-qué-son)
2. [Abrir la consola](#2-abrir-la-consola)
3. [Comandos básicos de CMD](#3-comandos-básicos-de-cmd)
   - [Navegar y gestionar archivos](#31-navegar-y-gestionar-archivos)
   - [Redirecciones y tuberías](#32-redirecciones-y-tuberías)
   - [Información, procesos y red](#33-información-procesos-y-red)
   - [Ficheros por lotes (.bat)](#34-ficheros-por-lotes-bat)
   - [Personalizar la consola](#35-personalizar-la-consola)
4. [PowerShell: cmdlets y ayuda](#4-powershell-cmdlets-y-ayuda)
5. [Objetos y tubería](#5-objetos-y-tubería)
6. [Filtrar, ordenar y exportar](#6-filtrar-ordenar-y-exportar)
7. [Administración con cmdlets](#7-administración-con-cmdlets)
8. [Política de ejecución](#8-política-de-ejecución)
9. [Equivalencias entre CMD, PowerShell y Linux](#9-equivalencias-entre-cmd-powershell-y-linux)

---

## 1. CMD y PowerShell: qué son

Windows tiene dos intérpretes de comandos:

| | CMD (`cmd.exe`) | PowerShell |
|---|---|---|
| Origen | Heredado de MS-DOS. | Creado por Microsoft en 2006 para administrar sistemas. |
| Procesa | **Texto**. | **Objetos** con propiedades y métodos. |
| Scripts | `.bat` o `.cmd`, limitados. | `.ps1`, un lenguaje completo con funciones y errores. |
| Dónde se usa | Entornos de recuperación, instalador, equipos antiguos. | Administración diaria y automatización. |

En este curso se trabaja con **Windows PowerShell 5.1**, la versión que **viene instalada** en Windows 11. Existe también **PowerShell 7**, multiplataforma y de instalación aparte, con casi los mismos comandos.

> **Recuerda:** Aunque el trabajo diario se hace en PowerShell, CMD sigue siendo necesario: funciona en el **entorno de recuperación** y en el instalador (`Shift + F10`), y muchas herramientas clásicas (`ipconfig`, `ping`, `diskpart`, `icacls`) se usan igual en las dos consolas.

---

## 2. Abrir la consola

| Forma | Cómo |
|---|---|
| **Terminal de Windows** | Clic derecho sobre Inicio (`Win + X`) y **Terminal**. Es la aplicación moderna con pestañas, donde se ejecuta PowerShell, CMD o Linux. |
| **Ejecutar** | `Win + R`, escribe `cmd` o `powershell`. |
| **Desde el Explorador** | Escribe `cmd` o `powershell` en la barra de direcciones: se abre en esa carpeta. |
| **Como administrador** | `Win + X`, **Terminal (administrador)**, o `Ctrl + Mayús + Intro` desde el cuadro de búsqueda de Inicio. |

Una consola con permisos elevados lleva **Administrador** en el título. Muchos comandos de administración (usuarios, discos, servicios) solo funcionan así.

> **Captura 08-01** · `imagenes/capturas/tema08/08-01_terminal_administrador.png`
>
> **Cómo obtenerla:** pulsa `Win + X` y elige **Terminal (administrador)**; acepta el aviso del UAC.
>
> **Debe verse:** la ventana de Terminal con la palabra **Administrador** en la barra de título y el prompt de PowerShell.

---

## 3. Comandos básicos de CMD

### 3.1. Navegar y gestionar archivos

El prompt `C:\Users\admin>` indica la **unidad** y la **carpeta actual**. Los comandos siguientes sirven en CMD y, casi todos, también en PowerShell (que los trata como alias):

| Comando | Descripción |
|---|---|
| `dir` | Lista el contenido de la carpeta (`/a` incluye ocultos, `/s` recursivo). |
| `cd ruta` | Cambia de carpeta. `cd ..` sube un nivel; `cd /d D:\Datos` cambia también de unidad. |
| `mkdir carpeta` | Crea una carpeta. |
| `copy origen destino` | Copia archivos. |
| `move origen destino` | Mueve o renombra. |
| `ren viejo nuevo` | Cambia el nombre. |
| `del archivo` | Borra archivos. |
| `rmdir /s /q carpeta` | Borra una carpeta con todo su contenido. |
| `type archivo` | Muestra el contenido de un archivo de texto. |
| `attrib +h archivo` | Cambia atributos (`+h` oculto, `+r` solo lectura). |
| `robocopy origen destino /E` | Copia robusta de carpetas (también `/MIR` para espejo). |
| `xcopy origen destino /E` | Copia carpetas con sus subcarpetas, incluidas las vacías. Si el destino no existe, pregunta si es archivo (`F`) o carpeta (`D`), salvo que se añada `/I`. Si el archivo ya existe, pregunta si sobrescribir (`S`, `N` o `T` para todo). |
| `tree` y `tree /f` | Dibuja el árbol de carpetas; con `/f` incluye también los archivos. |
| `comp archivo1 archivo2` | Compara dos archivos y avisa si tienen **tamaños diferentes** o contenido distinto. |
| `copy con archivo.txt` | Crea un archivo escribiendo su contenido en la consola. Se termina con `Ctrl + Z` e Intro. |

Varias carpetas se pueden crear con una sola orden indicando todas las rutas, por ejemplo `mkdir INFORMATICA INFORMATICA\SMR1 INFORMATICA\SMR2`. Además, `md` y `rd` son abreviaturas de `mkdir` y `rmdir`.

Con `dir` se controla cómo se muestra el resultado mediante conmutadores que se pueden combinar:

| Conmutador | Descripción |
|---|---|
| `/o-n` | Ordena por nombre en orden **inverso** (`/o` ordena; `n` nombre, `s` tamaño, `d` fecha; el signo `-` invierte el orden). |
| `/ah` | Muestra solo los archivos **ocultos** (`/a` filtra por atributo, `h` oculto). |
| `/s` | Recorre también las **subcarpetas**. |
| `/ad` | Muestra solo las **carpetas** (`/a` filtra por atributo, `d` directorio). |
| `/q` | Añade una columna con el **propietario** de cada archivo y carpeta. Se combina con otros: `dir /ad /q`. |

**Rutas absolutas y relativas con `cd`.** Una ruta **absoluta** empieza en la raíz de la unidad (`\Users\admin\INFORMATICA`) y vale desde cualquier carpeta. Una ruta **relativa** parte de la carpeta actual:

| Orden | Qué hace |
|---|---|
| `cd INFORMATICA` | Entra en una subcarpeta de la carpeta actual (ruta relativa). |
| `cd ..` | Sube un nivel. |
| `cd ..\..` | Sube dos niveles de una vez. |
| `cd \Users\admin\INFORMATICA\FPB1` | Va a esa carpeta desde cualquier sitio (ruta absoluta). |
| `cd \` | Va a la raíz de la unidad. |

Las rutas absolutas no sirven solo para `cd`, valen en cualquier orden: `type \Users\admin\INFORMATICA\fichero1.txt` muestra un archivo que está en otra carpeta, y `ren \Users\admin\INFORMATICA\SMR1\doc1.txt NuevoDoc2.doc` lo renombra sin entrar en su carpeta (en `ren`, el nombre nuevo va **sin ruta**).

**Copiar con comodines.** `copy` copia solo archivos, **no subcarpetas**. Con comodines se eligen varios a la vez, y si no hay ninguno que coincida da error:

```powershell
copy INFORMATICA\FPB1\FPB2\*.txt PrincipalBackupTextos\
copy INFORMATICA\FPB1\*.* PrincipalBackupTextos\
```

La primera copia todos los `.txt` de esa carpeta a `PrincipalBackupTextos`. La segunda falla con **El sistema no puede encontrar el archivo especificado** porque `FPB1` solo contiene una subcarpeta y ningún archivo. Para copiar un árbol completo se usa `xcopy /E /I origen destino`: `/E` incluye subcarpetas (también las vacías) e `/I` indica que el destino es una **carpeta**, para que no pregunte si es archivo o carpeta.

**Atributos con `attrib`.** Sin parámetros muestra los atributos de los archivos de la carpeta. Con `+` se activa un atributo y con `-` se quita:

| Atributo | Letra | Efecto |
|---|:-:|---|
| Solo lectura | `r` | El archivo no se puede modificar ni borrar sin quitar antes el atributo. |
| Oculto | `h` | No aparece en `dir` ni en el Explorador (salvo `dir /ah` o **Mostrar elementos ocultos**). |
| Archivo | `a` | Marca que el archivo ha cambiado desde la última copia de seguridad. |
| Sistema | `s` | Archivo del sistema, tratado como oculto por defecto. |

```powershell
attrib +h +r tema1.txt
dir /ah
attrib
attrib -h -r tema1.txt
```

Tras `+h +r`, `dir` ya **no muestra** el archivo; `dir /ah` sí. Los comodines permiten ocultar varios a la vez: `attrib +h *.*`.

> **Importante:** Un archivo **oculto** solo admite cambios de atributos si se indica también `-h`. Si se intenta `attrib -r tema1.txt` o `attrib -a tema1.txt` sobre un archivo oculto, `attrib` responde **El archivo oculto no se restablece** y no hace nada. La forma correcta de volver a mostrarlo es `attrib -h tema1.txt` (y `-r` si también es de solo lectura).

**Buscar texto con `find`.** `find "texto" archivo` muestra las líneas del archivo que contienen ese texto. Si no hay ninguna coincidencia, solo escribe la cabecera con el nombre del archivo:

| Opción | Descripción |
|---|---|
| `/i` | No distingue mayúsculas de minúsculas (**por defecto sí las distingue**). |
| `/n` | Antepone el número de línea. |
| `/c` | Muestra solo **cuántas** líneas coinciden. |
| `/v` | Muestra las líneas que **no** contienen el texto. |

```powershell
find "sistemas" tema1.txt
find /i /n "TEMA" tema1.txt
```

Los **comodines** `*` (cualquier texto) y `?` (un carácter) sirven para elegir varios archivos: `del *.tmp`. Las rutas con espacios van entre **comillas**: `cd "C:\Program Files"`. Para ayuda, `comando /?`.

```powershell
mkdir INFORMATICA INFORMATICA\SMR1 INFORMATICA\FPB1
cd INFORMATICA
copy con fichero1.txt
type fichero1.txt > CopiaFichero1.txt
tree /f
```

Este ejemplo crea tres carpetas, escribe un archivo directamente desde la consola, hace una copia con una redirección y comprueba el resultado dibujando el árbol con los archivos.

> **Advertencia:** `del` y `rmdir /s` **no usan la Papelera**: lo borrado no se recupera. `robocopy /MIR` **elimina** del destino lo que no esté en el origen.

### 3.2. Redirecciones y tuberías

| Símbolo | Descripción |
|---|---|
| `>` | Envía la salida a un archivo, **sobrescribiéndolo**. |
| `>>` | Añade la salida al final de un archivo. |
| `2>` | Redirige los **errores**. |
| `\|` | La **tubería**: la salida de un comando es la entrada del siguiente. |
| `&&` | Ejecuta el segundo comando solo si el primero tuvo éxito. |

```powershell
ipconfig /all > C:\Temp\red.txt
dir C:\Windows | find "log"
```

### 3.3. Información, procesos y red

| Comando | Descripción |
|---|---|
| `systeminfo` | Edición, versión, memoria, hotfixes y configuración del equipo. |
| `hostname`, `whoami` | Nombre del equipo y usuario actual (`whoami /groups` muestra sus grupos). |
| `tasklist`, `taskkill /pid 1234 /f` | Lista procesos y termina uno. |
| `sc query`, `net start`, `net stop servicio` | Consulta, inicia y para servicios. |
| `ipconfig /all`, `ipconfig /flushdns` | Configuración IP completa y vaciado de la caché DNS. |
| `ping 192.168.56.10`, `tracert`, `nslookup` | Conectividad, ruta y resolución de nombres. |
| `netstat -ano` | Conexiones y puertos abiertos, con el PID del proceso. |
| `chkdsk`, `sfc /scannow` | Comprueba el disco y repara archivos de sistema. |

### 3.4. Ficheros por lotes (.bat)

Un **fichero por lotes** (`.bat` o `.cmd`) es un archivo de texto con comandos de CMD, uno por línea, que se ejecutan en orden. Se sigue encontrando en equipos antiguos, en scripts de inicio y en instaladores, así que conviene saber **leerlo**:

```bat
@echo off
echo Copia de seguridad en curso...
robocopy C:\Datos D:\Copia /E
if %errorlevel% leq 7 (echo Copia correcta) else (echo Hubo errores)
pause
```

| Elemento | Descripción |
|---|---|
| `@echo off` | No muestra cada comando al ejecutarlo. |
| `echo` | Escribe un mensaje. |
| `%errorlevel%` | **Código de salida** del último comando (0 suele ser éxito; `robocopy` usa de 0 a 7 como éxito). |
| `pause` | Espera una tecla. |
| `rem` o `::` | Comentario. |

> **Nota:** Para escribir automatizaciones nuevas se usa PowerShell (tema 9): es más claro, controla los errores y trabaja con objetos.

### 3.5. Personalizar la consola

Además de ejecutar órdenes, CMD permite cambiar el aspecto de la ventana. Estos cambios solo duran **mientras la ventana está abierta**.

| Comando | Descripción |
|---|---|
| `ver` | Muestra la versión de Windows (por ejemplo, `10.0.26100`; la compilación coincide con la de `winver`). |
| `date /t` y `time /t` | Muestran la fecha y la hora **sin pedir que se cambien**. |
| `title texto` | Cambia el título de la ventana. |
| `color 06` | Cambia los colores: el primer dígito es el **fondo** y el segundo, el **texto** (`color /?` lista los 16 valores). |
| `prompt $p$g` | Cambia el aspecto del símbolo del sistema. `$p` es la ruta actual, `$g` el signo `>` y `$d` la fecha; `prompt $p$g` restaura el estándar. |
| `cls` | Limpia la pantalla. |
| `help` | Lista los comandos de CMD; `help comando` explica uno. |

> **Nota:** `prompt $d` muestra la fecha como prompt. Si se prueba, se restaura después con `prompt $p$g`.

---

## 4. PowerShell: cmdlets y ayuda

Los comandos de PowerShell se llaman **cmdlets** y siguen el patrón **Verbo-Sustantivo**: `Get-Process`, `Set-Location`, `New-Item`, `Remove-Item`. Los verbos son siempre los mismos (`Get`, `Set`, `New`, `Remove`, `Start`, `Stop`), lo que hace fácil adivinar un comando.

Para descubrir y entender comandos:

```powershell
Get-Command *service*
Get-Help Get-Service -Examples
Update-Help
```

| Cmdlet | Descripción |
|---|---|
| `Get-Command` | Busca comandos por nombre (admite comodines). |
| `Get-Help cmdlet` | Muestra la ayuda. Opciones: `-Examples`, `-Full`, `-Online`. |
| `Update-Help` | Descarga la ayuda completa (como administrador y con Internet). |
| `Get-Member` | Muestra las propiedades y métodos de un objeto (apartado 5). |

Muchos cmdlets tienen **alias** cortos: `ls` o `dir` son `Get-ChildItem`; `cd` es `Set-Location`; `cat` es `Get-Content`; `cls` es `Clear-Host`. La tecla `Tab` completa nombres de cmdlets, parámetros y rutas.

Los **parámetros** modifican el comportamiento y llevan guion: `Get-ChildItem -Path C:\Windows -Recurse`. Hay parámetros comunes a todos los cmdlets que cambian algo: `-WhatIf` (muestra qué haría **sin hacerlo**), `-Confirm` (pide confirmación) y `-Verbose`.

> **Recuerda:** Antes de ejecutar un cmdlet destructivo, prueba con `-WhatIf`: `Remove-Item C:\Datos\* -Recurse -WhatIf`.

---

## 5. Objetos y tubería

En CMD, un comando devuelve **texto**. En PowerShell devuelve **objetos**: elementos con propiedades (datos) y métodos (acciones). Un `Get-Process` no devuelve líneas de texto, sino objetos proceso con `Name`, `Id`, `CPU`, `WorkingSet`...

```powershell
Get-Process | Get-Member
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, CPU, Id
```

La **tubería** (`|`) pasa los **objetos** de un cmdlet al siguiente, sin convertirlos a texto. Así se encadenan operaciones:

| Cmdlet | Qué hace |
|---|---|
| `Where-Object` | **Filtra** los objetos que cumplen una condición. |
| `Select-Object` | **Elige** propiedades (`-Property`) o cuántos objetos (`-First`, `-Last`). |
| `Sort-Object` | **Ordena** por una propiedad (`-Descending`). |
| `Group-Object` | **Agrupa** por una propiedad y cuenta. |
| `Measure-Object` | **Cuenta o calcula** (suma, media, máximo). |
| `ForEach-Object` | Ejecuta un bloque para **cada** objeto. |

> **Captura 08-02** · `imagenes/capturas/tema08/08-02_pipeline.png`
>
> **Cómo obtenerla:** en PowerShell, ejecuta `Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, CPU, Id`.
>
> **Debe verse:** una tabla de cinco procesos con las columnas Name, CPU e Id.

---

## 6. Filtrar, ordenar y exportar

Para filtrar se usan los **operadores de comparación**, que van con guion:

| Operador | Significado |
|---|---|
| `-eq`, `-ne` | Igual, distinto. |
| `-gt`, `-ge`, `-lt`, `-le` | Mayor, mayor o igual, menor, menor o igual. |
| `-like`, `-notlike` | Coincide con un patrón con comodines (`*.log`). |
| `-match` | Coincide con una **expresión regular**. |
| `-and`, `-or`, `-not` | Operadores lógicos. |

En `Where-Object`, el objeto actual se llama `$_`:

```powershell
Get-Service | Where-Object { $_.Status -eq "Running" -and $_.Name -like "w*" }
Get-ChildItem C:\Windows\System32 -File | Where-Object Length -gt 10MB | Select-Object Name, Length
```

La salida se puede **formatear** y **exportar**:

```powershell
Get-Process | Select-Object Name, Id | Format-Table -AutoSize
Get-Service | Export-Csv C:\Temp\servicios.csv -NoTypeInformation
Get-Process | ConvertTo-Json | Out-File C:\Temp\procesos.json
Get-Process | Out-File C:\Temp\procesos.txt
```

| Cmdlet | Descripción |
|---|---|
| `Format-Table`, `Format-List` | Muestran la salida en tabla o en lista (con `-Property *`, todas las propiedades). |
| `Export-Csv` | Guarda objetos en un CSV. `Import-Csv` los lee de nuevo como objetos. |
| `ConvertTo-Json`, `ConvertTo-Html` | Convierte objetos a JSON o a una página HTML. |
| `Out-File` | Guarda la salida como texto. |
| `Out-GridView` | Muestra los datos en una ventana filtrable. |

> **Importante:** Los cmdlets `Format-*` producen texto para **mostrar**: deben ir **al final** de la tubería. Si después se quiere seguir procesando, hay que hacerlo antes de formatear.

---

## 7. Administración con cmdlets

Los cmdlets de uso más habitual para administrar un equipo:

| Área | Cmdlets |
|---|---|
| **Archivos** | `Get-ChildItem`, `New-Item`, `Copy-Item`, `Move-Item`, `Remove-Item`, `Get-Content`, `Set-Content`. |
| **Procesos** | `Get-Process`, `Start-Process`, `Stop-Process`. |
| **Servicios** | `Get-Service`, `Start-Service`, `Stop-Service`, `Restart-Service`, `Set-Service`. |
| **Discos** | `Get-Disk`, `Get-Partition`, `Get-Volume` (tema 2). |
| **Usuarios y grupos** | `Get-LocalUser`, `New-LocalUser`, `Get-LocalGroup`, `Add-LocalGroupMember` (tema 5). |
| **Permisos** | `Get-Acl`, `Set-Acl` (tema 5). |
| **Red** | `Get-NetIPAddress`, `Get-NetAdapter`, `Test-Connection`, `New-NetFirewallRule`. |
| **Sistema** | `Get-ComputerInfo`, `Rename-Computer`, `Restart-Computer`, `Get-HotFix`. |

PowerShell trata otros almacenes como si fueran unidades: el **registro** (`HKLM:` y `HKCU:`), los **certificados** (`Cert:`) y las **variables de entorno** (`Env:`). Los mismos cmdlets sirven para todos:

```powershell
Get-ChildItem HKLM:\SOFTWARE\Microsoft | Select-Object -First 5
Get-ChildItem Env:
```

> **Nota:** `Get-ChildItem` sobre `HKLM:` lista claves del registro, igual que sobre `C:` lista archivos. Es la idea de los **proveedores** (*PSDrives*): una misma interfaz para almacenes distintos.

---

## 8. Política de ejecución

Por defecto, Windows PowerShell **no ejecuta guiones** `.ps1` (los comandos escritos a mano sí). Es una medida de seguridad llamada **política de ejecución**:

```powershell
Get-ExecutionPolicy
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

| Política | Efecto |
|---|---|
| `Restricted` | No se ejecuta ningún guion (valor por defecto en Windows cliente). |
| `RemoteSigned` | Se ejecutan los guiones locales; los descargados deben estar firmados. **Recomendada** para el trabajo normal. |
| `AllSigned` | Todos los guiones deben estar firmados. |
| `Bypass` | No se bloquea nada y no hay avisos. Solo para pruebas. |

> **Advertencia:** La política de ejecución **no es una barrera de seguridad**: se evita fácilmente, y solo evita ejecuciones accidentales. No cambies a `Bypass` para resolver un problema sin saber qué guion vas a ejecutar.

---

## 9. Equivalencias entre CMD, PowerShell y Linux

| Tarea | CMD | PowerShell | Linux |
|---|---|---|---|
| Listar | `dir` | `Get-ChildItem` (`ls`) | `ls` |
| Cambiar de carpeta | `cd` | `Set-Location` (`cd`) | `cd` |
| Mostrar un archivo | `type` | `Get-Content` (`cat`) | `cat` |
| Copiar | `copy` | `Copy-Item` | `cp` |
| Borrar | `del` | `Remove-Item` | `rm` |
| Procesos | `tasklist` | `Get-Process` | `ps` |
| Terminar un proceso | `taskkill` | `Stop-Process` | `kill` |
| Buscar texto | `find`, `findstr` | `Select-String` | `grep` |
| Configuración de red | `ipconfig` | `Get-NetIPAddress` | `ip a` |
| Variables | `%VAR%` | `$env:VAR` | `$VAR` |

> **Recuerda:** En PowerShell muchos alias de Linux (`ls`, `cat`, `cp`) existen, pero **no son** los programas de Linux: son alias de cmdlets, y sus opciones son distintas.
