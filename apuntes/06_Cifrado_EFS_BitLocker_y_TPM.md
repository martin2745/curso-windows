# Cifrado: EFS, BitLocker y TPM

## Índice

1. [Por qué cifrar](#1-por-qué-cifrar)
2. [TPM](#2-tpm)
3. [EFS: cifrado de archivos y carpetas](#3-efs-cifrado-de-archivos-y-carpetas)
   - [Cifrar desde el Explorador](#31-cifrar-desde-el-explorador)
   - [Cifrar con `cipher`](#32-cifrar-con-cipher)
   - [Copia de seguridad del certificado](#33-copia-de-seguridad-del-certificado)
4. [BitLocker: cifrado de volúmenes](#4-bitlocker-cifrado-de-volúmenes)
   - [Cifrar una unidad de datos](#41-cifrar-una-unidad-de-datos)
   - [BitLocker con PowerShell y `manage-bde`](#42-bitlocker-con-powershell-y-manage-bde)
   - [Clave de recuperación](#43-clave-de-recuperación)
5. [EFS frente a BitLocker](#5-efs-frente-a-bitlocker)

---

## 1. Por qué cifrar

Los permisos NTFS (tema 5) protegen los datos mientras **Windows está en marcha**. Pero quien tenga acceso físico al disco puede sacarlo, conectarlo a otro equipo y leerlo sin pasar por ningún permiso. El **cifrado** protege contra eso: sin la clave, los datos son ilegibles.

Windows ofrece dos mecanismos que se complementan:

| Mecanismo | Qué cifra | A quién protege |
|---|---|---|
| **EFS** (*Encrypting File System*) | Archivos y carpetas concretos. | De **otros usuarios** del mismo equipo y de quien lea el disco. |
| **BitLocker** | Un **volumen completo**. | De quien robe o conecte el disco o el equipo. |

> **Importante:** El cifrado **no sustituye a las copias de seguridad**. Si se pierde la clave, los datos se pierden para siempre. Guardar la clave de recuperación o el certificado es parte del trabajo.

---

## 2. TPM

El **TPM** (*Trusted Platform Module*) es un chip de seguridad de la placa base, o una función del procesador, que guarda **claves criptográficas** de forma que no puedan extraerse, y comprueba que el arranque no ha sido alterado. Windows 11 exige **TPM 2.0**.

| Función | Descripción |
|---|---|
| **Almacén de claves** | Guarda la clave de BitLocker; solo la entrega si el equipo arranca sin cambios. |
| **Medición del arranque** | Registra el estado del firmware y del gestor de arranque; si algo cambia, no libera la clave. |
| **Protección frente a fuerza bruta** | Bloquea los intentos repetidos de adivinar un PIN. |

```powershell
Get-Tpm
```

| Campo | Qué indica |
|---|---|
| `TpmPresent` | Hay un TPM. |
| `TpmReady` | Está inicializado y listo. |
| `ManufacturerVersion` | Versión del chip del fabricante. |

También se ve en `tpm.msc` (consola **Administración de TPM**), que indica **Versión de especificación: 2.0**.

> **Captura 06-01** · `imagenes/capturas/tema06/06-01_tpm.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `tpm.msc` y pulsa Intro.
>
> **Debe verse:** **El TPM está listo para su uso** y la versión de especificación 2.0.

> **Nota:** En VirtualBox el TPM 2.0 es virtual. Funciona igual para el sistema, aunque no protege de nada real.

---

## 3. EFS: cifrado de archivos y carpetas

**EFS** cifra archivos y carpetas en volúmenes **NTFS**. Está disponible en las ediciones **Pro, Enterprise y Education** (no en Home). El cifrado está ligado a la **cuenta de usuario**: Windows genera un certificado con una clave pública y una privada, y solo ese usuario puede abrir los archivos. Es transparente: el usuario trabaja con ellos sin notar nada.

### 3.1. Cifrar desde el Explorador

1. Clic derecho sobre el archivo o carpeta y **Propiedades**.
2. En la pestaña **General**, pulsa **Opciones avanzadas**.
3. Marca **Cifrar contenido para proteger datos** y acepta.

> **Captura 06-02** · `imagenes/capturas/tema06/06-02_efs_opciones_avanzadas.png`
>
> **Cómo obtenerla:** crea un archivo `Datos_Acceso.txt` en tu carpeta de usuario y abre sus **Propiedades > Opciones avanzadas**.
>
> **Debe verse:** la casilla **Cifrar contenido para proteger datos** marcada.

El nombre del archivo cifrado se muestra en **verde** en el Explorador. Si otro usuario intenta abrirlo, recibe **Acceso denegado** aunque tenga permisos NTFS.

> **Advertencia:** Si se **copia** un archivo cifrado a un volumen FAT32 o exFAT, o se envía por correo, **pierde el cifrado** (o no se copia). Y un archivo cifrado con EFS no se puede comprimir con la compresión NTFS.

### 3.2. Cifrar con `cipher`

```powershell
cipher /e /s:C:\Datos\Privado
cipher /d C:\Datos\Privado\secreto.txt
cipher C:\Datos\Privado
```

| Opción | Descripción |
|---|---|
| `/e` | Cifra los archivos y carpetas indicados. |
| `/d` | Descifra. |
| `/s:carpeta` | Aplica la orden a la carpeta y a todas sus subcarpetas. |
| `/x archivo` | Exporta el certificado y la clave de EFS (copia de seguridad). |
| `/r:nombre` | Crea un certificado de agente de recuperación. |

Sin opciones, `cipher` muestra el estado de cada archivo: `E` si está cifrado y `U` si no lo está.

### 3.3. Copia de seguridad del certificado

La clave de EFS vive en el perfil del usuario. Si se **reinstala Windows**, se borra la cuenta o se restablece su contraseña sin conservar el perfil, los archivos cifrados **no se pueden recuperar**. Por eso, la primera vez que se cifra, Windows ofrece **Hacer copia de seguridad ahora**, que exporta el certificado a un fichero `.pfx` protegido con contraseña.

```powershell
cipher /x C:\Copias\efs_alumno
```

> **Importante:** Guarda el `.pfx` **fuera del equipo** (un USB guardado en lugar seguro). Quien tenga el fichero y la contraseña puede abrir tus archivos cifrados.

---

## 4. BitLocker: cifrado de volúmenes

**BitLocker** cifra un volumen entero con **AES** (por defecto, XTS-AES de 128 bits). Si se roba el disco, todo su contenido es ilegible. Está disponible en **Pro, Enterprise y Education**; Home incluye una versión reducida llamada **Cifrado de dispositivo**.

| Tipo de unidad | Cómo se desbloquea |
|---|---|
| **Unidad del sistema** (`C:`) | Con el **TPM** (sin intervención del usuario), o TPM más **PIN**. Sin TPM requiere una directiva de grupo y una llave USB. |
| **Unidad de datos fija** | Con **contraseña**, tarjeta inteligente o desbloqueo automático al iniciar sesión. |
| **Unidad extraíble** (**BitLocker To Go**) | Con contraseña. Se puede abrir en otros equipos Windows. |

> **Nota:** En instalaciones recientes de Windows 11 con cuenta Microsoft y hardware compatible, el cifrado de la unidad del sistema se **activa automáticamente**, y la clave de recuperación se guarda en la cuenta Microsoft. Conviene comprobarlo con `manage-bde -status`.

### 4.1. Cifrar una unidad de datos

Para practicar sin tocar el sistema se usa un **disco adicional** (tema 3, apartado 7).

1. Abre el **Panel de control > Sistema y seguridad > Cifrado de unidad BitLocker** (o clic derecho sobre la unidad y **Activar BitLocker**).
2. Elige **Usar una contraseña para desbloquear la unidad**. BitLocker exige **al menos 8 caracteres**, así que la contraseña habitual del curso (`abc123.`, 7 caracteres) no vale: usa una variante y anótala.
3. Elige cómo guardar la **clave de recuperación** (archivo, impresión o cuenta Microsoft). **Guárdala en un lugar distinto de la propia unidad.**
4. Elige cifrar **solo el espacio en uso** (más rápido, adecuado para unidades nuevas) o **toda la unidad**.
5. Elige el **modo de cifrado**: **Modo de cifrado nuevo** para unidades fijas.
6. Pulsa **Iniciar cifrado**.

> **Captura 06-03** · `imagenes/capturas/tema06/06-03_bitlocker_asistente.png`
>
> **Cómo obtenerla:** clic derecho sobre el disco adicional y **Activar BitLocker**.
>
> **Debe verse:** el asistente con la opción de contraseña o la pantalla de la clave de recuperación.

> **Captura 06-04** · `imagenes/capturas/tema06/06-04_bitlocker_cifrada.png`
>
> **Cómo obtenerla:** abre **Este equipo** con la unidad ya cifrada.
>
> **Debe verse:** el icono de la unidad con un **candado**, y desbloqueada al introducir la contraseña.

### 4.2. BitLocker con PowerShell y `manage-bde`

```powershell
$clave = ConvertTo-SecureString "abc123.abc" -AsPlainText -Force
Enable-BitLocker -MountPoint "E:" -EncryptionMethod XtsAes128 -UsedSpaceOnly -PasswordProtector -Password $clave
Get-BitLockerVolume
Lock-BitLocker -MountPoint "E:"
Unlock-BitLocker -MountPoint "E:" -Password $clave
```

| Cmdlet | Descripción |
|---|---|
| `Enable-BitLocker` | Activa BitLocker en el volumen con el protector indicado. |
| `Get-BitLockerVolume` | Muestra el estado: porcentaje cifrado, método y protectores. |
| `Lock-BitLocker` | Bloquea la unidad (hay que desbloquearla para usarla). |
| `Unlock-BitLocker` | La desbloquea con la contraseña o la clave de recuperación. |
| `Disable-BitLocker` | Descifra el volumen y desactiva BitLocker. |

La herramienta clásica de consola es `manage-bde`:

```powershell
manage-bde -status E:
manage-bde -protectors -get E:
manage-bde -off E:
```

> **Advertencia:** Una contraseña escrita en un script queda en texto claro en el historial y en el propio archivo. Es válido para practicar, pero en producción se pide con `Read-Host -AsSecureString`.

### 4.3. Clave de recuperación

La **clave de recuperación** son **48 dígitos** que desbloquean la unidad si se olvida la contraseña, cambia el hardware o el TPM detecta una modificación del arranque. Sin ella, y sin la contraseña, los datos **no se recuperan**.

```powershell
Add-BitLockerKeyProtector -MountPoint "E:" -RecoveryPasswordProtector
(Get-BitLockerVolume -MountPoint "E:").KeyProtector
```

`Add-BitLockerKeyProtector` crea una clave de recuperación nueva. La segunda orden la muestra junto con el resto de protectores.

> **Importante:** Guarda la clave **fuera** del equipo cifrado. Una unidad cifrada cuya única copia de la clave está dentro de ella es una unidad perdida.

---

## 5. EFS frente a BitLocker

| | EFS | BitLocker |
|---|---|---|
| **Qué cifra** | Archivos y carpetas. | Volumen completo. |
| **Ligado a** | La cuenta de usuario. | El volumen y el equipo (TPM). |
| **Protege de** | Otros usuarios y de acceso al disco. | Robo del disco o del equipo. |
| **Con el equipo en marcha y la sesión abierta** | El usuario ve sus archivos. | Todo el volumen está descifrado y accesible según permisos NTFS. |
| **Ediciones** | Pro, Enterprise, Education. | Pro, Enterprise, Education (Home: cifrado de dispositivo). |
| **Si se pierde la clave** | Certificado `.pfx`. | Clave de recuperación de 48 dígitos. |

> **Recuerda:** Se pueden usar **juntos**: BitLocker protege el disco entero frente al robo, y EFS protege archivos concretos de otros usuarios del mismo equipo.
