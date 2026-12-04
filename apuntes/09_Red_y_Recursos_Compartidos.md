# Red y recursos compartidos

## Índice

1. [Configuración básica de red](#1-configuración-básica-de-red)
   - [Comprobar la configuración](#11-comprobar-la-configuración)
   - [Configurar una dirección IP fija](#12-configurar-una-dirección-ip-fija)
2. [Perfil de red](#2-perfil-de-red)
3. [Nombre del equipo y grupo de trabajo](#3-nombre-del-equipo-y-grupo-de-trabajo)
4. [Carpetas compartidas](#4-carpetas-compartidas)
   - [Compartir una carpeta](#41-compartir-una-carpeta)
   - [Permisos de recurso compartido y permisos NTFS](#42-permisos-de-recurso-compartido-y-permisos-ntfs)
   - [Recursos administrativos](#43-recursos-administrativos)
   - [Compartir con PowerShell](#44-compartir-con-powershell)
5. [Acceder a recursos compartidos](#5-acceder-a-recursos-compartidos)
   - [Rutas UNC](#51-rutas-unc)
   - [Conectar una unidad de red](#52-conectar-una-unidad-de-red)
   - [Credenciales guardadas](#53-credenciales-guardadas)
6. [Impresoras compartidas](#6-impresoras-compartidas)
7. [El cortafuegos de Windows](#7-el-cortafuegos-de-windows)
8. [Cambios recientes en SMB: el acceso como invitado](#8-cambios-recientes-en-smb-el-acceso-como-invitado)
9. [Resumen de una práctica de red entre dos equipos](#9-resumen-de-una-práctica-de-red-entre-dos-equipos)

---

## 1. Configuración básica de red

Antes de compartir nada, los equipos deben poder **verse** en la red. En el laboratorio, con dos máquinas virtuales en una red interna o en modo solo anfitrión (tema 2), hay que comprobar y, en su caso, fijar las direcciones IP.

### 1.1. Comprobar la configuración

La herramienta de siempre es `ipconfig`; PowerShell ofrece cmdlets que devuelven objetos:

```powershell
ipconfig /all
Get-NetIPConfiguration
Get-NetAdapter
```

| Comando | Descripción |
|---|---|
| `ipconfig /all` | Muestra la configuración completa de todos los adaptadores: IP, máscara, puerta de enlace, DNS y dirección MAC. |
| `Get-NetIPConfiguration` | Resumen de cada adaptador con su IP, puerta de enlace y DNS. |
| `Get-NetAdapter` | Lista los adaptadores con su estado y velocidad. |

> **Captura 09-01** · `imagenes/capturas/tema09/09-01_ipconfig_all.png`
>
> **Cómo obtenerla:** abre PowerShell (`Win + X`, `I`) y ejecuta `ipconfig /all`.
>
> **Debe verse:** el adaptador **Ethernet** con **Dirección física** (MAC), **Dirección IPv4**, **Máscara de subred**, **Puerta de enlace predeterminada** y **Servidores DNS**.

La interfaz gráfica de los adaptadores se abre con `ncpa.cpl`.

> **Captura 09-02** · `imagenes/capturas/tema09/09-02_conexiones_red.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `ncpa.cpl` y pulsa Intro.
>
> **Debe verse:** la ventana **Conexiones de red** con el adaptador **Ethernet** y su estado.

### 1.2. Configurar una dirección IP fija

Para que dos máquinas de una red interna se vean, se les asigna una IP fija de la misma red. Como ejemplo, la red `192.168.56.0/24`:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.56.10 -PrefixLength 24
```

`-PrefixLength 24` equivale a la máscara `255.255.255.0`. El nombre del adaptador (`Ethernet`) se averigua con `Get-NetAdapter`; en una VM con varios adaptadores puede ser `Ethernet 2`.

También se puede hacer en la interfaz gráfica:

> **Captura 09-03** · `imagenes/capturas/tema09/09-03_ip_estatica.png`
>
> **Cómo obtenerla:** abre `ncpa.cpl`, haz clic derecho en el adaptador > **Propiedades**, selecciona **Protocolo de Internet versión 4 (TCP/IPv4)** y pulsa **Propiedades**.
>
> **Debe verse:** la opción **Usar la siguiente dirección IP** con la IP, la máscara y, si procede, la puerta de enlace.

Para volver a DHCP:

```powershell
Remove-NetIPAddress -InterfaceAlias "Ethernet" -Confirm:$false
Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Enabled
```

> **Nota:** Este tema se centra en compartir recursos. La configuración de red completa se trata en el apunte 31 del curso de Linux, con los mismos conceptos (IP, máscara, puerta de enlace, DNS).

---

## 2. Perfil de red

Cada red a la que se conecta Windows tiene un **perfil de red** que decide qué tan abierto está el equipo en ella:

| Perfil | Cuándo se usa | Efecto |
|---|---|---|
| **Pública** (valor por defecto en redes nuevas) | Cafeterías, aeropuertos, redes no fiables | El equipo es **invisible** en la red y no acepta conexiones de compartición. Las reglas del cortafuegos son las más restrictivas. |
| **Privada** | Casa, laboratorio, redes de confianza | El equipo se puede **descubrir** y se permite compartir archivos e impresoras. |
| **De dominio** | El equipo pertenece a un dominio de Active Directory | Lo asigna el dominio automáticamente. |

> **Captura 09-04** · `imagenes/capturas/tema09/09-04_perfil_red.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Red e Internet > Ethernet**. En inglés: *Settings > Network & internet > Ethernet*.
>
> **Debe verse:** el **Tipo de perfil de red** con las opciones **Red pública (recomendado)** y **Red privada**.

Desde PowerShell, con permisos de administrador:

```powershell
Get-NetConnectionProfile
Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private
```

| Cmdlet | Descripción |
|---|---|
| `Get-NetConnectionProfile` | Muestra el nombre de la red, el adaptador y su categoría (`Public`, `Private`, `DomainAuthenticated`). |
| `Set-NetConnectionProfile -NetworkCategory Private` | Cambia el perfil a privado. |

> **Importante:** Las redes nuevas empiezan como **Públicas**. Si dos equipos del laboratorio no se ven, lo primero que hay que mirar es que **ambos** tengan el perfil **Privado**.

---

## 3. Nombre del equipo y grupo de trabajo

Para identificarse en la red, cada equipo tiene un **nombre** (máximo 15 caracteres para NetBIOS, sin espacios ni caracteres especiales) y pertenece a un **grupo de trabajo** o a un **dominio**.

| | Grupo de trabajo | Dominio |
|---|---|---|
| Administración | Cada equipo gestiona sus propias cuentas | Las cuentas se gestionan de forma central (Active Directory) |
| Tamaño | Pequeñas redes (hasta unos 10-20 equipos) | Cualquiera |
| Edición necesaria | Todas | Pro, Enterprise o Education (tema 1) |
| Nombre por defecto | `WORKGROUP` | El del dominio |

En el grupo de trabajo, cada equipo es independiente, y la **misma cuenta debe existir en cada equipo** al que se quiera acceder.

El nombre y el grupo se cambian en **Propiedades del sistema**:

> **Captura 09-05** · `imagenes/capturas/tema09/09-05_propiedades_sistema.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `sysdm.cpl` y pulsa Intro. Ve a la pestaña **Nombre de equipo** y pulsa **Cambiar**.
>
> **Debe verse:** el cuadro **Cambios en el nombre o el dominio del equipo** con el **Nombre de equipo** y la opción **Miembro de** (**Dominio** o **Grupo de trabajo** con `WORKGROUP`).

O con PowerShell:

```powershell
Rename-Computer -NewName "WIN11-SRV" -Restart
Add-Computer -WorkgroupName "LAB"
```

`Add-Computer -WorkgroupName` cambia el grupo de trabajo y requiere un reinicio. El nombre actual se muestra con `hostname`.

> **Nota:** El nombre del equipo se usa para resolverlo en la red local (NetBIOS y LLMNR). Dos equipos con el mismo nombre dan errores, algo habitual al **clonar** máquinas virtuales (tema 2).

---

## 4. Carpetas compartidas

### 4.1. Compartir una carpeta

**Compartir una carpeta** hace que otros equipos puedan acceder a ella por la red mediante el protocolo **SMB** (*Server Message Block*), el mismo que usa Samba en Linux (apunte 05 de *Sistemas operativos en red*).

El camino gráfico más completo, que ofrece todas las opciones:

1. Crea la carpeta, por ejemplo `C:\Datos`.
2. Clic derecho > **Propiedades** > pestaña **Compartir** > **Uso compartido avanzado**.
3. Marca **Compartir esta carpeta**, ponle un **nombre de recurso** (por ejemplo `Datos`) y pulsa **Permisos**.

> **Captura 09-06** · `imagenes/capturas/tema09/09-06_uso_compartido_avanzado.png`
>
> **Cómo obtenerla:** crea `C:\Datos`, haz clic derecho > **Propiedades** > **Compartir** > **Uso compartido avanzado**.
>
> **Debe verse:** la casilla **Compartir esta carpeta**, el **Nombre del recurso compartido**, el límite de usuarios y los botones **Permisos** y **Almacenamiento en caché**.

> **Captura 09-07** · `imagenes/capturas/tema09/09-07_permisos_recurso.png`
>
> **Cómo obtenerla:** en la ventana anterior, pulsa **Permisos**.
>
> **Debe verse:** la lista **Nombres de grupos o usuarios** (por defecto **Todos** con **Lectura**) y las casillas **Control total**, **Cambiar** y **Leer**.

Hay también un asistente más simple (botón **Compartir** del Explorador), que gestiona los dos tipos de permisos a la vez y suele dar resultados confusos. Para clase se usa **Uso compartido avanzado**.

Para que la compartición funcione, deben estar activados los **elementos de uso compartido** en la configuración avanzada:

> **Captura 09-08** · `imagenes/capturas/tema09/09-08_uso_compartido_avanzado_red.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Red e Internet > Configuración de red avanzada > Configuración de uso compartido avanzado**.
>
> **Debe verse:** para la red **Privada**, los interruptores **Detección de redes** y **Uso compartido de archivos e impresoras** activados.

### 4.2. Permisos de recurso compartido y permisos NTFS

Una carpeta compartida tiene **dos capas de permisos** a la vez:

| Capa | Dónde se configura | Cuándo se aplica |
|---|---|---|
| **Permisos de recurso compartido** | **Uso compartido avanzado > Permisos** | **Solo al acceder por la red.** |
| **Permisos NTFS** | **Pestaña Seguridad** (tema 8) | **Siempre**, tanto por la red como en el propio equipo. |

Los permisos de recurso compartido son solo tres:

| Permiso | Permite |
|---|---|
| **Leer** | Ver y ejecutar. |
| **Cambiar** | Leer, y además crear, modificar y eliminar. |
| **Control total** | Cambiar, y además modificar permisos. |

**Cómo se combinan.** Cuando se accede por la red, Windows calcula el permiso efectivo de cada capa por separado, y **gana el más restrictivo**.

```mermaid
flowchart LR
    U["Usuario accede<br/>por la red"] --> S["Permiso de recurso<br/>compartido"]
    S --> N["Permiso NTFS"]
    N --> R["Permiso efectivo =<br/>el MÁS RESTRICTIVO<br/>de los dos"]
```

| Recurso compartido | NTFS | Resultado por la red | Resultado en local |
|---|---|---|---|
| Control total | Modificar | **Modificar** | Modificar |
| Cambiar | Lectura | **Lectura** | Lectura |
| Leer | Modificar | **Lectura** | Modificar |
| Cambiar | Sin permiso | **Sin acceso** | Sin acceso |

> **Importante:** Acceder en local **no usa** los permisos del recurso compartido, solo los NTFS. Un usuario que inicie sesión en el propio servidor tiene más permisos que por la red si el recurso compartido restringe.

La práctica recomendada para simplificar:

1. En el **recurso compartido**, dar **Control total** a **Usuarios autenticados** (o a **Todos**).
2. Gestionar el acceso real **solo con permisos NTFS**, por grupos.

Así hay **un único sitio** donde mirar cuando un usuario no puede acceder, y los permisos valen igual en local y por la red.

> **Recuerda:** Además, los permisos de **varios grupos** a los que pertenece un usuario se suman dentro de cada capa (tema 8), y el **Denegar** prevalece sobre el **Permitir**.

### 4.3. Recursos administrativos

Windows crea automáticamente unos **recursos compartidos ocultos**, que terminan en `$`:

| Recurso | Apunta a | Para qué sirve |
|---|---|---|
| `C$`, `D$`… | La raíz de cada unidad | Acceso administrativo completo al disco, solo para administradores. |
| `ADMIN$` | `C:\Windows` | Gestión remota. |
| `IPC$` | (canal de comunicación) | Comunicación entre procesos, necesario para otras operaciones de red. |
| `PRINT$` | Controladores de impresora | Solo si hay impresoras compartidas. |

El **`$` final hace que el recurso no aparezca** al explorar el equipo en la red, pero se puede acceder escribiendo la ruta completa (`\\SERVIDOR\C$`). Es un truco para **compartir en privado**: `Datos$` no se ve, aunque quien conoce el nombre y tiene permisos entra.

> **Advertencia:** Un recurso con `$` no es una medida de seguridad, solo de discreción. La seguridad la dan los permisos.

### 4.4. Compartir con PowerShell

Los cmdlets del módulo `SmbShare` sirven para compartir en scripts y en máquinas sin interfaz:

```powershell
New-SmbShare -Name "Datos" -Path "C:\Datos" -FullAccess "Usuarios autenticados"
Get-SmbShare
Get-SmbShareAccess -Name "Datos"
Remove-SmbShare -Name "Datos" -Force
```

| Cmdlet y parámetro | Descripción |
|---|---|
| `New-SmbShare -Name -Path` | Crea el recurso compartido. |
| `-FullAccess`, `-ChangeAccess`, `-ReadAccess` | Usuarios o grupos con cada nivel de permiso de recurso. |
| `Get-SmbShare` | Lista los recursos compartidos (incluidos los administrativos). |
| `Get-SmbShareAccess` | Muestra los permisos de recurso de un recurso compartido. |
| `Grant-SmbShareAccess` / `Revoke-SmbShareAccess` | Añade o quita permisos. |
| `Remove-SmbShare` | Deja de compartir (la carpeta **no se borra**). |

El equivalente de CMD es `net share`:

```powershell
net share
net share Datos=C:\Datos /GRANT:"Usuarios autenticados",FULL
net share Datos /DELETE
```

> **Captura 09-09** · `imagenes/capturas/tema09/09-09_get_smbshare.png`
>
> **Cómo obtenerla:** abre PowerShell como administrador, comparte `C:\Datos` y ejecuta `Get-SmbShare`.
>
> **Debe verse:** la lista con `ADMIN$`, `C$`, `IPC$` y el recurso `Datos`, con su ruta y su descripción.

---

## 5. Acceder a recursos compartidos

### 5.1. Rutas UNC

Una **ruta UNC** (*Universal Naming Convention*) identifica un recurso compartido de la red:

```text
\\servidor\recurso\carpeta\archivo.txt
```

| Parte | Significado |
|---|---|
| `\\` | Indica que es un recurso de red. |
| `servidor` | Nombre del equipo o su dirección IP (`\\192.168.56.10`). |
| `recurso` | Nombre del recurso compartido (no la ruta real de la carpeta). |
| `carpeta\archivo.txt` | Ruta dentro del recurso. |

Ejemplos: `\\WIN11-SRV\Datos`, `\\192.168.56.10\Datos\informe.docx`.

Se pueden escribir directamente en la barra de dirección del Explorador o en **Ejecutar** (`Win + R`).

> **Captura 09-10** · `imagenes/capturas/tema09/09-10_ruta_unc.png`
>
> **Cómo obtenerla:** en el equipo cliente, pulsa `Win + R`, escribe `\\192.168.56.10\Datos` (la IP del servidor) y pulsa Intro.
>
> **Debe verse:** la ventana de **Seguridad de Windows** pidiendo credenciales (o directamente el contenido del recurso, si ya se guardaron).

> **Nota:** Se puede entrar por **IP** o por **nombre**. La IP funciona siempre; el nombre depende de que la resolución de nombres de la red funcione (NetBIOS o DNS). En caso de duda, prueba con la IP.

Al escribir una ruta UNC, Windows pide las credenciales de una **cuenta que exista en el servidor** y tenga permisos. Se escribe como `SERVIDOR\usuario`, por ejemplo `WIN11-SRV\ana`.

### 5.2. Conectar una unidad de red

Para tener un recurso compartido siempre accesible con una letra, como si fuera un disco local, se **conecta como unidad de red**.

> **Captura 09-11** · `imagenes/capturas/tema09/09-11_conectar_unidad.png`
>
> **Cómo obtenerla:** en el Explorador, pulsa **Este equipo**, el menú **…** de la barra de comandos y **Conectar a unidad de red**.
>
> **Debe verse:** el cuadro con la **Unidad** (letra), la **Carpeta** (`\\servidor\recurso`) y las casillas **Volver a conectar al iniciar sesión** y **Conectar con credenciales diferentes**.

Por línea de comandos, con `net use`:

```powershell
net use
net use Z: \\WIN11-SRV\Datos /user:WIN11-SRV\ana /persistent:yes
net use Z: /delete
net use * /delete
```

| Comando | Descripción |
|---|---|
| `net use` | Lista las conexiones de red activas. |
| `net use Z: \\srv\recurso` | Conecta el recurso a la unidad `Z:`. |
| `/user:srv\usuario` | Usa esa cuenta; pide la contraseña. |
| `/persistent:yes` | La conexión se **restablece** en cada inicio de sesión. `no` la deja solo para la sesión. |
| `net use Z: /delete` | Desconecta la unidad. |
| `net use * /delete` | Desconecta todas. |

PowerShell ofrece su propia versión:

```powershell
New-PSDrive -Name Z -PSProvider FileSystem -Root "\\WIN11-SRV\Datos" -Persist -Credential (Get-Credential)
```

`-Persist` hace la unidad visible en el Explorador y duradera; `Get-Credential` pide usuario y contraseña en una ventana.

> **Recuerda:** Es el equivalente a `mount -t cifs //servidor/recurso /mnt/punto` en Linux (apunte 25 del curso de Linux).

### 5.3. Credenciales guardadas

Si se marca **Recordar mis credenciales** al acceder, Windows las guarda en el **Administrador de credenciales** y no las vuelve a pedir. Esto es práctico, pero causa un problema típico: **cambiar de usuario** en un mismo servidor, porque Windows reutiliza las credenciales guardadas.

Se consultan y se borran con:

```powershell
cmdkey /list
cmdkey /delete:WIN11-SRV
net use \\WIN11-SRV\IPC$ /delete
```

| Comando | Descripción |
|---|---|
| `cmdkey /list` | Lista las credenciales guardadas. |
| `cmdkey /delete:servidor` | Borra las del servidor indicado. |
| `net use \\servidor\IPC$ /delete` | Cierra la sesión activa con ese servidor, para poder entrar con otro usuario. |

La interfaz gráfica es el **Administrador de credenciales** (`control keymgr.dll`), en la sección **Credenciales de Windows**.

> **Importante:** Windows **solo permite una sesión con credenciales distintas por servidor al mismo tiempo**. Para entrar con otro usuario, hay que cerrar la sesión anterior con `net use * /delete`.

---

## 6. Impresoras compartidas

Una impresora conectada a un equipo (o configurada en él) se puede **compartir** para que los demás la usen.

**En el equipo que comparte:**

> **Captura 09-12** · `imagenes/capturas/tema09/09-12_impresoras.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Bluetooth y dispositivos > Impresoras y escáneres**. Selecciona una impresora y pulsa **Propiedades de la impresora**. En la pestaña **Compartir**, marca **Compartir esta impresora**.
>
> **Debe verse:** la lista de impresoras (incluida **Microsoft Print to PDF**) y la pestaña **Compartir** con el **Nombre del recurso compartido**.

Para practicar sin una impresora física, se puede usar la impresora virtual **Microsoft Print to PDF**, que viene instalada y guarda el resultado como archivo PDF.

**En el equipo cliente**, se conecta a la impresora compartida con su ruta UNC:

```powershell
Add-Printer -ConnectionName "\\WIN11-SRV\ImpresoraAula"
Get-Printer
```

| Cmdlet | Descripción |
|---|---|
| `Get-Printer` | Lista las impresoras instaladas. |
| `Add-Printer -ConnectionName \\srv\imp` | Se conecta a una impresora compartida. |
| `Remove-Printer` | Elimina la impresora. |
| `Get-PrintJob -PrinterName "Nombre"` | Muestra la cola de impresión. |

También sirve **Agregar impresora** en la misma página de Configuración, con **Agregar manualmente** y escribiendo la ruta `\\servidor\impresora`.

> **Advertencia:** Tras las vulnerabilidades de **PrintNightmare** (2021), Windows exige permisos de administrador para instalar controladores de impresora desde la red. Si un cliente estándar no puede conectar una impresora compartida, suele ser por esto: instala antes el controlador o conecta con un administrador.

> **Nota:** El **Servicio de cola de impresión** (`Spooler`) debe estar en ejecución. Se reinicia con `Restart-Service Spooler`.

---

## 7. El cortafuegos de Windows

El **Firewall de Windows Defender** filtra las conexiones **entrantes** y **salientes** del equipo. Tiene un conjunto de reglas **distinto para cada perfil** de red (Pública, Privada, Dominio).

Por defecto, el firewall **bloquea las conexiones entrantes** que no tengan una regla que las permita. Esto explica varios problemas típicos del laboratorio:

| Síntoma | Causa | Solución |
|---|---|---|
| `ping` al equipo no responde | La regla de **eco ICMPv4** entrante está deshabilitada por defecto | Habilitarla (apartado siguiente) |
| No se ve el equipo ni sus recursos compartidos | Perfil de red **Público** | Cambiarlo a **Privado** |
| Error al acceder a `\\servidor\recurso` | Puerto **445** (SMB) bloqueado | Habilitar las reglas de **Uso compartido de archivos e impresoras** |

La consola gráfica es **Windows Defender Firewall con seguridad avanzada** (`wf.msc`).

> **Captura 09-13** · `imagenes/capturas/tema09/09-13_wf_msc.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `wf.msc` y pulsa Intro. Selecciona **Reglas de entrada**.
>
> **Debe verse:** la lista de reglas de entrada con las columnas **Nombre**, **Grupo**, **Perfil**, **Habilitada** y **Acción**, incluidas las de **Uso compartido de archivos e impresoras (SMB de entrada)**.

La forma más rápida de habilitar la compartición es activar el **grupo de reglas** correspondiente. El nombre del grupo **depende del idioma** del sistema, así que primero se consulta:

```powershell
Get-NetFirewallRule | Select-Object -ExpandProperty DisplayGroup -Unique | Sort-Object
Enable-NetFirewallRule -DisplayGroup "Uso compartido de archivos e impresoras"
```

En un sistema en inglés, el grupo es `File and Printer Sharing`.

Para permitir el **ping** (ICMP de tipo 8, «solicitud de eco») hay que crear o habilitar una regla:

```powershell
New-NetFirewallRule -DisplayName "Permitir ping (ICMPv4)" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
```

| Parámetro | Descripción |
|---|---|
| `-DisplayName` | Nombre de la regla. |
| `-Protocol ICMPv4` | Protocolo (también `TCP` o `UDP`, con `-LocalPort`). |
| `-IcmpType 8` | Tipo de mensaje ICMP: 8 es la solicitud de eco (`ping`). |
| `-Direction Inbound` | Tráfico entrante. |
| `-Action Allow` | Permite el tráfico. |

Para abrir un puerto TCP concreto, por ejemplo uno de Escritorio remoto (3389):

```powershell
New-NetFirewallRule -DisplayName "Escritorio remoto" -Protocol TCP -LocalPort 3389 -Direction Inbound -Action Allow
```

El estado de cada perfil se ve con `Get-NetFirewallProfile`.

> **Advertencia:** No **desactives** el cortafuegos para «arreglar» un problema de conexión. Es una mala práctica que deja el equipo expuesto. Habilita solo la regla que hace falta, y solo en el perfil necesario.

> **Recuerda:** En Linux, esto se corresponde con `ufw` o `nftables` (apuntes 44 y 46 del curso de Linux). El concepto es el mismo: política de entrada restrictiva y reglas para lo que se desea permitir.

---

## 8. Cambios recientes en SMB: el acceso como invitado

En los últimos años Microsoft ha endurecido SMB, y varias prácticas que funcionaban en Windows 7 o 10 **fallan hoy** en Windows 11. Es una fuente de dudas muy frecuente.

| Cambio | Efecto |
|---|---|
| **SMB 1 deshabilitado** | El protocolo antiguo ya no se instala. Equipos muy antiguos (Windows XP) y algunos NAS no pueden conectarse. |
| **Acceso de invitado no seguro deshabilitado** | Un recurso compartido que da acceso a **Todos** sin pedir usuario ya no se puede abrir desde Windows 11 sin autenticación. |
| **Firma SMB obligatoria** | Las últimas versiones de Windows 11 exigen **firma** en las conexiones SMB. Un servidor que no la soporta (como un Samba mal configurado) no se puede usar. |

El síntoma típico del segundo caso es el mensaje:

> **No se puede acceder a esta carpeta compartida porque las directivas de seguridad de su organización bloquean el acceso de invitados no autenticados.**

> **Nota:** Qué cambia exactamente en cada edición y compilación (Home, Pro o Enterprise) varía entre versiones. Comprueba la configuración real con `Get-SmbClientConfiguration | Select-Object EnableInsecureGuestLogons, RequireSecuritySignature` antes de dar por supuesto cómo se comporta.

**La solución correcta** es **no usar acceso de invitado**: crear en el servidor un usuario con contraseña y conectarse con él. Es lo que se hace en este tema (apartado 5.2).

La solución «rápida» se puede aplicar solo en un **laboratorio aislado**, nunca en un equipo real:

```powershell
Set-SmbClientConfiguration -EnableInsecureGuestLogons $true -Force
```

> **Advertencia:** Permitir el acceso de invitado inseguro deja el equipo vulnerable a ataques de suplantación en la red. Hazlo solo en una máquina virtual sin conexión a una red real, y vuelve a desactivarlo con `-EnableInsecureGuestLogons $false`.

Otros comandos útiles de diagnóstico de SMB:

| Comando | Descripción |
|---|---|
| `Get-SmbConnection` | Muestra las conexiones SMB abiertas desde este equipo (cliente). |
| `Get-SmbSession` | En el servidor, muestra las sesiones de los clientes conectados. |
| `Get-SmbServerConfiguration` | Muestra la configuración del servidor SMB (firma, versiones). |
| `Test-NetConnection -ComputerName srv -Port 445` | Comprueba que el puerto SMB del servidor es alcanzable. |

> **Captura 09-14** · `imagenes/capturas/tema09/09-14_test_netconnection.png`
>
> **Cómo obtenerla:** en el equipo cliente, abre PowerShell y ejecuta `Test-NetConnection -ComputerName 192.168.56.10 -Port 445`.
>
> **Debe verse:** `TcpTestSucceeded : True` si el servidor es alcanzable, o `False` si algo (firewall o perfil de red) lo impide.

---

## 9. Resumen de una práctica de red entre dos equipos

Esta secuencia resume cómo montar y comprobar una carpeta compartida entre dos máquinas virtuales (**SERVIDOR** y **CLIENTE**), uniendo los conceptos del tema:

1. **Red:** conecta ambas máquinas a una red interna o solo-anfitrión y asigna IPs fijas de la misma red (apartado 1.2).
2. **Perfil:** pon el perfil de red de ambas en **Privado** (apartado 2).
3. **Conectividad:** habilita el ping en ambas y comprueba con `ping` (apartado 7).
4. **Servidor:** crea `C:\Datos`, crea un usuario `alumno` con `net user` (tema 8) y concede permisos **NTFS** con `icacls`.
5. **Compartir:** comparte `C:\Datos` con `New-SmbShare`, con **Control total** al grupo **Usuarios autenticados** (apartado 4.4).
6. **Cliente:** abre `\\IP\Datos` e identifícate como `SERVIDOR\alumno` (apartado 5.1).
7. **Unidad de red:** conecta `Z:` con `net use` (apartado 5.2).
8. **Prueba de permisos:** comprueba que `alumno` solo puede hacer lo que los permisos NTFS le dejan (apartado 4.2).
9. **Limpieza:** `net use * /delete` en el cliente y `Remove-SmbShare` en el servidor.

> **Recuerda:** Si algo falla, el orden de diagnóstico es: **IP y ping** (apartado 1), **perfil de red** (apartado 2), **cortafuegos** (apartado 7), **credenciales** (apartado 5.3) y **permisos** (apartado 4.2).
