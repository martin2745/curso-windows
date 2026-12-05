# RAID, Storage Spaces y almacenamiento en red

## Índice

1. [Discos básicos y discos dinámicos](#1-discos-básicos-y-discos-dinámicos)
2. [RAID](#2-raid)
   - [Niveles más usados](#21-niveles-más-usados)
   - [RAID y copias de seguridad](#22-raid-y-copias-de-seguridad)
3. [Volúmenes dinámicos y RAID por software](#3-volúmenes-dinámicos-y-raid-por-software)
4. [Espacios de almacenamiento (Storage Spaces)](#4-espacios-de-almacenamiento-storage-spaces)
   - [Conceptos](#41-conceptos)
   - [Crear un espacio desde la interfaz](#42-crear-un-espacio-desde-la-interfaz)
   - [Crear un espacio con PowerShell](#43-crear-un-espacio-con-powershell)
5. [Sistemas de almacenamiento: DAS, NAS y SAN](#5-sistemas-de-almacenamiento-das-nas-y-san)
6. [Cuotas de disco](#6-cuotas-de-disco)
7. [Práctica en VirtualBox](#7-práctica-en-virtualbox)

---

## 1. Discos básicos y discos dinámicos

En el tema 2 se vio cómo se divide un disco en **particiones**. Windows distingue además dos tipos de disco según cómo se organiza por dentro:

| | Disco básico | Disco dinámico |
|---|---|---|
| Organización | **Particiones** (MBR o GPT). | **Volúmenes**, guardados en una base de datos del disco. |
| Es el valor por defecto | Sí. | No: hay que convertir el disco. |
| Volúmenes que abarcan varios discos | No. | Sí: distribuidos, seccionados, reflejados. |
| Reinstalar o cambiar de sistema | Sin problemas; lo entienden todos los sistemas. | Más delicado; se entiende peor fuera de Windows. |

Un disco dinámico permite que un mismo **volumen** use espacio de **varios discos**. Los tipos de volumen son:

| Volumen | Qué hace | Tolera el fallo de un disco |
|---|---|---|
| **Simple** | Usa espacio de un solo disco. Puede ampliarse con espacio libre del mismo disco. | No. |
| **Distribuido** (*spanned*) | Une espacio de varios discos en un solo volumen grande. | No: si falla un disco se pierde todo. |
| **Seccionado** (*striped*, RAID 0) | Reparte los datos por franjas entre 2 o más discos. Más velocidad. | No. |
| **Reflejado** (*mirrored*, RAID 1) | Escribe lo mismo en 2 discos. | Sí. |
| **RAID 5** | Reparte datos y paridad entre 3 o más discos. | Sí, uno. |

> **Advertencia:** En **Windows 11** la creación de volúmenes reflejados y RAID 5 con discos dinámicos puede aparecer **atenuada** según la edición; el conjunto completo es de **Windows Server**. Para tener tolerancia a fallos en un equipo cliente, la herramienta actual son los **Espacios de almacenamiento** (apartado 4). Comprueba siempre qué te ofrece tu edición.

> **Nota:** Los discos dinámicos están en desuso: Microsoft recomienda **discos básicos** más Espacios de almacenamiento. Se estudian porque aparecen en la oposición y en equipos antiguos.

---

## 2. RAID

**RAID** (*Redundant Array of Independent Disks*) combina varios discos físicos para que el sistema los vea como **uno solo**, con más velocidad, más tolerancia a fallos o ambas cosas. Puede hacerse por **hardware** (una controladora dedicada) o por **software** (lo gestiona el sistema operativo, como los volúmenes dinámicos o los Espacios de almacenamiento).

### 2.1. Niveles más usados

| Nivel | Discos mínimos | Cómo funciona | Capacidad útil | Tolera |
|---|---|---|---|---|
| **RAID 0** | 2 | Reparte los datos en franjas (*striping*). | La suma de todos los discos. | Ningún fallo. |
| **RAID 1** | 2 | Copia idéntica en cada disco (*mirroring*). | La de un solo disco. | Todos menos uno. |
| **RAID 5** | 3 | Franjas con **paridad** repartida. | N − 1 discos. | Un disco. |
| **RAID 6** | 4 | Como RAID 5 con **doble paridad**. | N − 2 discos. | Dos discos. |
| **RAID 10** (1+0) | 4 | Espejos de pares que se reparten en franjas. | La mitad. | Un disco por espejo. |

La **paridad** es un dato calculado a partir de los demás que permite reconstruir la información de un disco que falla. Calcularla cuesta algo de rendimiento en escritura, y reconstruir un disco tarda horas.

```mermaid
flowchart LR
    subgraph R0["RAID 0"]
        A0["Disco 1<br/>A1 A3"] --- B0["Disco 2<br/>A2 A4"]
    end
    subgraph R1["RAID 1"]
        A1["Disco 1<br/>A1 A2"] --- B1["Disco 2<br/>A1 A2"]
    end
    subgraph R5["RAID 5"]
        A5["Disco 1<br/>A1 B1 Pc"] --- B5["Disco 2<br/>A2 Pb B2"] --- C5["Disco 3<br/>Pa A3 B3"]
    end
```

> **Importante:** RAID 0 **no es redundante**: al contrario, duplica el riesgo, porque si falla cualquiera de los discos se pierde todo. Se usa solo donde importa la velocidad y los datos se pueden recuperar.

### 2.2. RAID y copias de seguridad

> **Advertencia:** **RAID no es una copia de seguridad.** Protege contra el fallo físico de un disco, pero no contra borrados accidentales, virus, cifrado por ransomware ni fallos de la controladora: el error se replica en todos los discos al instante. Las copias de seguridad siguen siendo imprescindibles.

---

## 3. Volúmenes dinámicos y RAID por software

Para convertir un disco a dinámico y crear un volumen se usa **Administración de discos** (`diskmgmt.msc`): clic derecho sobre el disco, **Convertir en disco dinámico**, y después clic derecho sobre el espacio sin asignar y **Nuevo volumen seccionado, distribuido o reflejado**. También se puede hacer con `diskpart`:

```powershell
diskpart
```

```text
DISKPART> list disk
DISKPART> select disk 1
DISKPART> convert dynamic
DISKPART> create volume simple size=2000 disk=1
DISKPART> format fs=ntfs label="Datos" quick
DISKPART> assign letter=E
```

| Orden de `diskpart` | Descripción |
|---|---|
| `convert dynamic` | Convierte el disco seleccionado a dinámico. |
| `create volume simple` | Crea un volumen simple (`size` en MB). |
| `create volume stripe disk=1,2` | Crea un volumen seccionado en los discos indicados. |
| `create volume raid disk=1,2,3` | Crea un volumen RAID 5. |
| `add disk=2` | Añade un segundo disco a un volumen simple para reflejarlo. |

> **Captura 03-01** · `imagenes/capturas/tema03/03-01_volumen_dinamico.png`
>
> **Cómo obtenerla:** en una VM con discos adicionales (apartado 7), convierte un disco a dinámico en `diskmgmt.msc` y crea un volumen.
>
> **Debe verse:** el disco marcado como **Dinámico** y el volumen con su color según el tipo.

> **Advertencia:** Convertir de dinámico a básico **borra** todos los volúmenes del disco. Y un disco dinámico no se puede usar en un equipo con arranque dual con Linux.

---

## 4. Espacios de almacenamiento (Storage Spaces)

### 4.1. Conceptos

Los **Espacios de almacenamiento** son la solución moderna de Windows para agrupar discos con protección, sin discos dinámicos ni controladora RAID. Se basan en tres piezas:

| Pieza | Descripción |
|---|---|
| **Grupo de almacenamiento** (*storage pool*) | Conjunto de discos físicos que se ponen en común. |
| **Espacio** (*storage space*, disco virtual) | Volumen que se crea dentro del grupo y que Windows ve como un disco más. |
| **Resistencia** | Cómo se protegen los datos del espacio. |

| Resistencia | Discos mínimos | Equivale a |
|---|---|---|
| **Simple** | 1 | RAID 0: sin protección. |
| **Reflejo bidireccional** (*Two-way mirror*) | 2 | RAID 1. |
| **Reflejo tridireccional** | 5 | Tres copias; tolera dos fallos. |
| **Paridad** (*Parity*) | 3 | RAID 5. |

Una ventaja respecto a RAID clásico es el **aprovisionamiento fino** (*thin provisioning*): se puede crear un espacio con un tamaño lógico mayor que el espacio físico disponible, y añadir discos más adelante cuando haga falta.

### 4.2. Crear un espacio desde la interfaz

1. Pulsa `Win + R`, escribe `control` y abre **Espacios de almacenamiento** (o en Configuración: **Sistema > Almacenamiento > Configuración avanzada de almacenamiento > Espacios de almacenamiento**).
2. Pulsa **Crear un grupo y un espacio de almacenamiento nuevos** y selecciona los discos.
3. Elige un **nombre**, una **letra**, el sistema de archivos (**NTFS** o **ReFS**), el **tipo de resistencia** y el **tamaño**.
4. Pulsa **Crear espacio de almacenamiento**.

> **Captura 03-02** · `imagenes/capturas/tema03/03-02_storage_spaces.png`
>
> **Cómo obtenerla:** en la ventana de **Espacios de almacenamiento**, durante la creación del espacio.
>
> **Debe verse:** los discos seleccionados, el tipo de resistencia elegido y el tamaño del espacio.

### 4.3. Crear un espacio con PowerShell

```powershell
$discos = Get-PhysicalDisk -CanPool $true
New-StoragePool -FriendlyName "Grupo1" -StorageSubSystemFriendlyName "Windows Storage*" -PhysicalDisks $discos
New-VirtualDisk -StoragePoolFriendlyName "Grupo1" -FriendlyName "Datos" -ResiliencySettingName Mirror -Size 20GB
Get-VirtualDisk -FriendlyName "Datos" | Get-Disk | Initialize-Disk -PartitionStyle GPT -PassThru |
    New-Partition -DriveLetter E -UseMaximumSize | Format-Volume -FileSystem NTFS -NewFileSystemLabel "Datos"
```

| Cmdlet | Descripción |
|---|---|
| `Get-PhysicalDisk -CanPool $true` | Lista los discos libres que se pueden agrupar. |
| `New-StoragePool` | Crea el grupo con los discos indicados. |
| `New-VirtualDisk` | Crea el espacio con la resistencia (`Simple`, `Mirror` o `Parity`) y el tamaño. |
| `Initialize-Disk`, `New-Partition`, `Format-Volume` | Inicializan el espacio y le dan una letra y un sistema de archivos. |
| `Get-StoragePool`, `Get-VirtualDisk` | Muestran el estado de los grupos y los espacios. |

> **Nota:** Para ver cómo reacciona el sistema a un fallo, puedes **quitar un disco virtual** de la VM con la máquina apagada. `Get-VirtualDisk` mostrará el espacio como **Degradado** (*Degraded*), pero el volumen sigue disponible.

---

## 5. Sistemas de almacenamiento: DAS, NAS y SAN

Más allá del disco del propio equipo, hay tres formas de conectar el almacenamiento:

| Sistema | Significado | Cómo se conecta | Qué ofrece | Ejemplo |
|---|---|---|---|---|
| **DAS** | *Direct Attached Storage* | Directamente al equipo (SATA, USB, SAS). | **Bloques**: el equipo lo ve como un disco local. | Un disco USB; el disco interno. |
| **NAS** | *Network Attached Storage* | Por la **red** (Ethernet). | **Archivos**: carpetas compartidas por SMB o NFS. | Un servidor de ficheros; una caja NAS doméstica. |
| **SAN** | *Storage Area Network* | Red **dedicada** de alta velocidad (Fibre Channel o iSCSI). | **Bloques** a varios servidores. | Cabinas de discos de un centro de datos. |

La diferencia clave es **bloques frente a archivos**: con DAS y SAN, el equipo recibe un disco crudo y pone él su sistema de archivos; con NAS, el servidor entrega ya las carpetas con sus permisos. Compartir una carpeta de Windows con otros equipos convierte ese equipo en un pequeño NAS.

---

## 6. Cuotas de disco

Una **cuota** limita el espacio que cada usuario puede ocupar en un **volumen NTFS**. Windows calcula el espacio de cada usuario sumando los archivos de los que es **propietario**, y puede avisar o bloquear cuando se supera el límite.

1. Abre **Este equipo**, clic derecho sobre la unidad y **Propiedades**.
2. En la pestaña **Cuota**, pulsa **Mostrar configuración de cuota**.
3. Marca **Habilitar la administración de cuota** y **Denegar espacio en disco a usuarios que excedan el límite**.
4. Elige el límite y el **nivel de advertencia** predeterminados (por ejemplo, 100 MB y 80 MB), y pulsa **Aplicar**.
5. En **Entradas de cuota** se pueden fijar límites distintos por usuario.

> **Captura 03-03** · `imagenes/capturas/tema03/03-03_cuotas.png`
>
> **Cómo obtenerla:** Propiedades de una unidad NTFS adicional > **Cuota** > **Mostrar configuración de cuota**.
>
> **Debe verse:** la casilla de administración marcada y el límite y el nivel de advertencia.

Desde la consola, con `fsutil` (como administrador):

```powershell
fsutil quota track D:
fsutil quota enforce D:
fsutil quota modify D: 83886080 104857600 EQUIPO\alumno
fsutil quota query D:
```

| Orden | Descripción |
|---|---|
| `quota track D:` | Activa el seguimiento del uso de cada usuario. |
| `quota enforce D:` | Hace que el límite se **aplique** (deniega el espacio). |
| `quota modify D: umbral límite usuario` | Fija el nivel de advertencia y el límite, **en bytes**, para un usuario. |
| `quota query D:` | Muestra el uso y los límites de cada usuario. |
| `quota disable D:` | Desactiva el seguimiento y la aplicación. |

> **Nota:** El administrador no está sujeto a cuota, y la cuota no se puede activar en la unidad del sistema sin cuidado. Es una función de **volumen**: no limita carpetas concretas. Para eso están las cuotas del **Administrador de recursos del servidor de archivos** (FSRM), disponibles en Windows Server.

---

## 7. Práctica en VirtualBox

Para practicar RAID y Espacios de almacenamiento hacen falta **varios discos vacíos**. En VirtualBox:

1. **Apaga** la máquina virtual.
2. En **Configuración > Almacenamiento**, pulsa **Añade disco duro** en el controlador SATA y elige **Crear**. Crea 3 discos de 5 GB (VDI, tamaño dinámico).
3. Arranca la máquina. En **Administración de discos** aparecerán **Disco 1, 2 y 3** sin inicializar.

También se puede hacer desde la consola del anfitrión:

```powershell
VBoxManage createmedium disk --filename "C:\VMs\disco1.vdi" --size 5120
VBoxManage storageattach "WIN11-PRO-01" --storagectl "SATA" --port 1 --device 0 --type hdd --medium "C:\VMs\disco1.vdi"
```

> **Captura 03-04** · `imagenes/capturas/tema03/03-04_discos_adicionales.png`
>
> **Cómo obtenerla:** `diskmgmt.msc` con los discos nuevos presentes.
>
> **Debe verse:** los discos 1, 2 y 3 como **No inicializado** y **No asignado**.

> **Recuerda:** Antes de practicar, toma una **instantánea** de la máquina (desde VirtualBox, pestaña **Instantáneas > Tomar**), porque estas prácticas destruyen y rehacen volúmenes.
