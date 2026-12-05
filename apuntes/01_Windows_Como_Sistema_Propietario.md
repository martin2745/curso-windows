# Windows como sistema propietario

## Índice

1. [Software propietario y software libre](#1-software-propietario-y-software-libre)
   - [Las cuatro libertades](#11-las-cuatro-libertades)
   - [Comparativa de modelos de software](#12-comparativa-de-modelos-de-software)
   - [Dónde encaja Windows](#13-dónde-encaja-windows)
2. [Licencias y activación](#2-licencias-y-activación)
   - [Tipos de licencia: OEM, Retail y por volumen](#21-tipos-de-licencia-oem-retail-y-por-volumen)
   - [Qué es la activación](#22-qué-es-la-activación)
   - [Comprobar el estado de activación](#23-comprobar-el-estado-de-activación)
   - [Licencias de evaluación y educativas](#24-licencias-de-evaluación-y-educativas)
3. [Evolución de Windows hasta Windows 11](#3-evolución-de-windows-hasta-windows-11)
   - [Dos familias: MS-DOS y NT](#31-dos-familias-ms-dos-y-nt)
   - [Línea temporal](#32-línea-temporal)
   - [Ciclo de vida y fin del soporte de Windows 10](#33-ciclo-de-vida-y-fin-del-soporte-de-windows-10)
   - [Versiones de Windows 11](#34-versiones-de-windows-11)
4. [Ediciones de Windows 11](#4-ediciones-de-windows-11)
   - [Las ediciones y a quién se dirigen](#41-las-ediciones-y-a-quién-se-dirigen)
   - [De Home a Pro: qué cambia](#42-de-home-a-pro-qué-cambia)
   - [Averiguar la edición instalada](#43-averiguar-la-edición-instalada)
   - [Cambiar de edición](#44-cambiar-de-edición)
5. [Práctica guiada: ficha de tu equipo](#5-práctica-guiada-ficha-de-tu-equipo)

---

## 1. Software propietario y software libre

Un **sistema operativo** es el programa que gestiona el hardware (procesador, memoria, discos, red) y ofrece a las aplicaciones y a las personas una forma ordenada de usarlo. Windows y Linux cumplen la misma función, pero se diferencian en algo que no se ve en el escritorio: **quién puede ver, modificar y redistribuir su código**.

### 1.1. Las cuatro libertades

El **software libre** se define por cuatro libertades que la persona usuaria recibe junto con el programa:

| Libertad | Qué permite |
|:-:|---|
| 0 | Ejecutar el programa para cualquier propósito. |
| 1 | Estudiar cómo funciona y adaptarlo (requiere acceso al **código fuente**). |
| 2 | Redistribuir copias. |
| 3 | Mejorar el programa y publicar las mejoras. |

Un programa **propietario** (o privativo) es aquel en el que el titular de los derechos se reserva alguna de estas libertades. Lo habitual es que no publique el código fuente y que limite por contrato la copia, la modificación y el número de equipos donde se puede usar.

### 1.2. Comparativa de modelos de software

Libre no significa gratis, ni gratis significa libre. Estos son los modelos más habituales:

| Modelo | Código fuente | Coste | Ejemplo |
|---|---|---|---|
| **Propietario de pago** | Cerrado | Licencia de pago | Windows, Microsoft Office |
| **Freeware** | Cerrado | Gratuito | Adobe Acrobat Reader |
| **Shareware / prueba** | Cerrado | Gratuito un tiempo, luego de pago | Versiones de prueba de WinRAR |
| **Software libre** | Abierto | Gratuito o de pago (se puede vender) | Debian, LibreOffice |

> **Nota:** En el software libre la palabra *free* se refiere a **libertad**, no a precio. Una empresa puede cobrar por una distribución Linux con soporte y seguir cumpliendo las cuatro libertades.

### 1.3. Dónde encaja Windows

Windows es **software propietario de pago**: Microsoft conserva el código fuente, vende el derecho de **uso** (no el programa en sí) y lo regula con un **contrato de licencia (EULA)** que se acepta durante la instalación.

Esto tiene consecuencias prácticas que conviene tener presentes durante el curso:

- No se puede instalar una misma licencia en un número ilimitado de equipos.
- Las funciones disponibles dependen de la **edición** adquirida (apartado 4).
- Las correcciones de seguridad llegan solo mientras Microsoft mantenga el **soporte** de esa versión (apartado 3.3).
- Si Windows falla, no se puede inspeccionar ni parchear el código: se depende del fabricante.

> **Nota:** Microsoft publica con licencia abierta algunos componentes del ecosistema, como **PowerShell 7** o **Windows Terminal**. El sistema operativo en sí sigue siendo cerrado.

---

## 2. Licencias y activación

### 2.1. Tipos de licencia: OEM, Retail y por volumen

La forma en que se obtiene Windows determina qué se puede hacer con la licencia.

| Tipo | Cómo se adquiere | Vinculación | Transferible a otro equipo |
|---|---|---|---|
| **OEM** (*Original Equipment Manufacturer*) | Viene preinstalado en el equipo de un fabricante, o se compra como versión *System Builder* para montar equipos. | Al **equipo** (placa base) en el que se activa por primera vez. | No |
| **Retail** (venta al público, *FPP*) | Se compra en tienda o en la tienda en línea de Microsoft, en caja o en formato digital. | A la persona compradora y a un equipo cada vez. | Sí, desinstalándola del equipo anterior |
| **Por volumen** (*Volume Licensing*) | Contrato con Microsoft para organizaciones: empresas, administraciones, centros educativos. | A la organización, no a un equipo concreto. | Según el contrato |

En las licencias por volumen existen dos métodos clásicos de activación:

| Método | Funcionamiento |
|---|---|
| **MAK** (*Multiple Activation Key*) | Una clave que se puede usar un número limitado de veces. Cada equipo se activa una vez contra los servidores de Microsoft. |
| **KMS** (*Key Management Service*) | Un servidor interno de la organización activa a los equipos de la red. La activación dura 180 días y se renueva sola mientras el equipo vea al servidor. |

> **Nota:** Desde Windows 10 existe también la **activación por suscripción**: en Windows Enterprise, el equipo se activa al iniciar sesión un usuario con licencia asociada a su cuenta de la organización.

### 2.2. Qué es la activación

La **activación** es el proceso que comprueba ante Microsoft que la copia de Windows tiene una licencia válida y que no se está usando en más equipos de los permitidos.

Hoy el mecanismo habitual en equipos de particulares es la **licencia digital**: al activar, Microsoft registra una huella del hardware y la asocia a esa licencia. Si se reinstala Windows en el mismo equipo, se reactiva sin escribir ninguna clave. Si la licencia se vinculó a una **cuenta Microsoft**, también se puede recuperar tras un cambio importante de hardware.

Windows 11 se puede instalar y usar sin clave, pero sin activar aparecen limitaciones:

- Marca de agua de *Activar Windows* en la esquina de la pantalla.
- Opciones de **personalización** (fondo, colores, temas) bloqueadas en Configuración.
- Avisos periódicos para activar.

> **Importante:** Las funciones de seguridad y las actualizaciones siguen funcionando en una copia sin activar, pero una copia sin licencia no cumple el contrato. En un aula, usa siempre licencias legítimas, de evaluación o educativas, y nunca activadores no oficiales: suelen incluir *malware*.

### 2.3. Comprobar el estado de activación

Hay dos vías: la interfaz gráfica y la línea de comandos.

**Interfaz gráfica.** La pantalla de activación muestra si Windows está activado y cómo.

> **Captura 01-01** · `imagenes/capturas/tema01/01-01_activacion.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Sistema** y después a **Activación**. Si la interfaz está en inglés: *Settings > System > Activation*.
>
> **Debe verse:** el estado de activación (activo o no) y el texto que indica si es una licencia digital o una clave de producto.

**Línea de comandos.** El *script* `slmgr` (*Software Licensing Management Tool*) consulta la licencia. No necesita permisos de administrador para consultar.

```powershell
slmgr /dli
slmgr /xpr
slmgr /dlv
```

Cada comando abre una ventana con el resultado. La tabla resume las opciones más útiles:

| Opción | Descripción |
|---|---|
| `/dli` | Muestra información básica de la licencia: nombre, descripción, estado y últimos caracteres de la clave. |
| `/dlv` | Información detallada: identificadores, canal de licencia (OEM, Retail, Volume) y fechas. |
| `/xpr` | Indica si la activación es permanente o la fecha en que caduca. |

> **Captura 01-02** · `imagenes/capturas/tema01/01-02_slmgr_dli.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `slmgr /dli` y pulsa Intro. Se abre un cuadro de diálogo de *Windows Script Host*.
>
> **Debe verse:** nombre de la edición, descripción (por ejemplo, `Windows(R) Operating System, OEM_DM channel`) y estado de la licencia.

La línea **Descripción** indica el canal de licencia (OEM, RETAIL o VOLUME_KMS/VOLUME_MAK), con lo que se comprueba directamente la clasificación del apartado 2.1.

### 2.4. Licencias de evaluación y educativas

Para montar el laboratorio del curso no hace falta comprar licencias. Hay dos vías legítimas:

- **Windows 11 Enterprise de evaluación**: Microsoft ofrece una imagen ISO de prueba, de **90 días**, en su *Evaluation Center*. Incluye todas las funciones de la edición Enterprise, que son un superconjunto de las de Pro.
- **Licencias educativas del centro**: si el centro tiene un programa académico de Microsoft, se puede descargar la ISO de Windows 11 Education y usar las claves que facilite la administración del centro.

> **Recuerda:** En el tema 0 se monta la máquina virtual. Una licencia de evaluación se puede **rearmar** un número limitado de veces; conviene hacer una **instantánea** de la máquina recién instalada para volver a ella si caduca.

---

## 3. Evolución de Windows hasta Windows 11

### 3.1. Dos familias: MS-DOS y NT

La historia de Windows son en realidad dos historias paralelas:

- **Familia MS-DOS:** Windows 1.0 a Windows Me. Eran interfaces gráficas sobre MS-DOS, pensadas para el ordenador personal doméstico. Eran poco estables y con escasa seguridad.
- **Familia NT** (*New Technology*): nace en 1993 con Windows NT 3.1, con un núcleo nuevo de 32 bits, multitarea real, sistema de archivos NTFS y control de acceso por usuario. Pensada primero para empresas y servidores.

Con **Windows XP** (2001) ambas familias se unificaron en la línea NT, que es la base de todo Windows posterior, incluido Windows 11.

```mermaid
flowchart LR
    subgraph DOS["Familia MS-DOS"]
        direction LR
        W1["Windows 1.0 a 3.x"] --> W95["Windows 95"] --> W98["Windows 98"] --> ME["Windows Me"]
    end
    subgraph NT["Familia NT"]
        direction LR
        NT31["NT 3.1"] --> W2K["Windows 2000"] --> XP["Windows XP"] --> VISTA["Vista"] --> W7["Windows 7"] --> W8["Windows 8 y 8.1"] --> W10["Windows 10"] --> W11["Windows 11"]
    end
    ME -.->|"se unifican"| XP
```

### 3.2. Línea temporal

| Versión | Año | Hito principal |
|---|:-:|---|
| Windows 1.0 | 1985 | Primera interfaz gráfica de Microsoft sobre MS-DOS. |
| Windows 3.0 y 3.1 | 1990 y 1992 | Primer gran éxito comercial. |
| Windows NT 3.1 | 1993 | Nace el núcleo NT y el sistema de archivos NTFS. |
| Windows 95 | 1995 | Menú Inicio y barra de tareas. |
| Windows 98 y Me | 1998 y 2000 | Soporte USB. Última versión de la familia MS-DOS. |
| Windows 2000 | 2000 | NT para empresas, con Active Directory. |
| Windows XP | 2001 | Unifica el escritorio doméstico y el profesional sobre NT. |
| Windows Vista | 2007 | Control de cuentas de usuario (UAC) y nuevo aspecto Aero. |
| Windows 7 | 2009 | Gran estabilidad y larga vida; muy extendido en empresas. |
| Windows 8 y 8.1 | 2012 y 2013 | Interfaz táctil con pantalla de inicio. |
| Windows 10 | 2015 | Actualizaciones continuas y regreso del menú Inicio. |
| Windows 11 | 2021 | Nueva interfaz, requisitos estrictos de hardware (TPM 2.0 y Secure Boot). |

> **Nota:** Esta secuencia sirve para entender una idea práctica: los comandos y las herramientas administrativas modernas (`net user`, `cmd`, NTFS, `lusrmgr.msc`) vienen de la familia NT y llevan décadas funcionando casi igual.

### 3.3. Ciclo de vida y fin del soporte de Windows 10

Cada versión de Windows tiene un **ciclo de vida**: un periodo durante el cual Microsoft publica correcciones de seguridad y de errores. Terminado ese periodo, el sistema sigue arrancando, pero **deja de recibir parches de seguridad**, con lo que cada fallo nuevo que se descubra queda sin corregir.

- **Windows 10 dejó de tener soporte general el 14 de octubre de 2025.** Su última versión fue la 22H2.
- Microsoft ofreció a particulares un año adicional de actualizaciones de seguridad extendidas (**ESU**, *Extended Security Updates*) que terminó el **13 de octubre de 2026**. Las organizaciones pueden contratarlas durante más tiempo, a coste creciente.
- Cada versión anual de Windows 11 recibe **24 meses** de soporte en las ediciones Home y Pro, y **36 meses** en Enterprise y Education.

> **Advertencia:** Un equipo con una versión sin soporte conectado a Internet es un riesgo de seguridad, sobre todo en un centro educativo o una empresa. Planificar la migración antes de la fecha de fin de soporte es una tarea habitual de la administración de sistemas.

> **Nota:** Las fechas de soporte se actualizan; la fuente de referencia es la ficha de cada producto en `learn.microsoft.com`, en la sección *Lifecycle* (ciclo de vida de los productos).

### 3.4. Versiones de Windows 11

Windows 11 se publicó en octubre de 2021 y recibe una **actualización de características** cada año, identificada con un código `AAHn`: año y semestre (`H2` es el segundo semestre). Han sido, entre otras, `21H2`, `22H2`, `23H2`, `24H2` y `25H2`.

Hay que distinguir dos números que no son lo mismo:

| Dato | Ejemplo | Qué indica |
|---|---|---|
| **Versión** | `24H2` | La actualización anual de características instalada. |
| **Compilación** (*build*) | `26100.xxxx` | El número exacto de revisión, que cambia con cada actualización mensual. |

> **Nota:** Todas las versiones de Windows 11 tienen una compilación igual o superior a `22000`. La compilación `19045` corresponde a Windows 10 22H2. Sirve para distinguir una versión de otra aunque algunas herramientas muestren nombres confusos (apartado 4.3).

La versión y la compilación se leen con la herramienta `winver`.

> **Captura 01-03** · `imagenes/capturas/tema01/01-03_winver.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `winver` y pulsa Intro.
>
> **Debe verse:** el cuadro *Acerca de Windows* con la edición, la versión (por ejemplo, `24H2`) y la compilación del sistema.

---

## 4. Ediciones de Windows 11

### 4.1. Las ediciones y a quién se dirigen

Microsoft vende Windows 11 en varias **ediciones**: el mismo sistema base con distintas funciones habilitadas y distinto precio.

| Edición | Destinatarios | Características destacadas |
|---|---|---|
| **Home** | Uso doméstico | Funciones básicas. Sin unión a dominio ni herramientas de administración avanzada. |
| **Pro** | Profesionales y pequeñas empresas | Todo lo de Home más BitLocker, Hyper-V, directivas de grupo local, Escritorio remoto (como anfitrión) y unión a dominio. |
| **Pro for Workstations** | Estaciones de trabajo potentes | Pro con soporte para más procesadores y memoria, y el sistema de archivos ReFS completo. |
| **Enterprise** | Grandes organizaciones (volumen) | Pro con herramientas adicionales de seguridad y gestión. |
| **Education** y **Pro Education** | Centros educativos | Funciones de Enterprise y Pro con ajustes orientados al ámbito educativo. |
| **IoT Enterprise** | Dispositivos integrados y quioscos | Para equipos con un propósito único y ciclos de vida largos. |

> **Nota:** Existen también las variantes **N** y **KN** (Europa y Corea), que se venden sin las funciones multimedia de Windows (Reproductor de Windows Media y componentes asociados). Se pueden añadir después como una característica opcional.

### 4.2. De Home a Pro: qué cambia

La diferencia más relevante en el curso es la que hay entre **Home** y **Pro**, porque determina qué herramientas del temario están disponibles en cada equipo.

| Función | Home | Pro |
|---|:-:|:-:|
| BitLocker (administración completa del cifrado) | No (solo *cifrado de dispositivo* automático en hardware compatible) | Sí |
| Hyper-V (virtualización integrada) | No | Sí |
| Editor de directivas de grupo local (`gpedit.msc`) | No | Sí |
| Usuarios y grupos locales (`lusrmgr.msc`) | No | Sí |
| Escritorio remoto: **aceptar** conexiones entrantes | No (solo cliente) | Sí |
| Unión a un dominio de Active Directory o a Microsoft Entra ID | No | Sí |
| Windows Sandbox (entorno aislado desechable) | No | Sí |
| Memoria RAM máxima | 128 GB | 2 TB |
| Procesadores físicos (sockets) | 1 | 2 |

> **Importante:** Si el equipo anfitrión del aula o el tuyo propio es **Home**, no verás varias de las herramientas que se usan en los temas de administración (`lusrmgr.msc`, `gpedit.msc`, Escritorio remoto entrante). Para esos temas, usa una **máquina virtual con Windows 11 Pro o Enterprise** (tema 0).

Hay una forma directa de comprobar esa diferencia en el equipo: intentar abrir herramientas que solo existen en Pro.

> **Captura 01-04** · `imagenes/capturas/tema01/01-04_gpedit_home.png`
>
> **Cómo obtenerla:** (solo en un equipo con **Home**) pulsa `Win + R`, escribe `gpedit.msc` y pulsa Intro.
>
> **Debe verse:** un mensaje de error indicando que Windows no encuentra `gpedit.msc`.

> **Captura 01-05** · `imagenes/capturas/tema01/01-05_lusrmgr_home.png`
>
> **Cómo obtenerla:** (solo en **Home**) pulsa `Win + R`, escribe `lusrmgr.msc` y pulsa Intro.
>
> **Debe verse:** un aviso de que el complemento no se puede usar con esta edición de Windows. En **Pro** aparecería la consola *Usuarios y grupos locales*.

Otra comprobación es la lista de **características de Windows**, donde Hyper-V solo aparece en Pro y superiores.

> **Captura 01-06** · `imagenes/capturas/tema01/01-06_caracteristicas.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `optionalfeatures` y pulsa Intro. Se abre *Características de Windows*.
>
> **Debe verse:** la lista de características. En Pro y Enterprise aparece **Hyper-V**; en Home no.

### 4.3. Averiguar la edición instalada

Hay tres vías, de la más visual a la más útil para guiones.

**Configuración.** La pantalla *Acerca de* muestra la edición, la versión y la compilación.

> **Captura 01-07** · `imagenes/capturas/tema01/01-07_acerca_de.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`), ve a **Sistema** y baja hasta **Acerca de**. Si la interfaz está en inglés: *Settings > System > About*.
>
> **Debe verse:** el bloque *Especificaciones de Windows* con **Edición**, **Versión** y **Compilación del SO**, y el bloque *Especificaciones del dispositivo* con procesador y RAM.

**PowerShell.** Para abrir PowerShell, pulsa con el botón derecho en el botón **Inicio** y elige **Terminal** (o **Windows PowerShell** en versiones anteriores). También sirve `Win + X` y después `I`. Esta consulta devuelve el nombre de la edición y la compilación:

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber, OSArchitecture
```

`Get-CimInstance` consulta la información del sistema, `Select-Object` filtra los campos que interesan y la tubería (`|`) pasa la salida de un comando al siguiente, como se verá con detalle en el tema 8.

| Campo | Descripción |
|---|---|
| `Caption` | Nombre completo del sistema, por ejemplo `Microsoft Windows 11 Pro`. |
| `Version` | Número de versión interno (en Windows 11 empieza por `10.0`). |
| `BuildNumber` | Compilación. Un valor de `22000` o superior es Windows 11. |
| `OSArchitecture` | Arquitectura: 64 bits (Windows 11 ya no existe en 32 bits). |

Esta otra consulta lee el identificador de edición en el registro:

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion" | Select-Object ProductName, EditionID, DisplayVersion, CurrentBuild
```

> **Advertencia:** En Windows 11, el valor `ProductName` del registro suele mostrar todavía `Windows 10 Pro`. Es un residuo histórico que Microsoft no ha cambiado, no un error de instalación. Para saber si es Windows 11, fíjate en `CurrentBuild`/`BuildNumber` (22000 o superior) o en `Caption`.

> **Captura 01-08** · `imagenes/capturas/tema01/01-08_powershell_edicion.png`
>
> **Cómo obtenerla:** abre PowerShell (`Win + X`, luego `I`) y ejecuta el primer comando de este apartado (`Get-CimInstance Win32_OperatingSystem ...`).
>
> **Debe verse:** una tabla de una fila con `Caption` (por ejemplo, `Microsoft Windows 11 Pro`), la versión, la compilación y la arquitectura.

### 4.4. Cambiar de edición

Se puede **actualizar** de una edición a otra superior sin reinstalar, por ejemplo de Home a Pro, introduciendo una clave de producto de la edición superior o comprando la actualización en la tienda de Microsoft.

> **Captura 01-09** · `imagenes/capturas/tema01/01-09_actualizar_edicion.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`), ve a **Sistema** y después a **Activación**. Despliega la sección **Actualizar tu edición de Windows** (o *Upgrade your edition of Windows*). No llegues a introducir ninguna clave.
>
> **Debe verse:** las opciones para cambiar la clave de producto o ir a la tienda para actualizar.

> **Nota:** Pasar a una edición **inferior** (de Pro a Home) no es una actualización: requiere reinstalar el sistema. Antes de actualizar, conviene hacer una copia de seguridad.

---

## 5. Práctica guiada: ficha de tu equipo

Antes de pasar al laboratorio, conviene dejar **documentado** el equipo con el que se va a trabajar. Conviene repetirla en la plantilla del tema 0 al terminar la instalación.

1. Abre `winver` y anota la versión y la compilación.
2. En **Configuración > Sistema > Acerca de**, anota la edición, el procesador y la RAM.
3. Ejecuta `slmgr /dli` y anota el **canal de licencia** (OEM, Retail o Volume).
4. Intenta abrir `gpedit.msc` y `lusrmgr.msc` y anota si están disponibles.
5. Rellena la tabla:

| Dato | Valor |
|---|---|
| Nombre del equipo | |
| Edición | |
| Versión (`AAHn`) | |
| Compilación | |
| Arquitectura | |
| Canal de licencia | |
| Estado de activación | |
| `gpedit.msc` disponible | |
| `lusrmgr.msc` disponible | |

> **Recuerda:** Esta ficha te dirá si tu equipo físico sirve para las prácticas de administración o si necesitas una máquina virtual con edición Pro o Enterprise, que es lo que se construye en el tema siguiente.
