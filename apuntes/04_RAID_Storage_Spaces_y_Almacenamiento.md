# RAID, Storage Spaces y almacenamiento en red

## Índice

1. [Discos básicos y discos dinámicos](#1-discos-básicos-y-discos-dinámicos)
2. [RAID](#2-raid)
   - [Niveles más usados](#21-niveles-más-usados)
   - [Niveles combinados y menos habituales](#22-niveles-combinados-y-menos-habituales)
   - [RAID y copias de seguridad](#23-raid-y-copias-de-seguridad)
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

Antes de comparar los dos tipos de disco conviene tener claros cuatro términos que se confunden con facilidad. En el tema 3 se explicó cómo se divide un disco; aquí se repasa con un ejemplo.

**Disco.** Es el dispositivo **físico** que guarda los datos: un disco duro, un SSD o un disco USB. Windows los numera (*Disco 0*, *Disco 1*...) y los ve como una superficie vacía de cierto tamaño. Un disco recién comprado no se puede usar todavía: hay que dividirlo y darle formato.

**Partición.** Es un **trozo** de un disco, reservado de antemano. Cada partición ocupa una zona continua de **un solo disco** y su tamaño se fija al crearla. Un disco puede tener una partición (`D:` ocupa todo) o varias (EFI, `C:`, recuperación). La lista de particiones se guarda en la tabla de particiones del disco (MBR o GPT).

**Volumen.** Es una zona de almacenamiento **con sistema de archivos** (por ejemplo NTFS), con una letra como `C:` o `D:`, donde se guardan los archivos. Es lo que el usuario ve en el Explorador. En un disco básico, un volumen es **una partición ya formateada**. En un disco dinámico, un volumen puede ser mayor que cualquier disco, porque puede reunir espacio de **varios discos**.

**Disco básico y disco dinámico.** Son las dos maneras que tiene Windows de organizar por dentro un disco físico:

- Un disco **básico** usa **particiones**, la forma tradicional. Cada partición vive dentro de un único disco. Es el modo por defecto, el que usa todo el mundo y el que entienden todos los sistemas operativos.
- Un disco **dinámico** guarda en el propio disco una pequeña **base de datos** que describe sus volúmenes. Así puede crear volúmenes que ocupen espacio de varios discos, unidos, repartidos o copiados, es decir, un **RAID por software**. A cambio solo lo gestiona bien Windows.

Una comparación: un disco es un solar. Un disco básico lo divide en parcelas con vallas (las particiones), cada una dentro del mismo solar. Un disco dinámico permite además construir una casa (el volumen) con terreno de varios solares, o duplicar una casa en otro solar por si se hunde el primero.

```mermaid
flowchart TB
    subgraph B["Disco básico"]
        direction LR
        D1["Disco 0 (físico)"] --> P1["Partición 1"]
        D1 --> P2["Partición 2"]
        P1 --> V1["Volumen C:"]
        P2 --> V2["Volumen D:"]
    end
    subgraph D["Disco dinámico"]
        direction LR
        DA["Disco 1"] --> VX["Volumen E:<br/>reúne espacio de los dos discos"]
        DB["Disco 2"] --> VX
    end
```

> **Recuerda:** En un disco básico volumen y partición son casi lo mismo, porque cada volumen es una partición formateada. La diferencia aparece en los discos dinámicos: allí un volumen ya no tiene que ser un trozo de un único disco.

La tabla resume las diferencias:

| | Disco básico | Disco dinámico |
|---|---|---|
| Organización | **Particiones** (MBR o GPT). | **Volúmenes**, guardados en una base de datos del disco. |
| Es el valor por defecto | Sí. | No: hay que convertir el disco. |
| Volúmenes que abarcan varios discos | No. | Sí: distribuidos, seccionados, reflejados. |
| Reinstalar o cambiar de sistema | Sin problemas; lo entienden todos los sistemas. | Más delicado; se entiende peor fuera de Windows. |

Un disco dinámico permite que un mismo **volumen** use espacio de **varios discos**. Los tipos de volumen son:

| Volumen | Qué hace | Tolera el fallo de un disco | Notas |
|---|---|---|---|
| **Simple** | Usa espacio de un solo disco. Puede ampliarse con espacio libre del mismo disco. | No. | Un único segmento de un disco. |
| **Distribuido** (*spanned*) | Une espacio de varios discos en un solo volumen grande. | No: si falla un disco se pierde todo. | De 2 a 32 discos; los datos se guardan **de forma secuencial**. |
| **Seccionado** (*striped*, RAID 0) | Reparte los datos por franjas entre 2 o más discos. Más velocidad. | No. | Bloques de **64 KB**, de 2 a 32 discos. No sirve para el sistema operativo y no es ampliable. |
| **Reflejado** (*mirrored*, RAID 1) | Escribe lo mismo en 2 discos. | Sí. | Puede contener la partición del **sistema operativo**. No es ampliable. |
| **RAID 5** | Reparte datos y paridad entre 3 o más discos. | Sí, uno. | De 3 a 32 discos; solo en **Windows Server**. No sirve para el sistema operativo y no es ampliable. |

> **Advertencia:** En **Windows 11** la creación de volúmenes reflejados y RAID 5 con discos dinámicos puede aparecer **atenuada** según la edición; el conjunto completo es de **Windows Server**. Para tener tolerancia a fallos en un equipo cliente, la herramienta actual son los **Espacios de almacenamiento** (apartado 4). Comprueba siempre qué te ofrece tu edición.

> **Nota:** Los discos dinámicos están en desuso: Microsoft recomienda **discos básicos** más Espacios de almacenamiento. 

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

![RAID 0: los datos se reparten en franjas entre los discos](../imagenes/recursos/raid/raid0.png)

*RAID 0: los datos se reparten en franjas entre los discos.*

![RAID 1: cada disco guarda una copia idéntica](../imagenes/recursos/raid/raid1.png)

*RAID 1: cada disco guarda una copia idéntica.*

![RAID 5: datos y paridad (Ap, Bp, Cp) repartidos entre 3 discos](../imagenes/recursos/raid/raid5.png)

*RAID 5: datos y paridad (Ap, Bp, Cp) repartidos entre 3 discos.*

![RAID 6: dos bloques de paridad por franja, en 4 discos](../imagenes/recursos/raid/raid6.png)

*RAID 6: dos bloques de paridad por franja, en 4 discos.*

La **sobrecarga** es la parte del espacio que se dedica a la redundancia:

| Nivel | Sobrecarga |
|---|---|
| **RAID 1** | 50 %: solo se aprovecha la mitad. La lectura mejora porque puede hacerse desde varios discos, y la escritura se mantiene. |
| **RAID 5** | 33 % con 3 discos y 25 % con 4 discos (un disco de cada N se dedica a paridad). |
| **RAID 6** | N − 2: dos discos se reservan para la paridad. Escribe más despacio que RAID 5. |

> **Importante:** RAID 0 **no es redundante**: al contrario, duplica el riesgo, porque si falla cualquiera de los discos se pierde todo. Se usa solo donde importa la velocidad y los datos se pueden recuperar.

### 2.2. Niveles combinados y menos habituales

Además de los niveles básicos, existen variantes que combinan varios de ellos:

| Nivel | Discos mínimos | Cómo funciona | Tolera |
|---|---|---|---|
| **RAID 5E** | 4 | RAID 5 con un **espacio de reserva distribuido** entre los discos (un disco de reserva repartido, el bloque azul del esquema). No mejora el rendimiento, pero **acorta la reconstrucción**. La letra *E* viene de *Enhanced*. | Un disco. |
| **RAID 5 con *hot spare*** | 4 | Alternativa parecida: un disco de reserva **agrupado**, activo (*hot spare*) o en espera (*standby*), que entra en acción cuando falla otro. | Un disco. |
| **RAID 6E** | — | Variante de RAID 6 con un tercer bloque de paridad. | Tres discos. |
| **RAID 0+1** (01) | 4 | Primero se hace **RAID 0** (franjas) y después se **espejan** esos grupos con RAID 1. | Uno o varios discos del **mismo** grupo, mientras el otro siga completo. |
| **RAID 1+0** (10) | 4 | Primero se **espejan** parejas de discos y después se reparten en franjas (RAID 0). | Un disco en **cada** espejo. |
| **RAID 50** | 6 | Nivel principal RAID 0 sobre subniveles RAID 5: reparte datos y paridad. | Un disco por cada subnivel RAID 5. |

![RAID 5E: espacio de reserva distribuido](../imagenes/recursos/raid/raid5e.png)

*RAID 5E: espacio de reserva distribuido entre los cuatro discos.*

![RAID 0+1](../imagenes/recursos/raid/raid01.png)

*RAID 0+1: dos grupos RAID 0 espejados entre sí.*

![RAID 1+0](../imagenes/recursos/raid/raid10.png)

*RAID 1+0 (RAID 10): parejas espejadas repartidas en franjas.*

![RAID 50](../imagenes/recursos/raid/raid50.png)

*RAID 50: franjas (RAID 0) sobre dos grupos RAID 5.*

> **Importante:** **RAID 10** es más robusto que **RAID 0+1**: tolera un fallo en cada espejo, mientras que RAID 0+1 se pierde por completo si falla al menos un disco en cada uno de los dos grupos RAID 0.

Existen además niveles **poco frecuentes** que se estudian por cultura general:

| Nivel | Idea |
|---|---|
| **RAID 2** | Reparte los datos a nivel de bit con códigos de corrección de errores en discos dedicados. |
| **RAID 3** | Franjas a nivel de byte con un **disco de paridad dedicado**. |
| **RAID 4** | Franjas a nivel de bloque con un **disco de paridad dedicado** (el cuello de botella de RAID 5 desaparece al repartir la paridad). |
| **RAID 100** y **101** | **RAID 100** es un RAID 0 sobre varios RAID 10. **RAID 101** es otra combinación en varios niveles. Ambos se usan en sistemas muy grandes. |

![RAID 2](../imagenes/recursos/raid/raid2.png)

*RAID 2.*

![RAID 3](../imagenes/recursos/raid/raid3.png)

*RAID 3: disco de paridad dedicado.*

![RAID 4](../imagenes/recursos/raid/raid4.png)

*RAID 4: paridad por bloques en un disco dedicado.*

![RAID 100](../imagenes/recursos/raid/raid100.png)

*RAID 100: RAID 0 sobre varios RAID 10.*

Para calcular la capacidad útil y la tolerancia a fallos de cada nivel existen calculadoras en línea, como las de [ICC](https://www.icc-usa.com/raid-calculator) y [RAID Calculator](https://www.raid-calculator.com/default.aspx).

> **Nota:** Los diagramas de RAID proceden de un artículo de **profesionalreview.com** y se incluyen con fines didácticos.

### 2.3. RAID y copias de seguridad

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

Los tipos de resistencia equivalen a RAID así: **Simple** funciona como RAID 0 (máxima capacidad y velocidad, **sin tolerancia a fallos**); **Reflejo** como RAID 1 (con un número impar de discos, como RAID 1E), con **dos copias** (50 % de eficiencia) o **tres copias** (33 %, tolera dos fallos simultáneos); y **Paridad** como RAID 5 (paridad simple, tolera un fallo) o RAID 6 (**paridad doble**, tolera dos fallos).

> **Nota:** El mínimo de discos de cada resistencia depende de la versión de Windows. La tabla anterior recoge los valores habituales; la paridad doble y el reflejo de tres copias necesitan más discos que sus equivalentes RAID teóricos.

Al crear el espacio también se elige el **tipo de aprovisionamiento**:

| Aprovisionamiento | Descripción |
|---|---|
| **Fino** (*thin*) | El espacio del disco virtual **crece según se necesita**, hasta el límite definido. Aprovecha mejor el grupo, porque no reserva capacidad innecesaria, y permite crear un espacio con un tamaño lógico **mayor que el espacio físico disponible** y añadir discos más adelante. |
| **Fijo** (*fixed*) | El espacio total se **reserva por completo** desde el principio, se use o no. Da mejor rendimiento en algunos casos y garantiza que el espacio siempre estará disponible para ese volumen. |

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

Las características de cada uno:

| | **DAS** | **NAS** | **SAN** |
|---|---|---|---|
| **Conexión** | Directa al servidor. | A través de una red (Ethernet). | A través de una red dedicada. |
| **Protocolos** | SCSI, SAS, SATA, Fibre Channel. | CIFS (SMB), NFS, FTP, TFTP. | Fibre Channel o iSCSI. |
| **Escalabilidad** | Limitada. | Moderada. | Alta. |
| **Rendimiento** | Alto. | Variable. | Muy alto. |
| **Uso típico** | Ordenadores personales y servidores individuales. | Pequeñas empresas y almacenamiento compartido de archivos. | Centros de datos y servidores que necesitan muchos discos. |

- **DAS:** se conecta al servidor mediante un **HBA** (*Host Bus Adapter*, como una tarjeta SCSI) o, en un ordenador de sobremesa, directamente a la placa base con un cable SATA o por USB. Se configura desde la BIOS/UEFI o con el software de la controladora.
- **NAS:** puede integrar varios discos para aumentar la capacidad y suele usar **RAID** para ganar seguridad y rendimiento. Se configura asignándole una **IP** y los permisos de acceso mediante una interfaz web.
- **SAN:** a diferencia del DAS, el almacenamiento **no es local sino remoto**. Requiere hardware específico, como HBA de Fibre Channel y *switches* especializados, y se configura mediante **zonificación** en los *switches* o, en el caso de iSCSI, con **targets** (el almacenamiento que se ofrece) e **initiators** (el servidor que lo usa).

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

Otras características de las cuotas NTFS:

- Se aplican a **todo el volumen**, no a carpetas ni a usuarios concretos por separado, y el uso se calcula según el **propietario** de cada archivo.
- Windows **recalcula** el uso de cada usuario aproximadamente **una vez por hora**.
- Con la **compresión NTFS** se cuenta el tamaño **original** del archivo, antes de comprimir.
- Sirven para **monitorizar** el uso, para **registrar eventos** en el Visor de eventos cuando un usuario se acerca o supera el límite, y para **impedir** que quien lo supera guarde más archivos.
- **No son compatibles con ReFS.**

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
