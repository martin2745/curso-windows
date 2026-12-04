# Monitorización

## Índice

1. [Por qué monitorizar](#1-por-qué-monitorizar)
2. [Administrador de tareas](#2-administrador-de-tareas)
   - [Pestañas](#21-pestañas)
   - [Operaciones habituales](#22-operaciones-habituales)
   - [Desde PowerShell](#23-desde-powershell)
3. [Monitor de recursos](#3-monitor-de-recursos)
4. [Monitor de rendimiento](#4-monitor-de-rendimiento)
   - [Contadores](#41-contadores)
   - [Conjuntos de recopiladores de datos](#42-conjuntos-de-recopiladores-de-datos)
   - [Informe de confiabilidad](#43-informe-de-confiabilidad)
   - [Contadores desde PowerShell](#44-contadores-desde-powershell)
5. [Visor de eventos](#5-visor-de-eventos)
   - [Estructura](#51-estructura)
   - [Niveles y eventos importantes](#52-niveles-y-eventos-importantes)
   - [Filtros y vistas personalizadas](#53-filtros-y-vistas-personalizadas)
   - [Eventos desde PowerShell](#54-eventos-desde-powershell)
6. [Información del sistema (msinfo32)](#6-información-del-sistema-msinfo32)
7. [Diagnóstico: de la queja al hallazgo](#7-diagnóstico-de-la-queja-al-hallazgo)

---

## 1. Por qué monitorizar

**Monitorizar** es observar el estado del equipo: qué procesos hay, cuánto consumen, qué errores se producen. Sirve para tres cosas:

- **Diagnosticar** un problema que ya existe («el equipo va lento»).
- **Prevenir** uno que va a ocurrir (un disco que se llena, una memoria que se agota).
- **Auditar** qué ha pasado (quién inició sesión, qué se instaló).

Windows incluye herramientas de distinto nivel. Se estudian de la más sencilla a la más detallada:

| Herramienta | Comando | Para qué |
|---|---|---|
| **Administrador de tareas** | `Ctrl + Shift + Esc` | Vista rápida: qué consume y qué proceso cerrar. |
| **Monitor de recursos** | `resmon` | Quién usa CPU, memoria, disco y red, con detalle por proceso. |
| **Monitor de rendimiento** | `perfmon` | Gráficos y registros de contadores a lo largo del tiempo. |
| **Visor de eventos** | `eventvwr.msc` | El registro de lo ocurrido: errores, inicios de sesión, cambios. |
| **Información del sistema** | `msinfo32` | Ficha técnica del hardware y el software. |

---

## 2. Administrador de tareas

### 2.1. Pestañas

El **Administrador de tareas** se abre con `Ctrl + Shift + Esc` (o `Win + X` y **Administrador de tareas**). La versión de Windows 11 tiene un menú lateral con estas secciones:

> **Captura 12-01** · `imagenes/capturas/tema12/12-01_administrador_tareas.png`
>
> **Cómo obtenerla:** pulsa `Ctrl + Shift + Esc`. Si aparece la vista reducida, pulsa **Más detalles**.
>
> **Debe verse:** la ventana con el menú lateral (Procesos, Rendimiento, Historial de aplicaciones, Aplicaciones de arranque, Usuarios, Detalles, Servicios) y la lista de procesos con las columnas de CPU, memoria, disco y red.

| Sección | Contenido |
|---|---|
| **Procesos** | Programas y servicios en ejecución, agrupados, con su consumo de CPU, memoria, disco y red. |
| **Rendimiento** | Gráficos en tiempo real de CPU, memoria, disco, red y GPU. |
| **Historial de aplicaciones** | Consumo acumulado por aplicación en un periodo. |
| **Aplicaciones de arranque** | Programas que se inician con Windows, con su **impacto en el inicio**. Se pueden deshabilitar. |
| **Usuarios** | Sesiones abiertas y lo que consume cada usuario. |
| **Detalles** | Todos los procesos con su **PID** (identificador), estado y usuario. Permite cambiar prioridades. |
| **Servicios** | Servicios de Windows y su estado (en ejecución o detenido). |

> **Captura 12-02** · `imagenes/capturas/tema12/12-02_rendimiento.png`
>
> **Cómo obtenerla:** en el Administrador de tareas, abre **Rendimiento** y selecciona **CPU**.
>
> **Debe verse:** el gráfico de uso de CPU y, debajo, los datos de **Velocidad**, **Procesos**, **Subprocesos**, **Tiempo activo** y **Virtualización**.

### 2.2. Operaciones habituales

| Operación | Cómo |
|---|---|
| **Finalizar una tarea que no responde** | Clic derecho sobre el proceso > **Finalizar tarea**. |
| **Ver dónde está el programa** | Clic derecho > **Abrir ubicación del archivo**. |
| **Ordenar por consumo** | Clic en la cabecera de la columna (**CPU**, **Memoria**…). |
| **Reducir el consumo de un proceso** | Clic derecho > **Modo de eficiencia**: baja su prioridad y lo ejecuta con menos recursos. |
| **Cambiar la prioridad** | En **Detalles**, clic derecho > **Establecer prioridad**. |
| **Crear un volcado de memoria** | En **Detalles**, clic derecho > **Crear archivo de volcado**. Sirve para analizar fallos. |
| **Quitar un programa del inicio** | **Aplicaciones de arranque** > clic derecho > **Deshabilitar**. |
| **Abrir la consola de servicios** | **Servicios** > **Abrir servicios** (`services.msc`). |

> **Captura 12-03** · `imagenes/capturas/tema12/12-03_aplicaciones_arranque.png`
>
> **Cómo obtenerla:** en el Administrador de tareas, abre **Aplicaciones de arranque**.
>
> **Debe verse:** la lista de programas con su **Estado** (Habilitada o Deshabilitada) y su **Impacto de inicio** (Alto, Medio, Bajo).

> **Advertencia:** **Finalizar tarea** sobre un proceso del sistema (como `winlogon.exe` o `csrss.exe`) puede provocar una **pantalla azul** o un cierre de sesión. Finaliza solo programas de usuario que no respondan.

> **Nota:** Un proceso con un nombre conocido pero **ubicación extraña** (por ejemplo `svchost.exe` fuera de `C:\Windows\System32`) es una señal clásica de *malware*. **Abrir ubicación del archivo** es la primera comprobación.

### 2.3. Desde PowerShell

La misma información, con la que se pueden hacer filtros y scripts:

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, Id, CPU, WS
Get-Process -Name notepad
Stop-Process -Name notepad
Get-Service | Where-Object Status -eq Running
Get-Service -Name Spooler
Restart-Service -Name Spooler
```

| Cmdlet | Descripción |
|---|---|
| `Get-Process` | Lista los procesos. Las propiedades útiles son `Name`, `Id` (PID), `CPU` (segundos de procesador) y `WS` (memoria física, en bytes). |
| `Sort-Object CPU -Descending` | Ordena de mayor a menor consumo de CPU. |
| `Stop-Process -Name` o `-Id` | Cierra el proceso. Con `-Force` lo hace sin pedir confirmación. |
| `Get-Service` | Lista los servicios con su estado (`Running`, `Stopped`). |
| `Start-Service`, `Stop-Service`, `Restart-Service` | Controlan un servicio. |

También existen los comandos clásicos de CMD, que se estudian en el tema 13: `tasklist` (lista procesos) y `taskkill` (los cierra).

> **Captura 12-04** · `imagenes/capturas/tema12/12-04_get_process.png`
>
> **Cómo obtenerla:** abre PowerShell y ejecuta el primer comando de este apartado.
>
> **Debe verse:** una tabla con los cinco procesos que más CPU han consumido, con su nombre, PID, tiempo de CPU y memoria.

> **Recuerda:** `Get-Process` equivale a `ps` y `Stop-Process` a `kill` en Linux (apunte 22 del curso de Linux). La diferencia clave es que en PowerShell las columnas son **propiedades de un objeto**, no texto que haya que trocear con `awk` o `cut`.

---

## 3. Monitor de recursos

El **Monitor de recursos** muestra, con más detalle que el Administrador de tareas, **qué proceso** está usando cada recurso. Se abre con `resmon` (**Win + R**, `resmon`) o desde la pestaña **Rendimiento** del Administrador de tareas (**Abrir Monitor de recursos**).

> **Captura 12-05** · `imagenes/capturas/tema12/12-05_monitor_recursos.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `resmon` y pulsa Intro.
>
> **Debe verse:** la ventana con las pestañas **Información general**, **CPU**, **Memoria**, **Disco** y **Red**, con los gráficos de cada recurso a la derecha.

| Pestaña | Qué muestra |
|---|---|
| **Información general** | Resumen de los cuatro recursos con los procesos que más consumen. |
| **CPU** | Procesos, servicios y **identificadores asociados**. Permite saber qué archivos y claves de registro tiene abiertos un proceso. |
| **Memoria** | Uso por proceso y un gráfico de la memoria: **en uso, modificada, en espera y libre**. |
| **Disco** | Archivos que se están leyendo y escribiendo, con la **latencia** de cada acceso. |
| **Red** | Qué procesos usan la red, las **conexiones TCP** y los **puertos en escucha**. |

Dos funciones especialmente útiles:

| Función | Cómo | Para qué |
|---|---|---|
| **Ver los puertos en escucha** | Pestaña **Red** > **Puertos de escucha** | Saber qué programas aceptan conexiones entrantes. Equivale a `ss -tlnp` en Linux (apunte 32 del curso de Linux). |
| **Averiguar qué proceso bloquea un archivo** | Pestaña **CPU** > **Identificadores asociados** > escribir el nombre del archivo | Resolver el error «el archivo está siendo utilizado por otro proceso». |

> **Captura 12-06** · `imagenes/capturas/tema12/12-06_puertos_escucha.png`
>
> **Cómo obtenerla:** en el Monitor de recursos, abre la pestaña **Red** y despliega **Puertos de escucha**.
>
> **Debe verse:** la lista de puertos con el **Proceso**, el **PID**, el **Puerto** y el **Protocolo** (por ejemplo, `svchost.exe` en el 135 o `System` en el 445).

---

## 4. Monitor de rendimiento

El **Monitor de rendimiento** (`perfmon`) representa en gráficos **contadores** de rendimiento a lo largo del tiempo. Es la herramienta para analizar tendencias y problemas que no ocurren siempre.

> **Captura 12-07** · `imagenes/capturas/tema12/12-07_perfmon.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `perfmon` y pulsa Intro. En el árbol de la izquierda, abre **Herramientas de supervisión > Monitor de rendimiento**.
>
> **Debe verse:** el gráfico con un único contador por defecto (**% de tiempo de procesador**) y la lista de contadores debajo.

### 4.1. Contadores

Un **contador** es una medida concreta de un componente. Se añaden con el botón **+** (verde) o con `Ctrl + N`. Los más útiles para un diagnóstico general:

| Contador | Qué mide | Señal de problema |
|---|---|---|
| **Procesador > % de tiempo de procesador** | Uso de la CPU. | Valores sostenidos por encima del 85 %. |
| **Memoria > Bytes disponibles** | Memoria libre. | Muy baja (menos de unos 500 MB). |
| **Memoria > Páginas/s** | Lectura y escritura de memoria en disco (paginación). | Valores altos y constantes: falta de RAM. |
| **Disco físico > % de tiempo de disco** | Cuánto está ocupado el disco. | Cerca del 100 % de forma sostenida. |
| **Disco físico > Longitud actual de la cola de disco** | Peticiones esperando. | Constantemente por encima de 2 por disco. |
| **Interfaz de red > Bytes totales/s** | Tráfico de red. | Cerca de la capacidad de la tarjeta. |

> **Captura 12-08** · `imagenes/capturas/tema12/12-08_agregar_contadores.png`
>
> **Cómo obtenerla:** en el Monitor de rendimiento, pulsa el botón verde **+** (**Agregar contadores**).
>
> **Debe verse:** la lista de **Contadores disponibles** con **Procesador**, **Memoria**, **Disco físico**, **Interfaz de red**, y el botón **Agregar >>**.

> **Importante:** Un contador alto **no es siempre un problema**. Un 100 % de CPU durante una compilación es normal. El problema es el valor **sostenido** y **sin causa conocida**. Para interpretarlo, compara siempre con el valor del equipo en reposo (la **línea base**).

### 4.2. Conjuntos de recopiladores de datos

Un **conjunto de recopiladores de datos** (*Data Collector Set*) guarda contadores en un archivo durante un tiempo para analizarlos después. Es la forma de capturar un problema **intermitente**.

Windows incluye dos ya preparados, dentro de **Conjuntos de recopiladores de datos > Sistema**:

| Conjunto | Para qué |
|---|---|
| **System Diagnostics** | Recoge durante un minuto datos de hardware, software y sistema, y genera un **informe de diagnóstico** con avisos y recomendaciones. |
| **System Performance** | Lo mismo, pero centrado en el rendimiento. |

Para lanzar un diagnóstico, clic derecho sobre **System Diagnostics** > **Iniciar**. El informe aparece en **Informes > Sistema > System Diagnostics**. También se puede lanzar desde la consola:

```powershell
perfmon /report
```

> **Captura 12-09** · `imagenes/capturas/tema12/12-09_informe_diagnostico.png`
>
> **Cómo obtenerla:** ejecuta `perfmon /report` y espera a que termine (60 segundos).
>
> **Debe verse:** el **Informe de diagnóstico del sistema** con el resumen (advertencias, comprobaciones de hardware y software) y la tabla de **Uso de recursos**.

### 4.3. Informe de confiabilidad

El **Monitor de confiabilidad** (*Reliability Monitor*) es la herramienta más agradable para saber **cuándo empezó a fallar** un equipo. Muestra una línea de tiempo con un **índice de estabilidad** (del 1 al 10) y marca cada fallo y cada cambio de software.

> **Captura 12-10** · `imagenes/capturas/tema12/12-10_confiabilidad.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `perfmon /rel` y pulsa Intro.
>
> **Debe verse:** el gráfico de **Índice de estabilidad** por días, con iconos de **errores de aplicación**, **errores de Windows** e **instalaciones de software** bajo la línea, y la lista **Informe de confiabilidad** de abajo.

Sirve para responder preguntas como: «¿se estropeó después de instalar tal programa o de esa actualización?».

### 4.4. Contadores desde PowerShell

`Get-Counter` lee los mismos contadores desde la consola:

```powershell
Get-Counter -ListSet Processor
Get-Counter -Counter "\Processor(_Total)\% Processor Time" -SampleInterval 2 -MaxSamples 5
```

| Elemento | Descripción |
|---|---|
| `Get-Counter -ListSet` | Lista los contadores de una categoría. |
| `-Counter` | Ruta del contador. |
| `-SampleInterval` | Segundos entre mediciones. |
| `-MaxSamples` | Número de mediciones. |

> **Advertencia:** Los **nombres de los contadores dependen del idioma** de Windows. En un sistema en español, el contador se llama `\Procesador(_Total)\% de tiempo de procesador`, y el comando anterior en inglés da error. Averigua los nombres reales con `Get-Counter -ListSet *` o `typeperf -qx`.

---

## 5. Visor de eventos

Windows registra continuamente lo que ocurre: arranques, errores, cambios, inicios de sesión. El **Visor de eventos** (`eventvwr.msc`) es la herramienta para leer esos registros. Es la **primera parada** al investigar por qué falló algo, y equivale a `/var/log` y `journalctl` en Linux (apuntes 29 y 40 del curso de Linux).

> **Captura 12-11** · `imagenes/capturas/tema12/12-11_visor_eventos.png`
>
> **Cómo obtenerla:** pulsa `Win + X` y elige **Visor de eventos**, o `Win + R` y `eventvwr.msc`.
>
> **Debe verse:** la ventana con el árbol de la izquierda (**Vistas personalizadas**, **Registros de Windows**, **Registros de aplicaciones y servicios**) y el **Resumen de eventos administrativos** en el centro.

### 5.1. Estructura

Los eventos se agrupan en **registros**:

| Registro | Contenido |
|---|---|
| **Aplicación** | Eventos de los programas. |
| **Seguridad** | **Auditoría**: inicios de sesión, accesos a archivos, cambios de cuenta. Solo lo pueden leer los administradores. |
| **Instalación** | Eventos de la instalación de componentes y actualizaciones. |
| **Sistema** | Eventos del sistema operativo: controladores, servicios, arranques y apagados. |
| **Eventos reenviados** | Eventos recibidos de otros equipos (en dominios). |
| **Registros de aplicaciones y servicios** | Registros específicos de un componente (por ejemplo, PowerShell, Windows Update, SMB). |

Cada evento incluye:

| Campo | Descripción |
|---|---|
| **Nivel** | Gravedad (apartado 5.2). |
| **Fecha y hora** | Cuándo ocurrió. |
| **Origen** | El componente que lo generó. |
| **Id. del evento** | Número que identifica **qué** ocurrió. Es lo que se busca en Internet. |
| **Categoría de la tarea** | Clasificación. |
| **Usuario y equipo** | Quién lo provocó y dónde. |

### 5.2. Niveles y eventos importantes

| Nivel | Significado |
|---|---|
| **Información** | Algo ocurrió con normalidad. |
| **Advertencia** | Algo no es ideal, pero no ha fallado. |
| **Error** | Un componente falló. |
| **Crítico** | Un fallo grave, a menudo con pérdida de datos o un reinicio. |
| **Detallado** | Información de depuración. |

Algunos **identificadores de evento** (Id.) que conviene reconocer:

| Registro | Id. | Significado |
|---|:-:|---|
| Seguridad | **4624** | Inicio de sesión **correcto**. |
| Seguridad | **4625** | Inicio de sesión **fallido**. Muchos seguidos indican un ataque de fuerza bruta. |
| Seguridad | **4634** / **4647** | Cierre de sesión. |
| Seguridad | **4672** | Inicio de sesión con **privilegios especiales** (administrador). |
| Seguridad | **4720** / **4726** | Cuenta de usuario **creada** / **eliminada**. |
| Seguridad | **4732** | Un usuario se añadió a un **grupo local**. |
| Seguridad | **1102** | El registro de auditoría fue **borrado**. Una alerta de seguridad. |
| Sistema | **6005** / **6006** | El servicio de registro de eventos **se inició** / **se detuvo** (equivale al arranque y apagado limpios). |
| Sistema | **6008** | El apagado anterior fue **inesperado**. |
| Sistema | **41** | **Kernel-Power**: el equipo se reinició sin apagarse de forma limpia. |
| Sistema | **1074** | Un usuario o proceso inició un **apagado o reinicio**. |
| Sistema | **7036** | Un servicio cambió de estado (iniciado o detenido). |
| Sistema | **7045** | Se **instaló un servicio nuevo**. Revisar siempre en una investigación de *malware*. |

> **Nota:** Los eventos de **Seguridad** dependen de la **directiva de auditoría**. Si un tipo de evento no está auditado, no se registra. Se configura en `secpol.msc` (edición Pro o superior) en **Configuración de seguridad avanzada > Configuración de directiva de auditoría**.

### 5.3. Filtros y vistas personalizadas

Un registro puede tener miles de eventos. Para encontrar lo que importa:

- **Filtrar el registro actual:** clic derecho sobre el registro > **Filtrar registro actual**, y elegir nivel, origen, Id. y periodo.
- **Vistas personalizadas:** guardan un filtro para reutilizarlo. Hay una incluida, **Eventos administrativos**, que reúne errores y advertencias de todos los registros.
- **Buscar:** en el panel de **Acciones**, **Buscar** para encontrar un texto.

> **Captura 12-12** · `imagenes/capturas/tema12/12-12_filtrar_registro.png`
>
> **Cómo obtenerla:** en el Visor de eventos, abre **Registros de Windows > Sistema**. Clic derecho > **Filtrar registro actual**. Marca **Error** y **Crítico**.
>
> **Debe verse:** el cuadro **Filtrar registro actual** con los niveles marcados y el campo **Id. de eventos**.

> **Captura 12-13** · `imagenes/capturas/tema12/12-13_detalle_evento.png`
>
> **Cómo obtenerla:** en el registro **Sistema**, haz doble clic en cualquier evento.
>
> **Debe verse:** la ventana **Propiedades del evento** con la pestaña **General** (descripción) y la pestaña **Detalles**, y los campos **Origen**, **Id. del evento** y **Nivel**.

### 5.4. Eventos desde PowerShell

Para consultar eventos en un script o filtrarlos con precisión, se usa `Get-WinEvent`:

```powershell
Get-WinEvent -LogName System -MaxEvents 10
Get-WinEvent -FilterHashtable @{LogName='System'; Level=2; StartTime=(Get-Date).AddDays(-1)}
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 20
```

| Parámetro | Descripción |
|---|---|
| `-LogName` | Registro que se consulta. |
| `-MaxEvents` | Número máximo de eventos. |
| `-FilterHashtable` | Filtro eficiente por registro (`LogName`), identificador (`Id`), nivel (`Level`) o fecha (`StartTime`). |
| `Level=2` | Nivel **Error** (1 es Crítico, 2 Error, 3 Advertencia, 4 Información). |

El segundo ejemplo muestra los errores de las últimas 24 horas, y el tercero los intentos de inicio de sesión fallidos (requiere PowerShell como administrador).

También existe `wevtutil`, herramienta de CMD:

```powershell
wevtutil qe System /c:5 /rd:true /f:text
wevtutil epl System C:\sistema.evtx
```

| Opción | Descripción |
|---|---|
| `qe` | Consulta eventos de un registro. |
| `/c:N` | Número de eventos. |
| `/rd:true` | Del más reciente al más antiguo. |
| `/f:text` | Formato de salida legible. |
| `epl` | Exporta un registro a un archivo `.evtx`. |

> **Captura 12-14** · `imagenes/capturas/tema12/12-14_get_winevent.png`
>
> **Cómo obtenerla:** abre PowerShell como administrador y ejecuta `Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 5`.
>
> **Debe verse:** cinco eventos con su fecha, el **Id** `4624` y su mensaje de **Inicio de sesión correcto**.

> **Advertencia:** Borrar un registro (`wevtutil cl Security`) elimina la traza de lo que ocurrió. Genera el evento **1102**, y en una empresa es un motivo de investigación. Exporta el registro antes de borrarlo.

---

## 6. Información del sistema (msinfo32)

**Información del sistema** (`msinfo32`) es la **ficha técnica** del equipo: hardware, componentes y software.

> **Captura 12-15** · `imagenes/capturas/tema12/12-15_msinfo32.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `msinfo32` y pulsa Intro.
>
> **Debe verse:** el **Resumen del sistema** con **Nombre del sistema operativo**, **Versión**, **Fabricante del sistema**, **Modo de BIOS**, **Estado de arranque seguro**, **Procesador**, **Memoria física instalada (RAM)** y **Archivo de paginación**.

| Sección | Contenido |
|---|---|
| **Resumen del sistema** | Sistema operativo, equipo, BIOS (modo UEFI o heredado), procesador, memoria, **arranque seguro**. |
| **Recursos de hardware** | IRQ, memoria, conflictos de recursos. |
| **Componentes** | Pantalla, red, almacenamiento, impresión, USB, problemas de dispositivos. |
| **Entorno de software** | Controladores, variables de entorno, **servicios**, **programas de inicio**, tareas en ejecución. |

Se puede **exportar** para adjuntarlo a una incidencia o guardarlo como ficha:

```powershell
msinfo32 /report C:\ficha_equipo.txt
msinfo32 /nfo C:\ficha_equipo.nfo
systeminfo
```

| Comando | Descripción |
|---|---|
| `msinfo32 /report archivo.txt` | Exporta toda la información a un archivo de texto. |
| `msinfo32 /nfo archivo.nfo` | Exporta en formato `.nfo`, que se puede abrir de nuevo con `msinfo32`. |
| `systeminfo` | Resumen del sistema en la consola, con las actualizaciones instaladas y los requisitos de Hyper-V. |

> **Nota:** `msinfo32 /report` tarda unos segundos en terminar y no muestra ningún mensaje al acabar. Revisa que el archivo se ha creado con `Get-Item C:\ficha_equipo.txt`.

Otra herramienta útil para el hardware gráfico y de sonido es `dxdiag` (**Herramienta de diagnóstico de DirectX**), que informa de la tarjeta gráfica, pantallas y controladores de vídeo.

---

## 7. Diagnóstico: de la queja al hallazgo

Cuando un usuario dice «el equipo va lento», no se empieza a actuar al azar. Se sigue un orden, de lo general a lo particular:

```mermaid
flowchart TB
    A["1. Administrador de tareas<br/>¿Qué recurso está al límite?<br/>CPU, memoria, disco o red"] --> B{"¿Cuál?"}
    B -->|"CPU"| C1["Procesos > ordenar por CPU<br/>¿Qué proceso? ¿Es legítimo?"]
    B -->|"Memoria"| C2["Procesos > ordenar por memoria<br/>Monitor de recursos > Memoria"]
    B -->|"Disco"| C3["Monitor de recursos > Disco<br/>¿Qué archivos? ¿Antivirus, actualización?"]
    B -->|"Red"| C4["Monitor de recursos > Red<br/>¿Qué proceso? ¿Conexión sospechosa?"]
    C1 --> D["2. Visor de eventos<br/>¿Hay errores a la hora del problema?"]
    C2 --> D
    C3 --> D
    C4 --> D
    D --> E["3. Monitor de confiabilidad<br/>¿Cuándo empezó? ¿Tras qué cambio?"]
    E --> F["4. Monitor de rendimiento<br/>Registrar contadores si es intermitente"]
```

Tabla resumen:

| Pregunta | Herramienta |
|---|---|
| ¿Qué consume ahora mismo? | Administrador de tareas |
| ¿Qué proceso lee o escribe el disco? | Monitor de recursos > Disco |
| ¿Qué programa tiene un puerto abierto? | Monitor de recursos > Red |
| ¿Qué archivo bloquea este proceso? | Monitor de recursos > CPU > Identificadores asociados |
| ¿Cuándo se reinició el equipo y por qué? | Visor de eventos > Sistema (eventos 41, 1074, 6008) |
| ¿Quién ha intentado entrar en el equipo? | Visor de eventos > Seguridad (eventos 4624, 4625) |
| ¿Desde cuándo falla? | Monitor de confiabilidad |
| ¿Cuánta RAM tiene y qué BIOS? | `msinfo32` |

> **Recuerda:** Antes de cambiar nada, **anota qué has encontrado**. Y después de cambiarlo, **vuelve a medir**: sin una medición posterior no se sabe si el problema se ha resuelto.
