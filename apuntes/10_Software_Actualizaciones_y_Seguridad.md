# Software, actualizaciones y seguridad

## Índice

1. [Instalar y quitar software](#1-instalar-y-quitar-software)
   - [Formas de instalar programas](#11-formas-de-instalar-programas)
   - [Microsoft Store](#12-microsoft-store)
   - [winget](#13-winget)
   - [Desinstalar programas](#14-desinstalar-programas)
2. [Windows Update](#2-windows-update)
3. [Administrador de dispositivos y controladores](#3-administrador-de-dispositivos-y-controladores)
4. [Características opcionales de Windows](#4-características-opcionales-de-windows)
5. [Seguridad de Windows](#5-seguridad-de-windows)
   - [Áreas de protección](#51-áreas-de-protección)
   - [Microsoft Defender Antivirus desde PowerShell](#52-microsoft-defender-antivirus-desde-powershell)
6. [BitLocker](#6-bitlocker)
   - [Qué es y qué protege](#61-qué-es-y-qué-protege)
   - [Activar BitLocker](#62-activar-bitlocker)
   - [Clave de recuperación](#63-clave-de-recuperación)
7. [TPM y Secure Boot](#7-tpm-y-secure-boot)

---

## 1. Instalar y quitar software

### 1.1. Formas de instalar programas

En Windows hay varias formas de instalar software, cada una con distinto nivel de control y de riesgo:

| Forma | Formato | Quién lo ofrece | Riesgo |
|---|---|---|---|
| **Microsoft Store** | Paquetes MSIX | Microsoft (con revisión) | Bajo |
| **winget** | Descarga el instalador oficial | Repositorio de Microsoft y comunidad | Bajo a medio |
| **Instalador del fabricante** | `.exe` o `.msi` | El propio fabricante | Medio |
| **Instalador de terceros** | `.exe`, `.msi` | Webs de descargas | **Alto** (puede incluir programas no deseados o *malware*) |

> **Advertencia:** Descargar instaladores de portales de descargas genéricos es la fuente más común de infecciones y de «barras de herramientas» no deseadas. Prefiere siempre la **Microsoft Store**, **winget** o la **web oficial del fabricante**.

### 1.2. Microsoft Store

La **Microsoft Store** es la tienda de aplicaciones integrada. Se abre buscando **Microsoft Store** en Inicio.

> **Captura 10-01** · `imagenes/capturas/tema10/10-01_microsoft_store.png`
>
> **Cómo obtenerla:** pulsa `Win` y escribe `Microsoft Store`; ábrela. Haz clic en **Biblioteca** en el menú izquierdo.
>
> **Debe verse:** la tienda con el cuadro de búsqueda, las categorías y, en **Biblioteca**, las aplicaciones instaladas con el botón **Obtener actualizaciones**.

Las aplicaciones de la Store se actualizan solas y se ejecutan en un entorno con más restricciones que las clásicas. En un centro educativo, el acceso a la Store puede estar bloqueado por directiva.

### 1.3. winget

**winget** (*Windows Package Manager*) es el gestor de paquetes de línea de comandos de Microsoft. Viene incluido en Windows 11 (con el componente **Instalador de aplicación**). Es el equivalente de `apt` en Debian (apunte 27 del curso de Linux).

```powershell
winget search firefox
winget show Mozilla.Firefox
winget install --id Mozilla.Firefox -e
winget list
winget upgrade
winget upgrade --all
winget uninstall --id Mozilla.Firefox -e
```

| Comando | Descripción |
|---|---|
| `winget search texto` | Busca paquetes en los repositorios. |
| `winget show --id Id` | Muestra los datos de un paquete (versión, editor, instalador). |
| `winget install --id Id -e` | Instala el paquete. `-e` (`--exact`) exige coincidencia exacta del identificador. |
| `winget list` | Lista el software instalado en el equipo (con o sin winget). |
| `winget upgrade` | Muestra los paquetes que tienen versión nueva. |
| `winget upgrade --all` | Actualiza todos los paquetes. |
| `winget uninstall --id Id -e` | Desinstala el paquete. |
| `winget source list` | Muestra los repositorios configurados. |

Opciones útiles en instalaciones desatendidas:

| Opción | Descripción |
|---|---|
| `--silent` | Instalación sin ventanas. |
| `--accept-package-agreements` | Acepta los términos del paquete. |
| `--accept-source-agreements` | Acepta los términos del repositorio. |
| `--scope machine` | Instala para todos los usuarios (si el paquete lo permite). |

> **Captura 10-02** · `imagenes/capturas/tema10/10-02_winget_search.png`
>
> **Cómo obtenerla:** abre PowerShell (`Win + X`, `I`) y ejecuta `winget search firefox`. La primera vez pide aceptar los términos de los repositorios: escribe `S` (o `Y`).
>
> **Debe verse:** una tabla con las columnas **Nombre**, **Id**, **Versión** y **Origen**, con `Mozilla.Firefox` entre los resultados.

La gran ventaja de winget es que sirve para **reproducir un equipo**. Se puede exportar la lista de programas y volver a instalarlos en otro:

```powershell
winget export -o C:\apps.json
winget import -i C:\apps.json --accept-package-agreements --accept-source-agreements
```

> **Nota:** En una instalación recién hecha o en una máquina sin Internet, `winget` puede no funcionar la primera vez. Se resuelve abriendo antes la Microsoft Store para que actualice el **Instalador de aplicación**.

### 1.4. Desinstalar programas

La interfaz gráfica de desinstalación está en **Configuración > Aplicaciones > Aplicaciones instaladas**. El Panel de control clásico equivalente es `appwiz.cpl` (**Programas y características**).

> **Captura 10-03** · `imagenes/capturas/tema10/10-03_aplicaciones_instaladas.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Aplicaciones > Aplicaciones instaladas**. En inglés: *Settings > Apps > Installed apps*.
>
> **Debe verse:** la lista de aplicaciones con su tamaño y fecha de instalación, y el menú **…** de cada una con **Desinstalar**.

Un instalador `.msi` puede instalarse o desinstalarse sin ventanas con `msiexec`:

```powershell
msiexec /i "C:\Instaladores\programa.msi" /qn
msiexec /x "C:\Instaladores\programa.msi" /qn
```

| Opción | Descripción |
|---|---|
| `/i` | Instala el paquete. |
| `/x` | Desinstala el paquete. |
| `/qn` | Sin interfaz (silencioso). |
| `/l*v registro.txt` | Guarda un registro detallado de la instalación. |

---

## 2. Windows Update

**Windows Update** es el servicio que descarga e instala actualizaciones. Cada mes, el **segundo martes** (el llamado *Patch Tuesday*), Microsoft publica las actualizaciones de seguridad.

Tipos de actualizaciones:

| Tipo | Frecuencia | Contenido |
|---|---|---|
| **Actualización de calidad** (acumulativa) | Mensual | Correcciones de seguridad y errores. Cada una incluye las anteriores. |
| **Actualización de características** | Anual | Nueva versión de Windows (por ejemplo, 24H2 a 25H2). |
| **Controladores** | Cuando los publica el fabricante | Controladores de hardware. |
| **Definiciones** | Varias al día | Firmas de Microsoft Defender Antivirus. |

> **Captura 10-04** · `imagenes/capturas/tema10/10-04_windows_update_opciones.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Windows Update**. Despliega **Opciones avanzadas**.
>
> **Debe verse:** el botón **Buscar actualizaciones**, **Pausar actualizaciones**, y en **Opciones avanzadas** las **Opciones adicionales**, **Optimización de distribución** y **Historial de actualizaciones**.

Las opciones más usadas:

| Opción | Dónde | Para qué |
|---|---|---|
| **Pausar actualizaciones** | Página principal | Detiene las actualizaciones durante hasta 5 semanas (varía). |
| **Horas activas** | Opciones avanzadas | Franja en la que Windows **no reinicia** solo. |
| **Historial de actualizaciones** | Página principal | Lista lo instalado, con **Desinstalar actualizaciones** al final. |
| **Optimización de distribución** | Opciones avanzadas | Descarga actualizaciones desde otros equipos de la red local para ahorrar ancho de banda. |

Desde la consola, para consultar lo instalado:

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10
```

> **Nota:** En una organización con muchos equipos, las actualizaciones no se descargan una a una de Microsoft: se gestionan con **WSUS**, **Microsoft Intune** o **Windows Update for Business**, que permiten probarlas antes y desplegarlas por fases.

> **Importante:** Un equipo que no se actualiza acumula vulnerabilidades conocidas. En un aula, programa las actualizaciones en periodos sin clase y comprueba que los equipos quedan **al día** tras reiniciar.

---

## 3. Administrador de dispositivos y controladores

Un **controlador** (*driver*) es el programa que permite al sistema operativo comunicarse con un componente de hardware. Windows incluye muchos y obtiene otros por Windows Update, pero a veces hay que instalarlos a mano.

El **Administrador de dispositivos** muestra todo el hardware, agrupado por categorías, y su estado.

> **Captura 10-05** · `imagenes/capturas/tema10/10-05_administrador_dispositivos.png`
>
> **Cómo obtenerla:** pulsa `Win + X` y elige **Administrador de dispositivos**, o `Win + R` y `devmgmt.msc`. Despliega **Adaptadores de pantalla** y **Adaptadores de red**.
>
> **Debe verse:** el árbol con las categorías de hardware y los dispositivos de cada una, sin iconos de advertencia.

| Estado del icono | Significado |
|---|---|
| Sin icono especial | Funciona con normalidad. |
| Triángulo **amarillo** con `!` | Hay un problema (falta el controlador o falla). |
| Flecha **hacia abajo** | Dispositivo **deshabilitado**. |
| Interrogación **desconocido** | Windows no identifica el dispositivo. |

Operaciones con **clic derecho** sobre un dispositivo:

| Opción | Descripción |
|---|---|
| **Actualizar controlador** | Busca uno mejor en Windows Update o en una carpeta que indiques. |
| **Revertir controlador** (en **Propiedades > Controlador**) | Vuelve a la versión anterior. Es la solución cuando una actualización de controlador **causa** un problema. |
| **Deshabilitar dispositivo** | Lo apaga sin desinstalarlo. |
| **Desinstalar dispositivo** | Lo quita. Windows lo vuelve a detectar al reiniciar, o con **Buscar cambios de hardware**. |

Desde la consola:

```powershell
Get-PnpDevice -Status Error
pnputil /enum-drivers
```

| Comando | Descripción |
|---|---|
| `Get-PnpDevice` | Lista los dispositivos. Con `-Status Error` muestra los que tienen problemas. |
| `pnputil /enum-drivers` | Lista los controladores del almacén de controladores. |
| `pnputil /add-driver controlador.inf /install` | Instala un controlador desde su archivo `.inf` (como administrador). |

> **Recuerda:** El equivalente en Linux son los **módulos del núcleo** (`lsmod`, `modprobe`; apunte 04 del curso de Linux), con la diferencia de que en Linux la mayoría de controladores vienen en el propio núcleo.

---

## 4. Características opcionales de Windows

Windows incluye componentes que **no están activados** por defecto. Hay dos listas distintas:

| Lista | Dónde | Ejemplos |
|---|---|---|
| **Características de Windows** | `optionalfeatures` | Hyper-V, Windows Sandbox, Subsistema de Windows para Linux (WSL), Cliente Telnet, .NET Framework 3.5, SMB 1.0 |
| **Características opcionales** | **Configuración > Sistema > Características opcionales** | Cliente y servidor de OpenSSH, Herramientas RSAT, Fuentes adicionales |

> **Captura 10-06** · `imagenes/capturas/tema10/10-06_caracteristicas_opcionales.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Sistema > Características opcionales**. Pulsa **Ver características**.
>
> **Debe verse:** la lista de características instaladas y el botón para **Ver características** disponibles (con **Cliente OpenSSH** entre ellas).

Por PowerShell, con permisos de administrador:

```powershell
Get-WindowsOptionalFeature -Online | Where-Object State -eq Enabled
Enable-WindowsOptionalFeature -Online -FeatureName Containers-DisposableClientVM
Get-WindowsCapability -Online | Where-Object Name -like "OpenSSH*"
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```

| Cmdlet | Descripción |
|---|---|
| `Get-WindowsOptionalFeature -Online` | Lista las características de Windows y su estado. |
| `Enable-WindowsOptionalFeature` / `Disable-…` | Activa o desactiva una característica. `-FeatureName` indica cuál. |
| `Get-WindowsCapability -Online` | Lista las características opcionales (capacidades). |
| `Add-WindowsCapability` / `Remove-…` | Instala o quita una característica opcional. |

Algunas características se activan con un reinicio.

> **Nota:** `Containers-DisposableClientVM` es el nombre interno de **Windows Sandbox**, un entorno aislado y desechable, solo disponible en Pro o superior. Al cerrarlo, todo lo que se hizo dentro desaparece: es ideal para probar un programa dudoso.

> **Importante:** Un servidor **OpenSSH** (`OpenSSH.Server`) permite conectarse a Windows por SSH, como en Linux (apunte 34 del curso de Linux). Tras instalarlo hay que iniciar el servicio con `Start-Service sshd` y abrir el puerto 22 en el cortafuegos (tema 9).

---

## 5. Seguridad de Windows

### 5.1. Áreas de protección

**Seguridad de Windows** es la aplicación que agrupa las herramientas de seguridad integradas, incluido el antivirus **Microsoft Defender**. No hace falta instalar un antivirus adicional para un uso normal.

> **Captura 10-07** · `imagenes/capturas/tema10/10-07_seguridad_de_windows.png`
>
> **Cómo obtenerla:** pulsa `Win` y escribe `Seguridad de Windows`; ábrela. También: `Win + R`, `windowsdefender:`.
>
> **Debe verse:** la pantalla de inicio con las áreas de protección, cada una con un indicador verde de estado.

| Área | Qué protege |
|---|---|
| **Protección antivirus y contra amenazas** | Antivirus en tiempo real, análisis, historial de amenazas y **protección contra ransomware** (acceso controlado a carpetas). |
| **Protección de cuentas** | Inicio de sesión (Windows Hello, bloqueo dinámico). |
| **Firewall y protección de red** | El cortafuegos del tema 9, por perfil. |
| **Control de aplicaciones y del navegador** | **SmartScreen**, que avisa de descargas y sitios sospechosos. |
| **Seguridad del dispositivo** | Aislamiento del núcleo, TPM y arranque seguro (apartado 7). |
| **Rendimiento y estado del dispositivo** | Informe de estado, actualizaciones, almacenamiento. |
| **Opciones familiares** | Enlace a Microsoft Family Safety (tema 8). |

Dentro de **Protección antivirus y contra amenazas**, las opciones más relevantes:

| Función | Descripción |
|---|---|
| **Protección en tiempo real** | Analiza cada archivo al abrirlo o descargarlo. No debe desactivarse. |
| **Protección contra alteraciones** | Impide que *malware* desactive Defender. |
| **Acceso controlado a carpetas** | Solo deja modificar carpetas protegidas (Documentos, Imágenes…) a programas de confianza. Protege contra *ransomware*. |
| **Análisis sin conexión** | Reinicia el equipo y analiza antes de cargar Windows. Útil contra *malware* persistente. |

> **Advertencia:** Evita **desactivar** la protección en tiempo real «para que vaya más rápido» o para instalar algo. Si un programa legítimo da un falso positivo, se añade a las **exclusiones**, no se apaga el antivirus.

### 5.2. Microsoft Defender Antivirus desde PowerShell

Todas estas funciones se pueden consultar y controlar desde la consola:

```powershell
Get-MpComputerStatus | Select-Object AntivirusEnabled, RealTimeProtectionEnabled, AntivirusSignatureLastUpdated
Update-MpSignature
Start-MpScan -ScanType QuickScan
Get-MpThreat
```

| Cmdlet | Descripción |
|---|---|
| `Get-MpComputerStatus` | Estado de Defender: si está activo, si la protección en tiempo real funciona y cuándo se actualizaron las firmas. |
| `Update-MpSignature` | Actualiza las definiciones de virus. |
| `Start-MpScan -ScanType QuickScan` | Lanza un análisis rápido (`FullScan` para el completo). |
| `Get-MpThreat` | Muestra las amenazas detectadas. |
| `Add-MpPreference -ExclusionPath "C:\Ruta"` | Añade una exclusión de análisis. |

> **Captura 10-08** · `imagenes/capturas/tema10/10-08_get_mpcomputerstatus.png`
>
> **Cómo obtenerla:** abre PowerShell como administrador y ejecuta el primer comando de este apartado.
>
> **Debe verse:** `AntivirusEnabled : True`, `RealTimeProtectionEnabled : True` y la fecha reciente de las firmas.

---

## 6. BitLocker

### 6.1. Qué es y qué protege

**BitLocker** es el sistema de **cifrado de disco completo** de Windows. Cifra todo el contenido de una unidad, de modo que si alguien **roba el equipo o el disco**, no puede leer los datos conectándolo a otro ordenador.

> **Importante:** BitLocker protege los datos **en reposo** (equipo apagado o disco extraído). No protege contra un *malware* que se ejecute con la sesión abierta, ni contra alguien que conozca la contraseña.

La disponibilidad depende de la edición (tema 1):

| Edición | Cifrado disponible |
|---|---|
| **Home** | **Cifrado de dispositivo** automático (versión simplificada), si el hardware lo soporta y se inicia sesión con una cuenta Microsoft. |
| **Pro, Enterprise y Education** | **BitLocker** completo, con gestión de protectores y cifrado de unidades de datos. |

> **Nota:** En instalaciones limpias recientes de Windows 11 con cuenta Microsoft y hardware compatible, el cifrado se **activa automáticamente**, y la clave de recuperación se guarda en la cuenta Microsoft del usuario. Si no se sabe, hay que comprobarlo, porque afecta al **arranque dual** (tema 4) y a la **recuperación** (tema 5).

### 6.2. Activar BitLocker

BitLocker usa el **TPM** (apartado 7) para guardar la clave y desbloquear el disco automáticamente al arrancar, siempre que el arranque no haya sido alterado. Se activa en la interfaz gráfica o por consola.

> **Captura 10-09** · `imagenes/capturas/tema10/10-09_bitlocker.png`
>
> **Cómo obtenerla:** (edición Pro o superior) pulsa `Win + R`, escribe `control /name Microsoft.BitLockerDriveEncryption` y pulsa Intro.
>
> **Debe verse:** la ventana **Cifrado de unidad BitLocker** con las unidades del sistema y de datos, y el estado de cada una (**BitLocker desactivado** o **activado**) con el enlace **Activar BitLocker**.

Para una **unidad de datos** (por ejemplo, la `E:` del tema 3), el cifrado se activa con PowerShell, como administrador:

```powershell
Get-BitLockerVolume
Enable-BitLocker -MountPoint "E:" -EncryptionMethod XtsAes256 -UsedSpaceOnly -RecoveryPasswordProtector
manage-bde -status E:
```

| Elemento | Descripción |
|---|---|
| `Get-BitLockerVolume` | Muestra el estado de cifrado de cada volumen. |
| `-MountPoint "E:"` | Unidad que se cifra. |
| `-EncryptionMethod XtsAes256` | Algoritmo de cifrado (`XtsAes128` es el predeterminado). |
| `-UsedSpaceOnly` | Cifra solo el espacio **usado**, mucho más rápido en un disco nuevo. |
| `-RecoveryPasswordProtector` | Crea una **clave de recuperación** de 48 dígitos y la muestra. |
| `manage-bde -status E:` | Estado del cifrado, método y protectores. |

> **Captura 10-10** · `imagenes/capturas/tema10/10-10_manage_bde_status.png`
>
> **Cómo obtenerla:** tras cifrar la unidad de datos, ejecuta `manage-bde -status E:` en PowerShell como administrador.
>
> **Debe verse:** **Estado de conversión: Cifrado completo** (o en progreso), **Método de cifrado** y la lista de **Protectores de claves**.

Una **unidad de datos** puede protegerse con **contraseña** en lugar de TPM: `Enable-BitLocker -MountPoint "E:" -PasswordProtector` pide una contraseña por consola. Para desbloquearla: `Unlock-BitLocker -MountPoint "E:" -RecoveryPassword "xxxxxx-..."`.

### 6.3. Clave de recuperación

La **clave de recuperación** es un número de **48 dígitos** (ocho grupos de seis) que permite acceder a la unidad si falla el método normal, por ejemplo tras cambiar la placa base, actualizar el firmware o modificar el arranque.

Se puede guardar en: la **cuenta Microsoft**, un **archivo** (en un USB, nunca en la misma unidad cifrada), **impresa** o en **Microsoft Entra ID** o Active Directory en entornos empresariales.

```powershell
manage-bde -protectors -get C:
```

> **Advertencia:** Si se pierde la clave de recuperación y falla el desbloqueo normal, **los datos no se pueden recuperar**. No hay «puerta trasera». Guarda la clave en un lugar distinto del equipo, y comprueba que está accesible **antes** de necesitarla.

> **Nota:** Antes de cambiar el firmware, entrar en el BIOS o hacer arranque dual, **suspende** la protección con `Suspend-BitLocker -MountPoint "C:" -RebootCount 1`. Evita que BitLocker pida la clave de recuperación tras el cambio.

---

## 7. TPM y Secure Boot

Windows 11 exige dos componentes de seguridad del hardware (tema 2). Se explican aquí por qué.

**TPM** (*Trusted Platform Module*) es un chip, o una función del procesador, que guarda **claves criptográficas** y registra el **estado del arranque**. Las claves nunca salen del chip.

Qué hace Windows con él:

| Uso | Descripción |
|---|---|
| **BitLocker** | Guarda la clave de cifrado y solo la entrega si el arranque no ha sido alterado. |
| **Windows Hello** | Guarda las claves del PIN y de la biometría (tema 8). |
| **Atestación del equipo** | Demuestra a un servidor que el equipo arrancó en un estado fiable. |
| **Protección de credenciales** | Guarda secretos que ni el administrador puede extraer fácilmente. |

**Secure Boot** (arranque seguro) es una función de UEFI que **solo permite arrancar software firmado**. En cada arranque, el firmware comprueba la firma digital del cargador y no lo ejecuta si no es de confianza.

```mermaid
flowchart LR
    A["Firmware UEFI<br/>con claves de confianza"] -->|"comprueba firma"| B["Cargador de Windows<br/>(bootmgfw.efi)"] -->|"comprueba firma"| C["Núcleo de Windows"] --> D["Controladores<br/>y antimalware de arranque"]
    B -.->|"firma inválida"| E["No arranca"]
```

Esto protege contra los **bootkits**: *malware* que se instala antes de que cargue Windows y por tanto es invisible a un antivirus normal.

Comprobaciones:

```powershell
Confirm-SecureBootUEFI
Get-Tpm
```

| Cmdlet | Resultado |
|---|---|
| `Confirm-SecureBootUEFI` | `True` si Secure Boot está activado. |
| `Get-Tpm` | `TpmPresent` y `TpmReady` en `True` si hay un TPM listo. |

> **Captura 10-11** · `imagenes/capturas/tema10/10-11_seguridad_dispositivo.png`
>
> **Cómo obtenerla:** abre **Seguridad de Windows** > **Seguridad del dispositivo**. Pulsa **Detalles del procesador de seguridad** y **Aislamiento del núcleo**.
>
> **Debe verse:** el **Procesador de seguridad** (TPM) con su versión de especificación 2.0, el **Arranque seguro** activado y la opción **Integridad de memoria**.

La **integridad de memoria** (parte del **aislamiento del núcleo**) usa la virtualización para ejecutar el código del núcleo en un entorno protegido, de modo que un controlador malicioso no pueda modificarlo. Está activada por defecto en instalaciones nuevas de Windows 11.

> **Nota:** Secure Boot **no impide** instalar Linux: las distribuciones principales (Debian, Ubuntu) arrancan con un cargador intermedio, `shim`, firmado por Microsoft. Si una distribución no lo soporta, se puede desactivar Secure Boot en el firmware, pero Windows 11 lo seguirá exigiendo para cumplir los requisitos.

> **Recuerda:** Los tres elementos forman una cadena de confianza: **Secure Boot** garantiza que lo que arranca es auténtico, el **TPM** mide y registra ese arranque, y **BitLocker** entrega la clave de descifrado solo si la medición coincide con la esperada.
