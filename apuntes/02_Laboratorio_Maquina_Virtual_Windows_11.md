# Montar el laboratorio: una máquina virtual con Windows 11

## Índice

1. [Por qué trabajar en una máquina virtual](#1-por-qué-trabajar-en-una-máquina-virtual)
2. [VirtualBox](#2-virtualbox)
   - [Qué es y por qué se usa en el curso](#21-qué-es-y-por-qué-se-usa-en-el-curso)
   - [Instalación y Extension Pack](#22-instalación-y-extension-pack)
   - [Otros hipervisores](#23-otros-hipervisores)
   - [Conflicto con las funciones de virtualización de Windows](#24-conflicto-con-las-funciones-de-virtualización-de-windows)
3. [Requisitos de Windows 11 en una máquina virtual](#3-requisitos-de-windows-11-en-una-máquina-virtual)
   - [Requisitos mínimos](#31-requisitos-mínimos)
   - [Comprobar la virtualización del equipo anfitrión](#32-comprobar-la-virtualización-del-equipo-anfitrión)
4. [Recursos de la máquina virtual](#4-recursos-de-la-máquina-virtual)
   - [Memoria RAM y procesadores](#41-memoria-ram-y-procesadores)
   - [Disco: fijo o dinámico](#42-disco-fijo-o-dinámico)
5. [Convenciones del laboratorio](#5-convenciones-del-laboratorio)
6. [Crear la máquina virtual paso a paso](#6-crear-la-máquina-virtual-paso-a-paso)
   - [El asistente](#61-el-asistente)
   - [Ajustes imprescindibles: EFI, TPM y Secure Boot](#62-ajustes-imprescindibles-efi-tpm-y-secure-boot)
   - [Ajustes recomendados](#63-ajustes-recomendados)
7. [Modos de red de VirtualBox](#7-modos-de-red-de-virtualbox)
   - [Los modos](#71-los-modos)
   - [Qué modo usar en cada tema](#72-qué-modo-usar-en-cada-tema)
   - [Crear una red solo anfitrión](#73-crear-una-red-solo-anfitrión)
   - [Reenvío de puertos en NAT](#74-reenvío-de-puertos-en-nat)
8. [Instantáneas y clonación](#8-instantáneas-y-clonación)
9. [Guest Additions](#9-guest-additions)
   - [Instalación](#91-instalación)
   - [Portapapeles y arrastrar y soltar](#92-portapapeles-y-arrastrar-y-soltar)
   - [Carpetas compartidas con el anfitrión](#93-carpetas-compartidas-con-el-anfitrión)
   - [Teclas especiales de VirtualBox](#94-teclas-especiales-de-virtualbox)
10. [Exportar e importar máquinas (OVA)](#10-exportar-e-importar-máquinas-ova)
11. [VBoxManage: VirtualBox por línea de comandos](#11-vboxmanage-virtualbox-por-línea-de-comandos)

---

## 1. Por qué trabajar en una máquina virtual

Una **máquina virtual** (VM) es un equipo simulado por software que se ejecuta dentro de otro equipo, llamado **anfitrión** (*host*). El sistema que corre dentro de la máquina virtual se llama **invitado** (*guest*). El programa que crea y ejecuta las máquinas virtuales es el **hipervisor**.

Para este curso es la forma más cómoda y segura de practicar:

- **Se puede romper sin consecuencias.** Se pueden probar particiones, reparaciones de arranque o cambios de permisos sin riesgo para el equipo real.
- **Se puede volver atrás** con instantáneas (apartado 8).
- **Se pueden tener varias ediciones y varios sistemas** (Windows 11 Pro, Windows 11 Enterprise, Debian) en un mismo equipo.
- **Se aísla del equipo real**, algo importante al probar scripts o configuraciones de seguridad.

> **Importante:** Muchas prácticas de administración (`lusrmgr.msc`, `gpedit.msc`, Escritorio remoto entrante, BitLocker) no existen en Windows 11 Home (tema 1). El laboratorio debe usar una edición **Pro** o **Enterprise**, aunque el equipo anfitrión sea Home.

---

## 2. VirtualBox

### 2.1. Qué es y por qué se usa en el curso

**Oracle VirtualBox** es un hipervisor de código abierto (licencia GPL en su núcleo), gratuito y multiplataforma (Windows, Linux, macOS). Es el que se usa en **todo el curso**, igual que en el curso de Linux de este mismo repositorio, por estos motivos:

- Funciona también en equipos con Windows 11 **Home**, que no incluyen Hyper-V.
- Soporta **TPM 2.0 y Secure Boot** virtuales desde la versión 7.0, necesarios para Windows 11.
- Permite varias redes virtuales (NAT, red interna, solo anfitrión) con las que se montan los laboratorios de red.
- Sus máquinas se pueden **exportar** como un único archivo y repartir por el aula.

> **Nota:** Estos apuntes están escritos para **VirtualBox 7.x**. Los menús pueden cambiar ligeramente de una versión menor a otra; el nombre de las opciones es el que se usa en la interfaz en español, con el inglés cuando conviene.

### 2.2. Instalación y Extension Pack

VirtualBox se descarga de `virtualbox.org` (apartado **Downloads**). Se instala con el asistente, aceptando las opciones por defecto. Al instalar, Windows avisa de que se **desconectará la red un momento**, porque se instalan adaptadores virtuales.

Dos componentes opcionales:

| Componente | Qué aporta | Licencia |
|---|---|---|
| **Extension Pack** | USB 2.0 y 3.0, cifrado del disco de la VM, arranque PXE | Gratuito para uso **personal y educativo** |
| **Guest Additions** | Mejoras dentro de la máquina (apartado 9) | Incluidas en VirtualBox |

Para este curso **no hace falta el Extension Pack**. Solo es necesario si se quieren usar memorias USB conectadas a la VM.

> **Captura 02-01** · `imagenes/capturas/tema02/02-01_virtualbox_ventana.png`
>
> **Cómo obtenerla:** abre **Oracle VirtualBox Manager** desde el menú Inicio (`Win` y escribe `VirtualBox`).
>
> **Debe verse:** la ventana principal con el panel de máquinas a la izquierda, la barra de herramientas (**Nueva**, **Añadir**, **Configuración**, **Descartar**, **Iniciar**) y, si ya hay máquinas, la lista de ellas.

Para comprobar la versión instalada: **Ayuda > Acerca de VirtualBox**, o en la consola:

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" --version
```

### 2.3. Otros hipervisores

Hay otras opciones en un equipo Windows. No se usan en el curso, pero conviene saber que existen:

| Hipervisor | Resumen |
|---|---|
| **VMware Workstation Pro** | De Broadcom. Gratuito en la actualidad (el *Workstation Player* ya no existe). Muy buen rendimiento gráfico. |
| **Hyper-V** | Integrado en Windows 11 **Pro, Enterprise y Education**. De tipo 1. Se activa en `optionalfeatures`. No está en Home. |
| **Windows Subsystem for Linux (WSL)** | No es un hipervisor completo: ejecuta Linux dentro de Windows. Útil para desarrollo. |

> **Nota:** Las capturas y los comandos del curso asumen VirtualBox. Si se usa otro hipervisor, los conceptos (RAM, disco, red, instantáneas) son los mismos, pero los menús cambian.

### 2.4. Conflicto con las funciones de virtualización de Windows

VirtualBox funciona mejor cuando **ningún otro programa usa la virtualización por hardware**. En Windows, algunas funciones usan esa virtualización y obligan a VirtualBox a trabajar a través de la **Plataforma del hipervisor de Windows**, lo que lo hace **mucho más lento**.

| Función de Windows | Dónde se activa | Efecto en VirtualBox |
|---|---|---|
| **Hyper-V** | `optionalfeatures` | VirtualBox funciona más lento |
| **Plataforma de máquina virtual** y **Plataforma del hipervisor de Windows** | `optionalfeatures` | Igual |
| **WSL 2** y **Windows Sandbox** | `optionalfeatures` | Igual (usan Hyper-V) |
| **Integridad de memoria** (aislamiento del núcleo) | Seguridad de Windows > Seguridad del dispositivo | Puede ralentizar o impedir arrancar la VM |

Si las máquinas van lentas, se puede comprobar con la propia ventana de VirtualBox: un icono de **tortuga verde** en la esquina inferior derecha de la ventana de la máquina indica que VirtualBox usa el modo lento.

> **Captura 02-02** · `imagenes/capturas/tema02/02-02_modo_tortuga.png`
>
> **Cómo obtenerla:** con una máquina en ejecución, mira la barra de estado de la ventana de la VM (esquina inferior derecha).
>
> **Debe verse:** los iconos de estado. Si aparece una **tortuga verde**, VirtualBox está usando la Plataforma del hipervisor de Windows (modo lento); si aparece el icono **V** normal, usa la virtualización directa.

Para desactivar el hipervisor de Windows sin desinstalar nada (con PowerShell como administrador, y reiniciando después):

```powershell
bcdedit /set hypervisorlaunchtype off
```

Y para volver a activarlo: `bcdedit /set hypervisorlaunchtype auto`.

> **Advertencia:** Desactivar la **Integridad de memoria** reduce la seguridad del equipo anfitrión. Hazlo solo si es necesario y valóralo. Si el equipo anfitrión es el de un aula, puede ser una decisión que corresponda al administrador del centro.

---

## 3. Requisitos de Windows 11 en una máquina virtual

### 3.1. Requisitos mínimos

Windows 11 exige más que sus predecesores. Estos son los requisitos oficiales y cómo se traducen a una máquina virtual de VirtualBox:

| Requisito | Oficial | En la máquina virtual |
|---|---|---|
| Procesador | 64 bits, 2 o más núcleos, 1 GHz | 2 procesadores virtuales como mínimo |
| Memoria RAM | 4 GB | 4 GB como mínimo; 6 u 8 GB para ir con soltura |
| Almacenamiento | 64 GB | Disco virtual de 64 GB o más |
| Firmware | **UEFI** con **Secure Boot** | Activar **EFI** y **Secure Boot** en la VM |
| **TPM** | **TPM 2.0** | Activar el **TPM 2.0** de la VM |
| Gráficos | Compatible con DirectX 12 y controlador WDDM 2.x | Los proporciona VirtualBox |
| Pantalla | Más de 9 pulgadas, 720p | Se configura en la VM |

> **Recuerda:** **UEFI**, **Secure Boot** y **TPM** son tres cosas distintas. UEFI es el firmware moderno que sustituye a la BIOS (tema 3). Secure Boot comprueba que lo que arranca está firmado. El TPM es un chip (aquí, simulado) que guarda claves y comprueba el estado del arranque. Se explican con detalle en los temas 3, 5 y 10.

> **Nota:** Si falta alguno de los requisitos, el instalador muestra el mensaje *Este equipo no puede ejecutar Windows 11*. Hay formas no oficiales de saltárselo, pero Microsoft no soporta esos equipos. En el laboratorio no hace falta: se cumplen los requisitos en la máquina virtual.

### 3.2. Comprobar la virtualización del equipo anfitrión

VirtualBox necesita que el procesador tenga activada la **virtualización por hardware** (Intel VT-x o AMD-V) en la BIOS o UEFI del equipo anfitrión. Esta consulta indica si está disponible. Hay que abrir PowerShell (`Win + X`, luego `I`):

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, VirtualizationFirmwareEnabled, NumberOfCores
```

| Campo | Descripción |
|---|---|
| `Name` | Modelo de procesador. |
| `VirtualizationFirmwareEnabled` | `True` si la virtualización está activada en el firmware. |
| `NumberOfCores` | Núcleos físicos. Debe haber al menos 4 para reservar 2 a la VM con holgura. |

> **Nota:** Si el hipervisor de Windows está activo, `VirtualizationFirmwareEnabled` puede mostrarse como `False` aunque la virtualización esté funcionando, porque ya la ha reservado. En ese caso se puede mirar `systeminfo`, que lo indica al final en *Requisitos de Hyper-V*.

También se puede comprobar en el **Administrador de tareas**.

> **Captura 02-03** · `imagenes/capturas/tema02/02-03_virtualizacion_admin_tareas.png`
>
> **Cómo obtenerla:** pulsa `Ctrl + Shift + Esc` para abrir el **Administrador de tareas**, ve a la pestaña **Rendimiento** y selecciona **CPU**.
>
> **Debe verse:** a la derecha, debajo del gráfico, el campo **Virtualización: Habilitada**, junto a núcleos y procesadores lógicos.

Si aparece *Deshabilitada*, hay que entrar en la configuración UEFI del equipo y activar *Intel Virtualization Technology* o *SVM Mode* (AMD). El nombre exacto varía según el fabricante.

---

## 4. Recursos de la máquina virtual

### 4.1. Memoria RAM y procesadores

La memoria asignada a la máquina virtual se **resta** de la del anfitrión mientras la VM está encendida. Un criterio práctico:

| Recurso | Valor recomendado | Límite razonable |
|---|---|---|
| RAM | 4 GB (mínimo del sistema), mejor 6 u 8 GB | No más de la **mitad** de la RAM del anfitrión |
| Procesadores | 2 | No más de la mitad de los núcleos del anfitrión |
| Memoria de vídeo | 128 MB | El máximo que permita VirtualBox |

> **Advertencia:** Si se asigna más RAM de la que el anfitrión puede ceder, ambos sistemas empiezan a usar el archivo de paginación y todo se vuelve lento. Con varias máquinas encendidas a la vez (por ejemplo, `SERVIDOR` y `CLIENTE` del tema 9), suma todas las asignaciones.

### 4.2. Disco: fijo o dinámico

El disco de una VM es un **archivo** `.vdi` en el anfitrión. Hay dos formas de reservarlo:

| Tipo | Funcionamiento | Ventajas | Inconvenientes |
|---|---|---|---|
| **Tamaño fijo** | Reserva todo el espacio desde el principio. | Algo más rápido y sin fragmentación del archivo. | Ocupa los 64 GB aunque dentro haya poco. Tarda en crearse. |
| **Dinámico** (asignado dinámicamente) | El archivo crece a medida que se usa, hasta el máximo. | Ocupa poco al principio. Se crea al instante. | Algo más lento; puede llenar el disco del anfitrión sin avisar. |

Para este laboratorio se usa disco **dinámico** de **64 GB o más**: Windows 11 ocupa unos 25 GB recién instalado y el resto queda para actualizaciones y prácticas.

> **Nota:** Un disco dinámico **crece pero no se encoge solo** al borrar archivos dentro de Windows. Si el archivo de disco ha engordado de más, se puede compactar con `VBoxManage modifymedium disk "ruta.vdi" --compact`, con la máquina apagada.

---

## 5. Convenciones del laboratorio

Para que todos los apuntes y tareas funcionen igual, el curso fija unos **valores comunes**:

| Elemento | Valor |
|---|---|
| Hipervisor | VirtualBox 7.x |
| Edición de Windows | Windows 11 **Pro** (o Enterprise de evaluación) |
| Nombre de la máquina base | `WIN11-PRO-01` |
| Nombres de las máquinas de red (tema 9) | `SERVIDOR` y `CLIENTE` |
| Usuario administrador de la instalación | `admin` |
| **Contraseña de todos los usuarios del laboratorio** | `abc123.` (con el punto final) |
| Red interna de las prácticas | Red interna llamada `lab` |
| Direcciones IP de las prácticas | `192.168.56.0/24` (`192.168.56.10`, `192.168.56.11`…) |
| Carpeta de las máquinas | `D:\VirtualBox VMs` (o la que se prefiera, fuera de `C:` si es posible) |

> **Importante:** La contraseña `abc123.` es **solo para el laboratorio**: es una contraseña débil a propósito, para teclearla rápido. Nunca se usa en un equipo real ni en una red real.

> **Nota:** Si Windows rechaza `abc123.` por no cumplir la **directiva de complejidad** de contraseñas, se desactiva la directiva en la VM (tema 8, apartado 9). En una instalación normal de Windows 11 no suele estar activada.

La carpeta donde VirtualBox guarda las máquinas se cambia en **Archivo > Preferencias > General > Carpeta predeterminada de máquinas**. Conviene elegir un disco con espacio de sobra.

---

## 6. Crear la máquina virtual paso a paso

Antes de empezar hay que tener la **ISO** de Windows 11 (el tema 4 explica cómo descargarla y comprobarla) y VirtualBox 7.0 o superior.

### 6.1. El asistente

1. Abre **VirtualBox** y pulsa **Nueva** (`Ctrl + N`).
2. En **Nombre**, escribe `WIN11-PRO-01`. En **Imagen ISO**, elige el archivo de Windows 11.
3. Marca **Omitir instalación desatendida** (*Skip Unattended Installation*) para ver las pantallas del instalador (tema 4). Si VirtualBox detecta Windows 11, ya selecciona **Microsoft Windows** y **Windows 11 (64-bit)**.
4. En **Hardware**, asigna **4096 MB** de memoria (mejor 6144 u 8192) y **2** procesadores.
5. En **Disco duro virtual**, elige **Crear un disco duro virtual ahora** con **64 GB** (marcando que **no** se preasigne el tamaño completo).
6. Revisa el resumen y pulsa **Finalizar**.

> **Captura 02-04** · `imagenes/capturas/tema02/02-04_vbox_nueva_vm.png`
>
> **Cómo obtenerla:** abre VirtualBox y pulsa el botón **Nueva** de la barra de herramientas (o `Ctrl + N`).
>
> **Debe verse:** el asistente *Crear máquina virtual* con el nombre, la carpeta, la imagen ISO, el tipo **Microsoft Windows** y la versión **Windows 11 (64-bit)**.

> **Captura 02-05** · `imagenes/capturas/tema02/02-05_vbox_hardware_disco.png`
>
> **Cómo obtenerla:** avanza en el asistente hasta las pantallas **Hardware** y **Disco duro virtual**.
>
> **Debe verse:** la memoria base y los procesadores en la primera, y el tamaño del disco con la casilla de **preasignar tamaño completo** desmarcada en la segunda.

### 6.2. Ajustes imprescindibles: EFI, TPM y Secure Boot

Antes de arrancar hay que revisar tres ajustes de la máquina. En VirtualBox están en **Configuración > Sistema > Placa base**. Se llega seleccionando la máquina y pulsando **Configuración** (o `Ctrl + S`).

> **Captura 02-06** · `imagenes/capturas/tema02/02-06_vbox_placa_base.png`
>
> **Cómo obtenerla:** selecciona la máquina, pulsa **Configuración**, ve a **Sistema** y abre la pestaña **Placa base**.
>
> **Debe verse:** marcada la casilla **Habilitar EFI (solo SO especiales)**, el campo **TPM** en **v2.0** y **Secure Boot** activado.

| Ajuste | Valor | Para qué |
|---|---|---|
| **Habilitar EFI** | Marcado | Arranque en modo UEFI, obligatorio en Windows 11. |
| **TPM** | **v2.0** | Chip de seguridad virtual. |
| **Secure Boot** | Marcado | Arranque seguro. |

Si la interfaz no ofrece Secure Boot, se puede configurar desde la línea de comandos con la herramienta `VBoxManage` (apartado 11). Con la máquina **apagada** y el nombre de la máquina exacto:

```powershell
cd "C:\Program Files\Oracle\VirtualBox"
.\VBoxManage.exe modifyvm "WIN11-PRO-01" --firmware efi --tpm-type 2.0
.\VBoxManage.exe modifynvram "WIN11-PRO-01" inituefivarstore
.\VBoxManage.exe modifynvram "WIN11-PRO-01" enrollmssignatures
.\VBoxManage.exe modifynvram "WIN11-PRO-01" enrollorclpk
```

| Comando o parámetro | Descripción |
|---|---|
| `modifyvm ... --firmware efi` | Cambia el firmware de la VM a UEFI. |
| `--tpm-type 2.0` | Añade un TPM virtual 2.0. |
| `modifynvram ... inituefivarstore` | Crea el almacén de variables UEFI de la VM. |
| `enrollmssignatures` | Registra las claves de Microsoft para Secure Boot. |
| `enrollorclpk` | Registra la clave de plataforma de Oracle. |

> **Nota:** Las opciones de `VBoxManage` pueden cambiar entre versiones. `VBoxManage modifyvm` sin parámetros lista las opciones de la versión instalada.

### 6.3. Ajustes recomendados

Otros ajustes que conviene dejar listos antes de instalar:

| Ajuste | Dónde | Valor | Motivo |
|---|---|---|---|
| **Memoria de vídeo** | Pantalla > Pantalla | **128 MB** | Evita pantallas cortadas y mejora la fluidez. |
| **Portapapeles compartido** | General > Avanzado | **Bidireccional** | Copiar y pegar entre anfitrión e invitado (requiere Guest Additions). |
| **Arrastrar y soltar** | General > Avanzado | **Bidireccional** | Mover archivos con el ratón. |
| **Orden de arranque** | Sistema > Placa base | **Óptica** primero, **Disco duro** segundo | La primera vez arranca desde la ISO. |
| **Adaptador de red** | Red > Adaptador 1 | **NAT** | Internet para la instalación y las actualizaciones. |

El disco de instalación debe estar en la unidad óptica virtual. Se comprueba en **Almacenamiento**.

> **Captura 02-07** · `imagenes/capturas/tema02/02-07_vbox_almacenamiento.png`
>
> **Cómo obtenerla:** en **Configuración** de la máquina, ve a **Almacenamiento**.
>
> **Debe verse:** el controlador SATA con el disco `.vdi` y la unidad óptica con la ISO de Windows 11 insertada.

Con esto, la máquina está lista para arrancar y comenzar la instalación (tema 4).

---

## 7. Modos de red de VirtualBox

La tarjeta de red de la máquina virtual se conecta al anfitrión de distintas formas. Elegir el modo adecuado decide con quién se puede comunicar la VM. Se elige en **Configuración > Red > Adaptador 1 > Conectado a**.

> **Captura 02-08** · `imagenes/capturas/tema02/02-08_vbox_red.png`
>
> **Cómo obtenerla:** en VirtualBox, selecciona la máquina, abre **Configuración > Red** y deja visible el **Adaptador 1**.
>
> **Debe verse:** la casilla **Habilitar adaptador de red** y el desplegable **Conectado a** con el modo (**NAT**).

### 7.1. Los modos

| Modo | VM a Internet | VM y anfitrión | VM con otras VM | Otros equipos a la VM |
|---|:-:|:-:|:-:|:-:|
| **NAT** | Sí | No (salvo reenvío de puertos) | No | No |
| **Red NAT** | Sí | No | Sí | No |
| **Adaptador puente** (*Bridged*) | Sí | Sí | Sí | Sí |
| **Red interna** | No | No | Sí | No |
| **Adaptador solo anfitrión** (*Host-only*) | No | Sí | Sí | No |

Cómo funciona cada uno, en pocas palabras:

| Modo | Funcionamiento |
|---|---|
| **NAT** | La VM sale a Internet **a través del anfitrión**, como detrás de un router doméstico. Cada VM tiene su propia red privada aislada (`10.0.2.0/24`, con IP `10.0.2.15`), por lo que **dos VM en NAT no se ven entre sí**. |
| **Red NAT** | Como NAT, pero todas las VM que usen la **misma red NAT** comparten una red y **sí se ven entre sí**. |
| **Adaptador puente** | La VM se conecta a la **red física real** con su propia dirección. Aparece como un equipo más para el resto de la red. |
| **Red interna** | Una red **virtual aislada**, que solo ven las VM con el mismo nombre de red. Ni el anfitrión ni Internet la ven. |
| **Solo anfitrión** | Una red entre el **anfitrión y las VM**, sin salida a Internet. Útil para acceder desde el anfitrión a un servidor de la VM. |

> **Advertencia:** Con **Adaptador puente**, la VM aparece en la **red real** del centro. Si esa red es del instituto, puede tener restricciones, o la VM puede entrar en conflicto con DHCP o con otras máquinas. En el aula, usa NAT, red interna o solo anfitrión.

### 7.2. Qué modo usar en cada tema

| Situación | Modo | Motivo |
|---|---|---|
| Instalación y actualizaciones (temas 4 y 10) | **NAT** | Necesita Internet. |
| Dos máquinas que se ven entre sí (tema 9) | **Red interna** `lab` (y, además, NAT en un segundo adaptador si necesitan Internet) | Red aislada y controlada. |
| Acceder a la VM desde el anfitrión (por ejemplo, un servidor web) | **Solo anfitrión** | El anfitrión ve la VM. |
| Acceder desde el anfitrión sin cambiar de red | **NAT con reenvío de puertos** | Apartado 7.4. |

Una máquina puede tener **hasta cuatro adaptadores**. Es habitual que `SERVIDOR` y `CLIENTE` tengan un **Adaptador 1 en NAT** (Internet) y un **Adaptador 2 en Red interna** `lab` (comunicación entre ellas).

> **Captura 02-09** · `imagenes/capturas/tema02/02-09_vbox_red_interna.png`
>
> **Cómo obtenerla:** en **Configuración > Red**, abre la pestaña **Adaptador 2**, marca **Habilitar adaptador de red**, elige **Conectado a: Red interna** y escribe `lab` en **Nombre**.
>
> **Debe verse:** el **Adaptador 2** habilitado, conectado a **Red interna** con el nombre `lab`.

### 7.3. Crear una red solo anfitrión

Para usar el modo solo anfitrión hay que **crear antes la red**. Se hace en el administrador de red de VirtualBox:

> **Captura 02-10** · `imagenes/capturas/tema02/02-10_vbox_red_solo_anfitrion.png`
>
> **Cómo obtenerla:** en VirtualBox, abre **Archivo > Herramientas > Administrador de red** (en versiones 7.0, el menú es **Archivo > Administrador de red de anfitrión**). Abre la pestaña **Redes solo anfitrión** y pulsa **Crear**.
>
> **Debe verse:** una red nueva (por ejemplo, `VirtualBox Host-Only Ethernet Adapter`) con la dirección IPv4 del anfitrión (`192.168.56.1`), la máscara `255.255.255.0` y un servidor DHCP opcional.

> **Nota:** El adaptador solo anfitrión crea un adaptador de red virtual en el **propio Windows anfitrión**, que se ve en `ncpa.cpl`. Si la IP del anfitrión (`192.168.56.1`) coincide con la que se usó en las máquinas, evita usarla en una VM.

### 7.4. Reenvío de puertos en NAT

En modo NAT, el anfitrión no puede conectarse a la VM, pero se puede **reenviar un puerto** del anfitrión a un puerto de la VM. Por ejemplo, para conectarse a un servidor SSH o a Escritorio remoto de la VM:

> **Captura 02-11** · `imagenes/capturas/tema02/02-11_vbox_reenvio_puertos.png`
>
> **Cómo obtenerla:** en **Configuración > Red > Adaptador 1**, despliega **Avanzadas** y pulsa **Reenvío de puertos**.
>
> **Debe verse:** la tabla de reglas, con **Nombre**, **Protocolo**, **IP anfitrión**, **Puerto anfitrión**, **IP invitado** y **Puerto invitado**.

| Regla | Protocolo | Puerto anfitrión | Puerto invitado |
|---|---|---|---|
| Escritorio remoto | TCP | 33890 | 3389 |
| SSH | TCP | 2222 | 22 |
| Web | TCP | 8080 | 80 |

Con la regla de Escritorio remoto, desde el anfitrión se conecta a `127.0.0.1:33890`.

> **Advertencia:** Cada puerto reenviado deja entrar tráfico en la VM desde el anfitrión (y desde la red, si la IP del anfitrión de la regla no se limita a `127.0.0.1`). Reenvía solo lo necesario y limita la IP de anfitrión a `127.0.0.1`.

---

## 8. Instantáneas y clonación

Una **instantánea** (*snapshot*) guarda el estado exacto de la máquina en un momento dado: disco y, si está encendida, también memoria. Se puede volver a ese punto en segundos.

En VirtualBox se gestionan desde el panel de la máquina, en el menú **Instantáneas** (junto al nombre de la máquina en la barra de herramientas), o con `Ctrl + T` con la máquina abierta:

| Acción | Cómo |
|---|---|
| **Tomar** una instantánea | Botón **Tomar** del panel de instantáneas, con un nombre y una descripción. |
| **Restaurar** | Clic derecho sobre la instantánea > **Restaurar instantánea**. Se pierden los cambios hechos después. |
| **Eliminar** | Clic derecho > **Eliminar instantánea**. Los cambios se fusionan con los siguientes (no se pierde nada). |
| **Ver detalles** | Clic derecho > **Mostrar detalles**. |

Buenas prácticas para el laboratorio:

- Tomar una instantánea **justo después de la instalación y las actualizaciones**, llamada, por ejemplo, `Base instalada y actualizada`.
- Tomar otra **antes de cada práctica arriesgada** (particionado, reparación del arranque, cambios de permisos).
- Tomar la instantánea con la máquina **apagada** si se puede: es más rápida, ocupa menos y es más fiable que con la máquina encendida.
- Eliminar las que ya no hacen falta: cada instantánea hace crecer el espacio usado.

> **Captura 02-12** · `imagenes/capturas/tema02/02-12_vbox_instantaneas.png`
>
> **Cómo obtenerla:** en VirtualBox, selecciona la máquina, pulsa el menú **Instantáneas** que aparece al lado del nombre en la barra y toma una con el botón **Tomar**.
>
> **Debe verse:** la lista de instantáneas con su nombre, la fecha y la marca **Estado actual** al final.

La **clonación** crea una copia independiente de la máquina. Se hace con **Máquina > Clonar** (`Ctrl + O`), con la máquina apagada. Hay dos tipos:

| Tipo | Funcionamiento | Ocupa |
|---|---|---|
| **Clon completo** | Copia entera del disco. Es independiente del original. | Lo mismo que el original |
| **Clon enlazado** | Comparte el disco del original y guarda solo las diferencias. | Poco, pero depende del original |

En el asistente hay que elegir la política de **dirección MAC**: **Generar nuevas direcciones MAC para todos los adaptadores de red**. Así el clon no entra en conflicto con el original.

> **Captura 02-13** · `imagenes/capturas/tema02/02-13_vbox_clonar.png`
>
> **Cómo obtenerla:** con la máquina apagada, pulsa `Ctrl + O` (o **Máquina > Clonar**).
>
> **Debe verse:** el asistente **Clonar máquina virtual** con el nombre del clon, la carpeta y la casilla de **política de dirección MAC**.

> **Advertencia:** Un clon de Windows conserva el **nombre del equipo** y el **identificador de seguridad (SID)** del original. Dos equipos con el mismo nombre dan problemas en una red. Para el aula, cambia el nombre del clon:
>
> ```powershell
> Rename-Computer -NewName "CLIENTE" -Restart
> ```
>
> Para un despliegue en serie, lo correcto es preparar la imagen con `sysprep /generalize /oobe /shutdown` (la herramienta está en `C:\Windows\System32\Sysprep`) antes de clonar.

---

## 9. Guest Additions

Un Windows recién instalado en una VM funciona, pero con limitaciones: la pantalla no se ajusta al tamaño de la ventana, el ratón se «captura», no se comparte el portapapeles y el rendimiento gráfico es bajo. Las **Guest Additions** son controladores y servicios que se instalan **dentro** de Windows para resolver esto.

Qué aportan:

- Resolución de pantalla que **se adapta** al tamaño de la ventana.
- **Portapapeles** compartido y arrastrar y soltar archivos.
- **Carpetas compartidas** con el anfitrión.
- Integración del puntero del ratón sin tener que capturarlo.
- Sincronización de la hora y mejor rendimiento de vídeo.

### 9.1. Instalación

1. Con Windows iniciado en la VM, abre el menú **Dispositivos** de la ventana de VirtualBox.
2. Elige **Insertar imagen de CD de las Guest Additions**.
3. Dentro de Windows, abre el **Explorador de archivos** (`Win + E`) y entra en la unidad de CD.
4. Ejecuta `VBoxWindowsAdditions.exe` y acepta el aviso del UAC.
5. Sigue el asistente con las opciones por defecto y **reinicia** la máquina cuando lo pida.

> **Captura 02-14** · `imagenes/capturas/tema02/02-14_vbox_guest_additions.png`
>
> **Cómo obtenerla:** con Windows iniciado en la VM, abre el menú **Dispositivos** de la ventana de VirtualBox y elige **Insertar imagen de CD de las Guest Additions**. Después abre el **Explorador de archivos** (`Win + E`) y entra en la unidad de CD.
>
> **Debe verse:** el contenido de la unidad de CD con `VBoxWindowsAdditions.exe`.

Después del reinicio, la resolución se adapta al tamaño de la ventana. Se puede comprobar que el controlador de vídeo es el de VirtualBox desde el **Administrador de dispositivos** (`devmgmt.msc`), en **Adaptadores de pantalla**.

> **Nota:** Si el CD no aparece en el Explorador, comprueba que la unidad óptica virtual existe en **Configuración > Almacenamiento**. Si la ISO de Windows sigue insertada, retírala antes.

> **Recuerda:** Instala las Guest Additions **después** de terminar la instalación y las actualizaciones de Windows, y toma entonces una instantánea (apartado 8). Es el momento ideal para dejar la «máquina base» del curso.

### 9.2. Portapapeles y arrastrar y soltar

Con las Guest Additions instaladas, se activan desde el menú **Dispositivos**:

| Menú | Opción | Valor |
|---|---|---|
| **Dispositivos > Portapapeles compartido** | Bidireccional | Copia y pega texto entre el anfitrión y la VM en ambos sentidos. |
| **Dispositivos > Arrastrar y soltar** | Bidireccional | Arrastra archivos entre ambos. |

> **Nota:** Para pasar **capturas de pantalla** de la VM al anfitrión, lo más cómodo es hacerlas dentro de Windows (`Win + Shift + S`, tema 6) y guardarlas en una **carpeta compartida** (apartado siguiente).

### 9.3. Carpetas compartidas con el anfitrión

Una **carpeta compartida de VirtualBox** hace visible en la VM una carpeta del anfitrión. Es la mejor forma de intercambiar archivos y de guardar las capturas del curso fuera de la VM.

1. Crea en el anfitrión una carpeta, por ejemplo `C:\CompartidoVM`.
2. En VirtualBox, abre **Configuración > Carpetas compartidas** de la máquina y pulsa **Añadir carpeta compartida**.
3. En **Ruta de la carpeta**, elige la carpeta del anfitrión.
4. Marca **Montaje automático**, y deja **Permanente** si quieres que se conserve.

> **Captura 02-15** · `imagenes/capturas/tema02/02-15_vbox_carpeta_compartida.png`
>
> **Cómo obtenerla:** en **Configuración > Carpetas compartidas**, pulsa el icono de **Añadir carpeta compartida** (carpeta con un signo +).
>
> **Debe verse:** el cuadro con **Ruta de la carpeta**, **Nombre de la carpeta**, y las casillas **Solo lectura**, **Montaje automático** y **Permanente**.

Dentro de Windows, la carpeta aparece en el Explorador como una unidad de red en **Este equipo**, o por su ruta UNC especial:

```text
\\VBoxSvr\CompartidoVM
```

> **Nota:** Si no aparece, comprueba que las Guest Additions están instaladas y que se ha reiniciado la máquina. También se puede acceder escribiendo `\\VBoxSvr\` en la barra de dirección del Explorador.

### 9.4. Teclas especiales de VirtualBox

VirtualBox reserva una **tecla anfitrión** (*Host key*), por defecto la tecla **Control derecha**. Se usa para combinaciones especiales y para **liberar el ratón** cuando una máquina lo ha capturado:

| Combinación | Acción |
|---|---|
| **Tecla anfitrión** (Ctrl derecha) | Libera el ratón y el teclado de la VM. |
| **Tecla anfitrión + Supr** | Envía `Ctrl + Alt + Supr` a la VM. Imprescindible para bloquear, cambiar de usuario o abrir el Administrador de tareas desde la pantalla de seguridad. |
| **Tecla anfitrión + F** | Pantalla completa. |
| **Tecla anfitrión + C** | Modo escalado. |
| **Tecla anfitrión + S** | Abre la configuración de la máquina. |

> **Advertencia:** `Ctrl + Alt + Supr` **no** llega a la VM si se pulsa en el teclado: lo captura el anfitrión. Usa **Tecla anfitrión + Supr**, o el menú **Entrada > Teclado > Insertar Ctrl-Alt-Supr**.

---

## 10. Exportar e importar máquinas (OVA)

VirtualBox permite **empaquetar una máquina entera** (configuración y disco) en un solo archivo `.ova`, que se puede copiar a otro equipo e importar. Es la forma de **repartir la máquina base** al alumnado, o de hacer una **copia de seguridad** de una máquina terminada.

| Acción | Cómo |
|---|---|
| **Exportar** | **Archivo > Exportar servicio virtualizado**, se elige la máquina (apagada) y la ubicación del `.ova`. |
| **Importar** | **Archivo > Importar servicio virtualizado**, se elige el `.ova` y se ajustan nombre y recursos. |

> **Captura 02-16** · `imagenes/capturas/tema02/02-16_vbox_exportar.png`
>
> **Cómo obtenerla:** con la máquina apagada, abre **Archivo > Exportar servicio virtualizado**.
>
> **Debe verse:** el asistente **Exportar máquinas virtuales** con la lista de máquinas y el formato (por ejemplo, **OVF 2.0**) y la ruta del archivo `.ova`.

Un `.ova` incluye también las instantáneas **no**: se exporta el estado actual. Pesa tanto como el disco ocupado (unos 15-25 GB para un Windows 11 recién actualizado).

> **Nota:** Al importar una `.ova` conviene marcar **Reiniciar la dirección MAC de todas las tarjetas de red**, igual que al clonar.

---

## 11. VBoxManage: VirtualBox por línea de comandos

`VBoxManage.exe` es la herramienta de línea de comandos de VirtualBox. Está en `C:\Program Files\Oracle\VirtualBox`. Permite hacer **todo lo que hace la interfaz** y por tanto automatizarlo con scripts de PowerShell.

Para no escribir la ruta completa, se puede definir un alias en la sesión:

```powershell
Set-Alias vbm "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
vbm list vms
```

Los comandos más útiles:

| Comando | Descripción |
|---|---|
| `vbm list vms` | Lista las máquinas registradas. |
| `vbm list runningvms` | Lista las que están encendidas. |
| `vbm showvminfo "WIN11-PRO-01"` | Muestra toda la configuración de la máquina. |
| `vbm startvm "WIN11-PRO-01" --type headless` | Enciende la máquina **sin ventana** (también `gui` o `separate`). |
| `vbm controlvm "WIN11-PRO-01" acpipowerbutton` | Apagado ordenado (como pulsar el botón de apagar). |
| `vbm controlvm "WIN11-PRO-01" poweroff` | Apagado brusco (como desenchufar). |
| `vbm snapshot "WIN11-PRO-01" take "Base" --description "Tras actualizar"` | Toma una instantánea. |
| `vbm snapshot "WIN11-PRO-01" list` | Lista las instantáneas. |
| `vbm snapshot "WIN11-PRO-01" restore "Base"` | Restaura una instantánea (con la máquina apagada). |
| `vbm clonevm "WIN11-PRO-01" --name "CLIENTE" --register` | Clona la máquina y la registra. |
| `vbm export "WIN11-PRO-01" -o "D:\WIN11-PRO-01.ova"` | Exporta la máquina a un `.ova`. |
| `vbm import "D:\WIN11-PRO-01.ova"` | Importa una máquina desde un `.ova`. |
| `vbm modifyvm "SERVIDOR" --nic2 intnet --intnet2 lab` | Conecta el adaptador 2 a la red interna `lab`. |

> **Captura 02-17** · `imagenes/capturas/tema02/02-17_vbm_list_vms.png`
>
> **Cómo obtenerla:** abre PowerShell, define el alias `vbm` y ejecuta `vbm list vms` y `vbm showvminfo "WIN11-PRO-01" | Select-String "Memory size|Firmware|TPM"`.
>
> **Debe verse:** la lista de máquinas con su nombre y su identificador entre llaves, y las líneas de memoria, firmware y TPM de la máquina.

> **Nota:** Los comandos con `--type headless` son la base para **encender un laboratorio entero** desde un script, sin abrir ventanas. Se verán en los temas de scripting.

> **Recuerda:** Estos comandos se ejecutan en el **anfitrión**, no dentro de Windows invitado.
