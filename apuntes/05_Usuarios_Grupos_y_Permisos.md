# Usuarios, grupos y permisos

## Índice

1. [Cómo funciona la seguridad de Windows](#1-cómo-funciona-la-seguridad-de-windows)
   - [Autenticación y autorización](#11-autenticación-y-autorización)
   - [Identificadores de seguridad (SID)](#12-identificadores-de-seguridad-sid)
   - [Qué ocurre al iniciar sesión: el token de acceso](#13-qué-ocurre-al-iniciar-sesión-el-token-de-acceso)
   - [Qué ocurre al abrir un archivo: el descriptor de seguridad](#14-qué-ocurre-al-abrir-un-archivo-el-descriptor-de-seguridad)
2. [Cuentas de usuario](#2-cuentas-de-usuario)
   - [Tipos de cuenta según su origen](#21-tipos-de-cuenta-según-su-origen)
   - [Administrador y estándar](#22-administrador-y-estándar)
   - [Cómo se escribe el nombre de una cuenta](#23-cómo-se-escribe-el-nombre-de-una-cuenta)
   - [Cuentas integradas](#24-cuentas-integradas)
   - [Identidades especiales y cuentas de servicio](#25-identidades-especiales-y-cuentas-de-servicio)
3. [Grupos locales](#3-grupos-locales)
4. [Herramientas gráficas](#4-herramientas-gráficas)
   - [Qué herramienta hay en cada edición](#41-qué-herramienta-hay-en-cada-edición)
   - [Configuración > Cuentas](#42-configuración--cuentas)
   - [netplwiz](#43-netplwiz)
   - [Usuarios y grupos locales (lusrmgr.msc)](#44-usuarios-y-grupos-locales-lusrmgrmsc)
5. [Línea de comandos](#5-línea-de-comandos)
   - [net user](#51-net-user)
   - [net localgroup](#52-net-localgroup)
   - [Cmdlets de PowerShell](#53-cmdlets-de-powershell)
   - [Equivalencias entre herramientas y con Linux](#54-equivalencias-entre-herramientas-y-con-linux)
   - [Crear usuarios en lote desde un CSV](#55-crear-usuarios-en-lote-desde-un-csv)
6. [Perfiles de usuario](#6-perfiles-de-usuario)
7. [Control de cuentas de usuario (UAC)](#7-control-de-cuentas-de-usuario-uac)
   - [Cómo funciona](#71-cómo-funciona)
   - [Niveles de aviso](#72-niveles-de-aviso)
   - [Niveles de integridad](#73-niveles-de-integridad)
   - [Ejecutar como otro usuario o como administrador](#74-ejecutar-como-otro-usuario-o-como-administrador)
8. [Sesiones y métodos de inicio de sesión](#8-sesiones-y-métodos-de-inicio-de-sesión)
   - [Cambiar de usuario, bloquear y cerrar sesión](#81-cambiar-de-usuario-bloquear-y-cerrar-sesión)
   - [Ver y cerrar sesiones por consola](#82-ver-y-cerrar-sesiones-por-consola)
   - [Windows Hello y PIN](#83-windows-hello-y-pin)
9. [Directivas de cuenta y contraseñas](#9-directivas-de-cuenta-y-contraseñas)
10. [Privilegios y derechos de usuario](#10-privilegios-y-derechos-de-usuario)
11. [Control parental y horarios](#11-control-parental-y-horarios)
12. [Permisos NTFS](#12-permisos-ntfs)
    - [Conceptos: ACL, ACE y propietario](#121-conceptos-acl-ace-y-propietario)
    - [Los permisos básicos y los especiales](#122-los-permisos-básicos-y-los-especiales)
    - [Cómo decide Windows: el orden de evaluación](#123-cómo-decide-windows-el-orden-de-evaluación)
    - [Permisos desde el Explorador](#124-permisos-desde-el-explorador)
    - [Herencia](#125-herencia)
    - [Propietario y toma de posesión](#126-propietario-y-toma-de-posesión)
    - [icacls](#127-icacls)
    - [Get-Acl y Set-Acl](#128-get-acl-y-set-acl)
    - [Copiar y mover archivos](#129-copiar-y-mover-archivos)
    - [Permisos por defecto de las carpetas nuevas](#1210-permisos-por-defecto-de-las-carpetas-nuevas)
    - [Comparación con Linux](#1211-comparación-con-linux)
13. [Receta: dar acceso a una carpeta a un grupo](#13-receta-dar-acceso-a-una-carpeta-a-un-grupo)
14. [Diagnóstico: «Acceso denegado»](#14-diagnóstico-acceso-denegado)
15. [Resumen de comandos](#15-resumen-de-comandos)
16. [Glosario](#16-glosario)

---

## 1. Cómo funciona la seguridad de Windows

Antes de crear usuarios y dar permisos conviene entender **qué hace Windows por dentro**. Casi todos los problemas de «no puedo acceder» se resuelven rápido cuando se sabe qué piezas intervienen.

### 1.1. Autenticación y autorización

Son dos pasos distintos que se suelen confundir:

| Paso | Pregunta | Cuándo ocurre | Ejemplo |
|---|---|---|---|
| **Autenticación** | ¿Quién eres? | Al iniciar sesión | Escribir el usuario y la contraseña, o el PIN. |
| **Autorización** | ¿Qué puedes hacer? | Cada vez que se accede a un recurso | Abrir un archivo, instalar un programa, apagar el equipo. |

Una cuenta correcta (autenticación) **no garantiza** acceso a todo: cada recurso comprueba (autorización) si esa cuenta tiene permiso.

### 1.2. Identificadores de seguridad (SID)

Internamente, Windows **no identifica a los usuarios por su nombre**, sino por un número único llamado **SID** (*Security Identifier*). El nombre es solo una etiqueta cómoda: se puede cambiar y el SID se mantiene, así que los permisos siguen funcionando.

Estructura de un SID de una cuenta local:

```text
S-1-5-21-1844237615-1320419267-1647921433-1001
│ │ │  │  └──────────────┬─────────────┘ └─┬─┘
│ │ │  │      identifica a este EQUIPO     RID (número de la cuenta)
│ │ │  └─ 21 = cuentas de equipo o dominio
│ │ └─ 5 = autoridad NT
│ └─ versión
└─ prefijo
```

| Parte | Significado |
|---|---|
| `S-1-5-21-…` | Prefijo que identifica el **equipo** (o dominio) donde se creó la cuenta. Es único por equipo. |
| **RID** (último número) | Identifica la cuenta dentro del equipo. |

Los RID más importantes:

| RID | Cuenta |
|:-:|---|
| **500** | Administrador (la cuenta integrada) |
| **501** | Invitado |
| **503** | DefaultAccount |
| **504** | WDAGUtilityAccount |
| **1000** o más | Las cuentas creadas después (usuarios y grupos locales) |

> **Importante:** Si se **borra** una cuenta y se vuelve a crear con el **mismo nombre**, tendrá un **SID distinto**. Los permisos que se dieron a la cuenta antigua no pasan a la nueva: en las listas de permisos quedan como un SID sin nombre (`S-1-5-21-…`). Por eso conviene dar permisos a **grupos** y no a usuarios sueltos.

Cómo ver el SID:

```powershell
whoami /user
Get-LocalUser | Select-Object Name, SID
Get-LocalGroup | Select-Object Name, SID
```

| Comando | Descripción |
|---|---|
| `whoami /user` | Muestra el nombre y el SID del usuario que ejecuta la consola. |
| `Get-LocalUser` | Lista las cuentas locales, con su SID. |
| `Get-LocalGroup` | Lista los grupos locales, con su SID. |

Para convertir un nombre en su SID y al revés:

```powershell
$cuenta = New-Object System.Security.Principal.NTAccount("ana")
$cuenta.Translate([System.Security.Principal.SecurityIdentifier]).Value
```

> **Captura 05-01** · `imagenes/capturas/tema05/05-01_whoami_user.png`
>
> **Cómo obtenerla:** abre PowerShell (`Win + X`, luego `I`) y ejecuta `whoami /user` y `Get-LocalUser | Select-Object Name, SID`.
>
> **Debe verse:** el nombre completo del usuario en formato `EQUIPO\usuario` con su SID, y la tabla de cuentas locales con los SID terminados en `500`, `501`, `503`, `504` y el de tu usuario (`1000` o más).

Algunos SID tienen un valor **fijo en todos los equipos** (*well-known SIDs*) y por eso sirven en scripts que deben funcionar en cualquier idioma:

| SID | Nombre en inglés | Nombre en español |
|---|---|---|
| `S-1-1-0` | Everyone | Todos |
| `S-1-5-18` | SYSTEM | SYSTEM |
| `S-1-5-11` | Authenticated Users | Usuarios autenticados |
| `S-1-5-32-544` | Administrators | Administradores |
| `S-1-5-32-545` | Users | Usuarios |
| `S-1-5-32-546` | Guests | Invitados |

### 1.3. Qué ocurre al iniciar sesión: el token de acceso

Al iniciar sesión, Windows comprueba la contraseña y, si es correcta, crea un **token de acceso**: un «pase» que acompaña a todos los programas que el usuario ejecute. El token contiene:

| Contenido del token | Descripción |
|---|---|
| **SID del usuario** | Quién es. |
| **SID de todos sus grupos** | A qué grupos pertenece, incluidos los especiales (Todos, Usuarios autenticados…). |
| **Privilegios** | Acciones del sistema que puede hacer (apagar, cambiar la hora…). |
| **Nivel de integridad** | Medio, alto… (apartado 7.3). |

```mermaid
flowchart LR
    A["Usuario escribe<br/>nombre y contraseña"] --> B["Winlogon<br/>(pantalla de inicio de sesión)"]
    B --> C["LSASS<br/>comprueba la contraseña<br/>contra la base SAM"]
    C -->|"correcta"| D["Se crea el<br/>TOKEN DE ACCESO"]
    D --> E["Explorer.exe y todos<br/>los programas del usuario<br/>heredan el token"]
    C -->|"incorrecta"| F["Inicio de sesión rechazado<br/>(evento 4625)"]
```

La base de datos que guarda las cuentas locales se llama **SAM** (*Security Account Manager*) y está en `C:\Windows\System32\config\SAM`. Guarda un **resumen** (*hash*) de cada contraseña, nunca la contraseña en claro, y Windows no deja leerla mientras el sistema está en marcha.

> **Importante:** El token se crea **solo al iniciar sesión**. Si se añade a un usuario a un grupo mientras tiene la sesión abierta, **no tendrá efecto hasta que cierre sesión y vuelva a entrar**. Es la causa más habitual del «ya te he dado permiso y sigue sin dejarme».

El token del usuario actual se ve con `whoami /all`, o por partes:

```powershell
whoami /groups
whoami /priv
```

> **Captura 05-02** · `imagenes/capturas/tema05/05-02_whoami_all.png`
>
> **Cómo obtenerla:** en PowerShell, ejecuta `whoami /groups`.
>
> **Debe verse:** una tabla con los grupos del usuario (**Todos**, **BUILTIN\Usuarios**, **NT AUTHORITY\INTERACTIVE**, **NT AUTHORITY\Usuarios autenticados**…), cada uno con su SID y sus atributos.

### 1.4. Qué ocurre al abrir un archivo: el descriptor de seguridad

Cada archivo y carpeta NTFS lleva un **descriptor de seguridad**, que contiene:

| Parte | Contenido |
|---|---|
| **Propietario** | Quién es el dueño (siempre puede cambiar los permisos). |
| **DACL** | Lista de **permisos**: quién puede hacer qué. Es lo que se llama habitualmente «los permisos». |
| **SACL** | Lista de **auditoría**: qué accesos se registran en el registro de Seguridad. |

Cuando un programa intenta abrir el archivo, el sistema **compara el token con la DACL**:

```mermaid
flowchart TB
    A["Programa pide abrir<br/>un archivo con una acción<br/>(leer, escribir…)"] --> B["El sistema lee<br/>el token del programa<br/>(usuario + grupos)"]
    B --> C["Recorre la DACL<br/>del archivo, entrada a entrada"]
    C --> D{"¿Alguna entrada de<br/>DENEGAR coincide<br/>con el usuario o sus grupos?"}
    D -->|"sí"| X["ACCESO DENEGADO"]
    D -->|"no"| E{"¿Las entradas de PERMITIR<br/>suman todos los permisos<br/>pedidos?"}
    E -->|"sí"| OK["ACCESO CONCEDIDO"]
    E -->|"no"| X
```

Dos ideas que salen de aquí y se desarrollan en el apartado 12:

1. Si ninguna entrada concede el permiso, el acceso se **deniega** (lo que no se permite, está prohibido).
2. Un **Denegar** que coincida **gana** a cualquier **Permitir**.

---

## 2. Cuentas de usuario

### 2.1. Tipos de cuenta según su origen

| Tipo | Dónde se guarda | Inicio de sesión | Uso típico |
|---|---|---|---|
| **Local** | En el propio equipo (base SAM) | Nombre y contraseña locales | Aulas, laboratorios, equipos compartidos |
| **Cuenta Microsoft** | En los servidores de Microsoft | Correo y contraseña (o PIN, Hello) | Equipos personales |
| **Del trabajo o centro educativo** | En el directorio de la organización (Microsoft Entra ID o Active Directory) | Credenciales de la organización | Equipos de empresa o centro |

Una **cuenta Microsoft** también crea una cuenta local por debajo: Windows genera un usuario local con un nombre abreviado (las primeras letras del correo) y lo enlaza con la cuenta en línea. Se ve con:

```powershell
Get-LocalUser | Select-Object Name, Enabled, PrincipalSource
```

La columna `PrincipalSource` indica el origen: `Local` o `MicrosoftAccount`.

> **Nota:** En el laboratorio se usan **cuentas locales** (convenciones del tema 0): funcionan sin Internet, se crean en segundos y se pueden automatizar con comandos.

### 2.2. Administrador y estándar

Por nivel de privilegios, una cuenta local es de uno de estos dos tipos. No es un tipo especial de cuenta: **es la pertenencia a un grupo**.

| Tipo | Pertenece al grupo | Puede |
|---|---|---|
| **Administrador** | `Administradores` | Instalar software para todos, cambiar la configuración del sistema, gestionar cuentas, acceder a casi todo. |
| **Estándar** | `Usuarios` | Usar el equipo, ejecutar programas ya instalados y cambiar **sus propios** ajustes. |

> **Importante:** El uso diario debe hacerse con una cuenta **estándar**. La cuenta administradora se usa solo cuando hay que administrar. Un virus que se ejecuta con una cuenta estándar causa mucho menos daño: no puede modificar el sistema ni los archivos de otros usuarios.

### 2.3. Cómo se escribe el nombre de una cuenta

El mismo usuario se puede escribir de varias formas, según el contexto. Conviene reconocerlas porque aparecen en `icacls`, `runas`, `net use` y los mensajes de error:

| Formato | Ejemplo | Significado |
|---|---|---|
| `usuario` | `ana` | Cuenta local, si no hay ambigüedad. |
| `EQUIPO\usuario` | `WIN11-PRO-01\ana` | Cuenta local del equipo indicado. Es la forma **completa**. |
| `.\usuario` | `.\ana` | Cuenta local **de este equipo** (el punto significa «este equipo»). |
| `DOMINIO\usuario` | `EMPRESA\ana` | Cuenta de dominio. |
| `usuario@dominio` | `ana@empresa.local` | Nombre principal de usuario (UPN). |
| `MicrosoftAccount\correo` | `MicrosoftAccount\ana@outlook.com` | Cuenta Microsoft. |

> **Recuerda:** Al conectarse a **otro** equipo por la red, hay que escribir la cuenta como `EQUIPO\usuario`, con el nombre del **equipo de destino**, porque si no Windows intenta usar el nombre del equipo cliente.

### 2.4. Cuentas integradas

Windows crea varias cuentas al instalarse:

| Cuenta | RID | Estado por defecto | Descripción |
|---|:-:|---|---|
| **Administrador** | 500 | Deshabilitada | Cuenta con todos los permisos, **sin los avisos del UAC** (apartado 7). |
| **Invitado** | 501 | Deshabilitada | Cuenta sin contraseña y con muy pocos privilegios. |
| **DefaultAccount** | 503 | Deshabilitada | La usa el sistema. No se toca. |
| **WDAGUtilityAccount** | 504 | Deshabilitada | La usa Microsoft Defender Application Guard. No se toca. |

La cuenta que se crea al instalar Windows (por ejemplo, `admin`) **no es** la cuenta Administrador integrada: es una cuenta normal que pertenece al grupo `Administradores`.

> **Advertencia:** Activar la cuenta **Administrador** integrada es una mala práctica salvo para recuperar un equipo: no tiene límites ni avisos. Se activa con `net user Administrador /active:yes` desde una consola elevada, y se desactiva con `/active:no`. El nombre es `Administrator` en inglés.

### 2.5. Identidades especiales y cuentas de servicio

Además de las cuentas de personas, Windows tiene **identidades especiales** que aparecen en las listas de permisos. No se pueden crear ni borrar, y su pertenencia es **automática**.

| Identidad | SID | A quién representa |
|---|---|---|
| **Todos** (*Everyone*) | `S-1-1-0` | **Cualquiera**, incluidos usuarios sin autenticar si el acceso de invitado está permitido. |
| **Usuarios autenticados** | `S-1-5-11` | Cualquier cuenta que haya iniciado sesión con credenciales válidas. Es más segura que `Todos`. |
| **INTERACTIVE** | `S-1-5-4` | Quien ha iniciado sesión **en el propio equipo** (en pantalla). |
| **NETWORK** | `S-1-5-2` | Quien accede **por la red**. |
| **CREATOR OWNER** | `S-3-0` | El **creador** de un archivo o carpeta. Sirve para heredar permisos al propietario. |
| **SYSTEM** | `S-1-5-18` | Es el propio sistema operativo. Tiene control total de todo. Los servicios de Windows se ejecutan como SYSTEM. |
| **LOCAL SERVICE** | `S-1-5-19` | Cuenta de servicio con pocos privilegios. |
| **NETWORK SERVICE** | `S-1-5-20` | Cuenta de servicio con acceso limitado a la red. |
| **TrustedInstaller** | (SID de servicio) | Es el **propietario** de los archivos de Windows. Solo el servicio Windows Modules Installer puede modificarlos. |

#### CREATOR OWNER y OWNER RIGHTS

**CREATOR OWNER** es una identidad especial que se sustituye por quien **crea** un archivo o una carpeta. Si en la ACL de una carpeta se concede un permiso a `CREATOR OWNER` (por ejemplo, **Control total** o **Modificar**), cada usuario que cree algo dentro obtiene esos permisos **sobre lo que ha creado**, y no sobre lo que han creado los demás.

Ejemplo: en una carpeta compartida por varios usuarios, si `CREATOR OWNER` tiene **Control total**, cada uno es dueño pleno de sus archivos, mientras que los administradores pueden tener otros permisos sobre los archivos ajenos.

Si no se quiere que el creador pueda **cambiar los permisos** de lo que crea, ni quitar el acceso a los administradores, hay que reducir a `CREATOR OWNER` a **Modificar**. Pero el propietario de un objeto puede cambiar sus permisos de todos modos: para evitarlo también se configura **OWNER RIGHTS** (*Derechos del propietario*), la identidad que representa los permisos del propietario, igualmente con **Modificar**.

> **Advertencia:** En una lista de permisos, **Todos** incluye hasta los que no han iniciado sesión. Da permisos a **Usuarios autenticados**, o mejor a un **grupo concreto**, en lugar de a `Todos`.

> **Nota:** `TrustedInstaller` es la razón por la que a veces no se pueden borrar ni modificar archivos de `C:\Windows`, ni siquiera siendo administrador. Es una protección, no un error.

---

## 3. Grupos locales

Un **grupo** reúne cuentas para asignar permisos a muchas a la vez. Lo que se concede a un grupo lo reciben todas sus cuentas. Es la forma correcta de administrar permisos: **los permisos se dan a grupos, y a las personas se las mete en grupos**.

Reglas de los grupos locales en Windows:

- Un usuario puede pertenecer a **varios grupos**, y sus permisos se **suman**.
- Un grupo local puede contener **usuarios** (y, en un dominio, grupos del dominio), pero **no otros grupos locales**.
- Los cambios de pertenencia se aplican en el **siguiente inicio de sesión** del usuario (apartado 1.3).

Grupos integrados más importantes:

| Grupo | SID | Qué permite a sus miembros |
|---|---|---|
| **Administradores** | `S-1-5-32-544` | Control total del equipo. |
| **Usuarios** | `S-1-5-32-545` | Uso normal. Es el grupo de las cuentas estándar. Contiene a `Usuarios autenticados` e `INTERACTIVE`. |
| **Invitados** | `S-1-5-32-546` | Acceso temporal y muy limitado. |
| **Usuarios avanzados** | `S-1-5-32-547` | Heredado de versiones antiguas; hoy equivale casi a un usuario estándar. |
| **Operadores de copia de seguridad** | `S-1-5-32-551` | Hacer copias y restauraciones de cualquier archivo. |
| **Usuarios de escritorio remoto** | `S-1-5-32-555` | Conectarse por Escritorio remoto. |
| **Operadores de configuración de red** | `S-1-5-32-556` | Cambiar la configuración de red. |
| **Usuarios del monitor de sistema** | `S-1-5-32-558` | Leer contadores de rendimiento. |
| **Usuarios del registro de rendimiento** | `S-1-5-32-559` | Programar los registros de rendimiento. |
| **Lectores del registro de eventos** | `S-1-5-32-573` | Leer los registros de eventos. |
| **Usuarios de administración remota** | `S-1-5-32-580` | Administrar el equipo con PowerShell remoto (WinRM). |
| **Administradores de Hyper-V** | `S-1-5-32-578` | Administrar Hyper-V sin ser administradores completos. |

> **Captura 05-03** · `imagenes/capturas/tema05/05-03_grupos_integrados.png`
>
> **Cómo obtenerla:** abre PowerShell y ejecuta `Get-LocalGroup | Select-Object Name, SID, Description`. Si se prefiere la interfaz gráfica (edición Pro o superior): `Win + R`, `lusrmgr.msc` y la carpeta **Grupos**.
>
> **Debe verse:** la lista de grupos integrados con sus SID (`S-1-5-32-544` Administradores, `S-1-5-32-545` Usuarios…) y su descripción.

> **Advertencia:** Los **nombres** de los grupos cambian con el idioma de Windows (`Administradores` en español, `Administrators` en inglés). Los **SID** no cambian. En guiones que deban funcionar en cualquier idioma, usa el SID: `Add-LocalGroupMember -SID S-1-5-32-544 -Member ana`.

Ejemplo de **grupos propios** habituales en un centro: `Alumnos`, `Profesores`, `Secretaria`, `Departamento_Informatica`. Se crean con las herramientas de los apartados 4 y 5, y es a ellos a quienes se dan los permisos sobre carpetas.

---

## 4. Herramientas gráficas

### 4.1. Qué herramienta hay en cada edición

Windows ofrece varias herramientas gráficas. No todas están en todas las ediciones (tema 1):

| Herramienta | Cómo se abre | Crear usuarios | Crear grupos | Ver y editar grupos | Home | Pro o superior |
|---|---|:-:|:-:|:-:|:-:|:-:|
| **Configuración > Cuentas** | `Win + I` | Sí | No | No | Sí | Sí |
| **netplwiz** | `Win + R`, `netplwiz` | Sí | No | Solo cambia el tipo (Estándar, Administrador u Otro) | Sí | Sí |
| **Cuentas de usuario** (Panel de control) | `control userpasswords` | Sí | No | Solo cambia el tipo | Sí | Sí |
| **lusrmgr.msc** | `Win + R`, `lusrmgr.msc` | Sí | **Sí** | **Sí, completo** | **No** | Sí |
| **Administración de equipos** | `Win + X`, **Administración de equipos** | Sí (incluye lusrmgr) | Sí | Sí | **No** | Sí |

> **Importante:** En una edición **Home**, **no se pueden crear grupos propios con la interfaz gráfica**. Hay que usar la línea de comandos (`net localgroup`, apartado 5), que sí funciona en Home. Esa es una de las razones por las que el laboratorio usa Windows 11 **Pro**.

### 4.2. Configuración > Cuentas

La forma moderna, pensada para el usuario doméstico.

> **Captura 05-04** · `imagenes/capturas/tema05/05-04_configuracion_cuentas.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Cuentas**. En inglés: *Settings > Accounts*.
>
> **Debe verse:** las páginas **Tu información**, **Opciones de inicio de sesión**, **Otros usuarios** y **Copia de seguridad de Windows**.

Para añadir un usuario local desde aquí:

1. Ve a **Cuentas > Otros usuarios** y pulsa **Agregar cuenta**.
2. La pantalla pide un correo de Microsoft. Elige **No tengo los datos de inicio de sesión de esta persona**.
3. Elige **Agregar un usuario sin cuenta Microsoft**.
4. Escribe el nombre de usuario, la contraseña y las preguntas de seguridad, y pulsa **Siguiente**.

> **Captura 05-05** · `imagenes/capturas/tema05/05-05_agregar_usuario_local.png`
>
> **Cómo obtenerla:** en **Cuentas > Otros usuarios**, pulsa **Agregar cuenta** y avanza hasta la pantalla **Crear un usuario para este equipo**.
>
> **Debe verse:** los campos para nombre de usuario, contraseña y preguntas de seguridad.

Para cambiar una cuenta de estándar a administrador: en **Otros usuarios**, despliega la cuenta y pulsa **Cambiar tipo de cuenta**. Para borrarla: **Quitar**, con la advertencia de que se eliminan **todos sus datos**.

> **Nota:** Microsoft cambia a menudo esta pantalla y en algunas compilaciones oculta la opción de usuario local. Si no aparece **Agregar un usuario sin cuenta Microsoft**, usa `netplwiz`, `lusrmgr.msc` o la línea de comandos, que no tienen ese problema.

### 4.3. netplwiz

`netplwiz` (equivalente a `control userpasswords2`) abre el cuadro clásico **Cuentas de usuario**, con más opciones que Configuración. Existe en todas las ediciones, incluida Home.

> **Captura 05-06** · `imagenes/capturas/tema05/05-06_netplwiz.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `netplwiz` y pulsa Intro.
>
> **Debe verse:** la lista de **Usuarios de este equipo**, los botones **Agregar**, **Quitar**, **Propiedades** y **Restablecer contraseña**, y la casilla **Los usuarios deben escribir su nombre y contraseña para usar el equipo**.

Funciones útiles:

| Función | Cómo | Para qué |
|---|---|---|
| **Cambiar el tipo de cuenta** | Seleccionar la cuenta > **Propiedades** > **Pertenencia a grupos**: Usuario estándar, Administrador u **Otro** | Con **Otro** se elige cualquier grupo local. |
| **Restablecer contraseña** | Seleccionar la cuenta > **Restablecer contraseña** | Cambia la contraseña sin conocer la anterior (con pérdida de datos cifrados de esa cuenta). |
| **Inicio de sesión automático** | Desmarcar **Los usuarios deben escribir su nombre y contraseña** | Windows entra con esa cuenta sin preguntar. |

> **Captura 05-07** · `imagenes/capturas/tema05/05-07_netplwiz_pertenencia.png`
>
> **Cómo obtenerla:** en `netplwiz`, selecciona una cuenta, pulsa **Propiedades** y abre la pestaña **Pertenencia a grupos**.
>
> **Debe verse:** las opciones **Usuario estándar**, **Administrador** y **Otro**, esta última con un desplegable de grupos.

> **Advertencia:** El **inicio de sesión automático** guarda la contraseña en el registro, y cualquier persona con acceso físico al equipo entra sin credenciales. Solo es admisible en equipos de exposición o prácticas sin datos sensibles.

> **Nota:** En Windows 11 la casilla **Los usuarios deben escribir su nombre y contraseña** puede no aparecer. Si no aparece, desactiva en **Configuración > Cuentas > Opciones de inicio de sesión** la opción *Para mejorar la seguridad, solo permitir el inicio de sesión de Windows Hello para cuentas Microsoft en este dispositivo*.

### 4.4. Usuarios y grupos locales (lusrmgr.msc)

**Usuarios y grupos locales** es la consola de administración completa. **No existe en Windows 11 Home** (tema 1).

> **Captura 05-08** · `imagenes/capturas/tema05/05-08_lusrmgr.png`
>
> **Cómo obtenerla:** (edición Pro o superior) pulsa `Win + R`, escribe `lusrmgr.msc` y pulsa Intro. Abre la carpeta **Usuarios**.
>
> **Debe verse:** el árbol con **Usuarios** y **Grupos**, y la lista de cuentas (Administrador, DefaultAccount, Invitado, WDAGUtilityAccount y las que hayas creado), con las deshabilitadas marcadas con una flecha hacia abajo.

**Crear un usuario, paso a paso:**

1. En el panel izquierdo, haz clic derecho sobre la carpeta **Usuarios** y elige **Usuario nuevo...**
2. Rellena **Nombre de usuario** (`ana`), **Nombre completo** (`Ana Pérez`), **Descripción**, **Contraseña** y **Confirmar contraseña** (`abc123.`).
3. Marca o desmarca las casillas según la necesidad (tabla siguiente).
4. Pulsa **Crear** y después **Cerrar**.

> **Captura 05-09** · `imagenes/capturas/tema05/05-09_usuario_nuevo.png`
>
> **Cómo obtenerla:** en `lusrmgr.msc`, clic derecho sobre **Usuarios** y **Usuario nuevo...**
>
> **Debe verse:** el cuadro **Usuario nuevo** con los campos de nombre, contraseña y las cuatro casillas inferiores.

| Casilla | Efecto |
|---|---|
| **El usuario debe cambiar la contraseña en el siguiente inicio de sesión** | Viene **marcada** por defecto. Útil con una contraseña temporal. En el laboratorio se **desmarca**, para que la contraseña siga siendo `abc123.`. |
| **El usuario no puede cambiar la contraseña** | Para cuentas compartidas o de servicio. Es incompatible con la primera casilla. |
| **La contraseña nunca caduca** | Para cuentas de servicio o de laboratorio. |
| **La cuenta está deshabilitada** | Impide iniciar sesión sin borrar la cuenta. |

Después, con **doble clic** sobre un usuario, se abren sus **propiedades**:

| Pestaña | Contenido |
|---|---|
| **General** | Las mismas casillas, y **La cuenta está bloqueada** (para desbloquear una cuenta bloqueada por intentos fallidos, se desmarca). |
| **Miembro de** | Los grupos a los que pertenece. **Agregar...** y **Quitar**. |
| **Perfil** | Ruta del perfil, script de inicio y carpeta personal (se usa en dominios). |

**Crear un grupo y añadirle miembros, paso a paso:**

1. Clic derecho sobre la carpeta **Grupos** > **Grupo nuevo...**
2. Escribe el **Nombre del grupo** (`Alumnos`) y una **Descripción**.
3. Pulsa **Agregar...** para añadir miembros.
4. En el cuadro **Seleccionar usuarios**, escribe el nombre de la cuenta (`ana`) y pulsa **Comprobar nombres**. Windows la subraya si existe. Pulsa **Aceptar**.
5. Pulsa **Crear**.

> **Captura 05-10** · `imagenes/capturas/tema05/05-10_grupo_nuevo.png`
>
> **Cómo obtenerla:** en `lusrmgr.msc`, clic derecho sobre **Grupos > Grupo nuevo...** y pulsa **Agregar...**
>
> **Debe verse:** el cuadro **Grupo nuevo** con el nombre, la descripción y la lista de miembros, y encima el cuadro **Seleccionar usuarios** con el nombre `ana` subrayado.

> **Importante:** Los cambios en la pertenencia a grupos **no surten efecto hasta que el usuario inicie sesión de nuevo**, como avisa el propio cuadro de propiedades del grupo. Si el usuario ya tiene la sesión abierta, debe cerrarla y volver a entrar.

> **Nota:** Una cuenta **deshabilitada** no aparece en la pantalla de inicio de sesión (la lista de usuarios de la esquina inferior izquierda), aunque sigue existiendo en `lusrmgr.msc` y conserva sus archivos. Por eso deshabilitar es la forma habitual de dar de baja temporalmente a un usuario, frente a eliminar la cuenta, que no se puede deshacer.

> **Nota:** Si no recuerdas el nombre exacto, el cuadro **Seleccionar usuarios** tiene el botón **Opciones avanzadas > Buscar ahora**, que lista todas las cuentas y grupos. Si trabajas en un equipo con nombre largo, escribe `.\ana` para evitar que Windows busque en otros orígenes.

---

## 5. Línea de comandos

Las herramientas de línea de comandos permiten **automatizar** altas y bajas de usuarios, y son las únicas que crean **grupos en una edición Home**. Hay que abrir la consola **como administrador** (`Win + X`, luego `A`, y aceptar el aviso del UAC).

> **Importante:** Cuando un nombre lleva espacios, se escribe **entre comillas**: `net user "ana perez"`. Se recomienda evitar los espacios, acentos y la `ñ` en los nombres de cuenta: complican los scripts.

### 5.1. net user

`net user` es el comando clásico de CMD, que sigue funcionando en PowerShell.

```powershell
net user
net user ana abc123. /add /fullname:"Ana Pérez" /comment:"Alumna"
net user ana
```

El primero lista las cuentas, el segundo crea la cuenta `ana` con la contraseña `abc123.` y el tercero muestra la ficha de la cuenta.

> **Captura 05-11** · `imagenes/capturas/tema05/05-11_net_user.png`
>
> **Cómo obtenerla:** abre PowerShell como administrador y ejecuta los tres comandos anteriores.
>
> **Debe verse:** la lista de cuentas, el mensaje **El comando se ha completado correctamente** y la ficha de `ana` con su nombre completo, estado de la cuenta, fechas de contraseña y miembro de los grupos locales (`Usuarios`).

La ficha de `net user ana` muestra, entre otros, estos campos:

| Campo de la ficha | Qué indica |
|---|---|
| **Cuenta activa** | Si la cuenta está habilitada. |
| **La cuenta expira** | Fecha de caducidad de la cuenta, o `Nunca`. |
| **Ultimo cambio de contraseña** | Fecha del último cambio. |
| **La contraseña expira** | Fecha en que caducará la contraseña. |
| **El usuario puede cambiar la contraseña** | Si puede cambiarla él mismo. |
| **Horas de inicio de sesión autorizadas** | Horario permitido (`Todas` si no hay restricción). |
| **Miembros del grupo local** | Los grupos locales a los que pertenece. |
| **Ultimo inicio de sesion** | Cuándo entró por última vez. |
| **Nombre completo** y **Comentario** | Los datos descriptivos que se pusieron con `/fullname` y `/comment`. |
| **Cambio de contraseña** | Fecha **a partir de la cual** puede cambiarla (la del último cambio más la antigüedad mínima). |
| **Contraseña requerida** | Si la cuenta puede tener la contraseña vacía (`/passwordreq`). |
| **Estaciones de trabajo autorizadas** | Equipos desde los que puede iniciar sesión (`Todas` si no hay restricción). |
| **Script de inicio de sesión**, **Perfil de usuario** y **Directorio principal** | Script, ruta del perfil y carpeta personal (`/profilepath`, `/homedir`). |
| **Miembros del grupo global** | Grupos de dominio. En un equipo independiente siempre sale `*Ninguno`. |

Las opciones de `net user`:

| Opción | Descripción |
|---|---|
| `nombre contraseña /add` | Crea la cuenta. Con `*` en lugar de la contraseña, la pide **sin mostrarla**. |
| `nombre /delete` | Elimina la cuenta (pero **no** su carpeta de perfil). |
| `/fullname:"texto"` | Nombre completo. |
| `/comment:"texto"` | Comentario descriptivo. |
| `/active:yes` / `/active:no` | Habilita o deshabilita la cuenta. `/active:yes` también **desbloquea** una cuenta bloqueada. |
| `/expires:fecha` | Fecha de caducidad de la **cuenta**. El formato depende del idioma del sistema: en español, `dd/mm/aaaa`. `/expires:never` la quita. |
| `/passwordchg:no` | El usuario no puede cambiar su contraseña. |
| `/passwordreq:no` | Permite una contraseña vacía. |
| `/logonpasswordchg:yes` | Obliga a cambiar la contraseña en el siguiente inicio de sesión. |
| `/times:horario` | Limita las horas de inicio de sesión (apartado 11.2). |
| `/homedir:ruta` y `/profilepath:ruta` | Carpeta personal y ruta del perfil (para dominios). |

Ejemplos habituales:

```powershell
net user ana *
net user ana /active:no
net user ana /logonpasswordchg:yes
net user ana /expires:30/06/2027
net user ana /delete
```

**Crear una cuenta pidiendo la contraseña.** Con `net user nombre /add` **sin contraseña**, Windows rechaza la orden si la directiva de contraseñas exige una longitud mínima. Para que pida la contraseña sin mostrarla, el asterisco va **solo**, como si fuera la contraseña:

```powershell
net user cristina * /add
net user cristina *
```

La primera orden crea la cuenta y pide la contraseña; la segunda **cambia** la contraseña de una cuenta que ya existe. Escribir el asterisco pegado a un texto (`net user cristina *abc123.`) **no funciona**: Windows lo toma como una contraseña que empieza por `*`.

**Ayuda y mensajes de error.** `net help user` y `net help localgroup` muestran la sintaxis completa de cada orden, y `net helpmsg N` explica un número de error:

| Mensaje | Causa y solución |
|---|---|
| **La contraseña no cumple con los requisitos de la directiva de contraseñas** (error `2245`) | La contraseña es demasiado corta, demasiado simple, vacía o repite una de las recordadas. Elige otra que cumpla la directiva del apartado 9. |
| **El nombre de usuario ya existe** (error `2224`) | Ya hay una cuenta con ese nombre. |
| **No se encuentra el nombre de usuario** (error `2221`) | La cuenta no existe: revisa el nombre con `net user`. |
| **El grupo local especificado no existe** (error `1376`) | El grupo no existe o ya se eliminó. Se ve, por ejemplo, al consultar un grupo recién borrado. |
| **Error de sistema 5. Acceso denegado** | La consola no se abrió **como administrador**. |

> **Advertencia:** Escribir la contraseña en la línea de comandos (`net user ana abc123. /add`) la deja en el **historial de PowerShell** y en pantalla. En el laboratorio se admite porque la contraseña es conocida. En un entorno real, usa `net user ana *` o el cmdlet `New-LocalUser` con `Read-Host -AsSecureString`.

### 5.2. net localgroup

`net localgroup` gestiona los grupos locales y sus miembros:

```powershell
net localgroup
net localgroup Usuarios
net localgroup Alumnos /add /comment:"Alumnado de clase"
net localgroup Alumnos ana /add
net localgroup Alumnos ana /delete
```

| Comando | Descripción |
|---|---|
| `net localgroup` | Lista los grupos locales. |
| `net localgroup Grupo` | Muestra los miembros de un grupo. |
| `net localgroup Grupo /add` | Crea un grupo nuevo (con `/comment:"texto"` opcional). |
| `net localgroup Grupo usuario /add` | Añade un usuario a un grupo. |
| `net localgroup Grupo usuario /delete` | Quita un usuario de un grupo (**no** borra la cuenta). |
| `net localgroup Grupo /delete` | Elimina el grupo (**no** borra a sus miembros). |

> **Nota:** Un grupo se puede crear primero y ponerle el comentario después: `net localgroup Alumnos /add` y luego `net localgroup Alumnos /comment:"Alumnado de clase"`. Si el grupo ya existe, la segunda orden **modifica el comentario**. Tras `/delete`, el grupo ya no existe y consultarlo (`net localgroup Alumnos`) produce el error `1376`.

> **Captura 05-12** · `imagenes/capturas/tema05/05-12_net_localgroup.png`
>
> **Cómo obtenerla:** en PowerShell como administrador, ejecuta `net localgroup Alumnos /add`, `net localgroup Alumnos ana /add` y `net localgroup Alumnos`.
>
> **Debe verse:** el nombre del alias (grupo), su comentario y la lista de **Miembros** con `ana`.

> **Importante:** El nombre del grupo integrado (`Administradores`) depende del idioma. Si el sistema está en inglés, es `Administrators`. En un guion portable, usa los cmdlets con el **SID** (apartado 5.3).

### 5.3. Cmdlets de PowerShell

El módulo **Microsoft.PowerShell.LocalAccounts**, incluido en Windows PowerShell 5.1, ofrece cmdlets que devuelven **objetos**, de modo que encajan en tuberías y se pueden filtrar y exportar con facilidad.

| Cmdlet | Descripción |
|---|---|
| `Get-LocalUser` | Lista las cuentas locales o muestra una (`-Name`). |
| `New-LocalUser` | Crea una cuenta. |
| `Set-LocalUser` | Modifica una cuenta (contraseña, caducidad, descripción). |
| `Rename-LocalUser` | Cambia el nombre de la cuenta. |
| `Enable-LocalUser` / `Disable-LocalUser` | Habilita o deshabilita la cuenta. |
| `Remove-LocalUser` | Elimina la cuenta. |
| `Get-LocalGroup` | Lista los grupos o muestra uno. |
| `New-LocalGroup` / `Remove-LocalGroup` / `Rename-LocalGroup` | Crea, elimina o renombra un grupo. |
| `Get-LocalGroupMember` | Lista los miembros de un grupo. |
| `Add-LocalGroupMember` / `Remove-LocalGroupMember` | Añade o quita miembros de un grupo. |

Los parámetros más útiles de `New-LocalUser`:

| Parámetro | Descripción |
|---|---|
| `-Name` | Nombre de la cuenta. |
| `-Password` | Contraseña, como **`SecureString`** (no se admite texto normal). |
| `-NoPassword` | Cuenta sin contraseña. |
| `-FullName` y `-Description` | Nombre completo y descripción. |
| `-AccountExpires` | Fecha de caducidad de la cuenta (un objeto fecha). |
| `-AccountNeverExpires` | La cuenta no caduca. |
| `-PasswordNeverExpires` | La contraseña no caduca. |
| `-UserMayNotChangePassword` | El usuario no puede cambiar la contraseña. |
| `-Disabled` | Crea la cuenta deshabilitada. |

Ejemplo completo de alta de un usuario con contraseña conocida (laboratorio) y de comprobación:

```powershell
$clave = ConvertTo-SecureString "abc123." -AsPlainText -Force
New-LocalUser -Name "luis" -FullName "Luis Gómez" -Description "Profesor" -Password $clave -PasswordNeverExpires
Add-LocalGroupMember -SID S-1-5-32-545 -Member "luis"
Get-LocalUser -Name "luis" | Format-List Name, FullName, Enabled, PasswordExpires, SID
Get-LocalGroupMember -SID S-1-5-32-545
```

| Elemento | Descripción |
|---|---|
| `ConvertTo-SecureString "abc123." -AsPlainText -Force` | Convierte el texto en un `SecureString`. `-AsPlainText -Force` es necesario porque se parte de texto visible; en un entorno real se usaría `Read-Host -AsSecureString`. |
| `Add-LocalGroupMember -SID ...` | Añade al grupo con el SID `S-1-5-32-545` (`Usuarios`), independiente del idioma. |
| `Format-List` | Muestra las propiedades en lista, una por línea. |

> **Captura 05-13** · `imagenes/capturas/tema05/05-13_new_localuser.png`
>
> **Cómo obtenerla:** ejecuta en PowerShell como administrador los comandos del ejemplo anterior.
>
> **Debe verse:** la tabla con la cuenta `luis` recién creada (Name, Enabled, Description), la lista de propiedades y los miembros del grupo `Usuarios`.

Para **cambiar la contraseña** y para **obligar a cambiarla** en el siguiente inicio de sesión:

```powershell
Set-LocalUser -Name "luis" -Password (ConvertTo-SecureString "abc123." -AsPlainText -Force)
$u = [ADSI]"WinNT://$env:COMPUTERNAME/luis,user"
$u.PasswordExpired = 1
$u.SetInfo()
```

`Set-LocalUser -Password` cambia la contraseña. Para forzar el cambio no hay un parámetro en `Set-LocalUser`: se usa el objeto `[ADSI]` (o el comando `net user luis /logonpasswordchg:yes`).

> **Nota:** `Get-LocalGroupMember` puede dar un error con ciertos grupos si contienen cuentas de dominio o de Microsoft Entra que no se resuelven. En ese caso, `net localgroup Grupo` da el resultado igualmente.

### 5.4. Equivalencias entre herramientas y con Linux

| Tarea | `net` | PowerShell | Linux |
|---|---|---|---|
| Listar usuarios | `net user` | `Get-LocalUser` | `cut -d: -f1 /etc/passwd` |
| Crear usuario | `net user ana * /add` | `New-LocalUser` | `useradd -m ana` |
| Cambiar contraseña | `net user ana *` | `Set-LocalUser -Password` | `passwd ana` |
| Deshabilitar usuario | `net user ana /active:no` | `Disable-LocalUser` | `usermod -L ana` |
| Caducar cuenta | `net user ana /expires:fecha` | `Set-LocalUser -AccountExpires` | `chage -E fecha ana` |
| Forzar cambio de contraseña | `net user ana /logonpasswordchg:yes` | objeto `[ADSI]` | `chage -d 0 ana` |
| Eliminar usuario | `net user ana /delete` | `Remove-LocalUser` | `userdel -r ana` |
| Listar grupos | `net localgroup` | `Get-LocalGroup` | `cut -d: -f1 /etc/group` |
| Crear grupo | `net localgroup g /add` | `New-LocalGroup` | `groupadd g` |
| Añadir a un grupo | `net localgroup g ana /add` | `Add-LocalGroupMember` | `usermod -aG g ana` |
| Ver miembros | `net localgroup g` | `Get-LocalGroupMember` | `getent group g` |
| Ver quién soy | `whoami` | `whoami` | `whoami`, `id` |
| Ver mis grupos | `whoami /groups` | `whoami /groups` | `groups`, `id` |

> **Recuerda:** Los equivalentes de Linux están explicados en el apunte 28 del curso de Linux (usuarios, grupos y permisos). Una diferencia importante: en Linux, `/etc/passwd` y `/etc/shadow` son archivos de texto; en Windows la base SAM es binaria y solo se toca con herramientas.

### 5.5. Crear usuarios en lote desde un CSV

En un centro hay que crear decenas de usuarios a la vez. Se hace con un archivo **CSV** (valores separados por comas) y un pequeño guion. El archivo `usuarios.csv`:

```text
nombre,nombrecompleto,grupo
ana,Ana Pérez,Alumnos
bea,Bea Ruiz,Alumnos
luis,Luis Gómez,Profesores
```

Y el guion, que **crea los grupos si no existen**, **crea los usuarios si no existen** y los **añade a su grupo**:

```powershell
$clave = ConvertTo-SecureString "abc123." -AsPlainText -Force
foreach ($u in Import-Csv -Path .\usuarios.csv -Encoding UTF8) {
    if (-not (Get-LocalGroup -Name $u.grupo -ErrorAction SilentlyContinue)) {
        New-LocalGroup -Name $u.grupo | Out-Null
    }
    if (-not (Get-LocalUser -Name $u.nombre -ErrorAction SilentlyContinue)) {
        New-LocalUser -Name $u.nombre -FullName $u.nombrecompleto -Password $clave -PasswordNeverExpires | Out-Null
    }
    Add-LocalGroupMember -Group $u.grupo -Member $u.nombre -ErrorAction SilentlyContinue
}
```

| Elemento | Descripción |
|---|---|
| `Import-Csv` | Lee el CSV y devuelve un objeto por fila, con una propiedad por columna. |
| `foreach` | Repite el bloque para cada fila. |
| `-ErrorAction SilentlyContinue` | Evita el error cuando el grupo o el usuario no existen todavía. |
| `Out-Null` | Descarta la salida de `New-LocalGroup` y `New-LocalUser`. |

Y para **exportar** los usuarios actuales a un CSV:

```powershell
Get-LocalUser | Select-Object Name, FullName, Enabled | Export-Csv -Path .\usuarios_actuales.csv -NoTypeInformation -Encoding UTF8
```

> **Importante:** Para ejecutar un guion `.ps1` hay que permitirlo. Para esta sesión basta con `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`, que se estudia en el tema 8. Si el CSV se guardó desde Excel en español, el separador puede ser el **punto y coma**: en ese caso se añade `-Delimiter ";"` a `Import-Csv`.

> **Nota:** El tema 9 explica los guiones con detalle. Este ejemplo se incluye aquí para ver la utilidad real de los cmdlets en la administración de usuarios.

---

## 6. Perfiles de usuario

El **perfil** de un usuario es la carpeta `C:\Users\<usuario>` con sus archivos y la parte del registro de Windows con su configuración (`NTUSER.DAT`). Se **crea la primera vez** que el usuario inicia sesión, no al crear la cuenta, copiando la plantilla `C:\Users\Default`.

Por eso, justo después de crear una cuenta, la carpeta `C:\Users\ana` **todavía no existe**. Aparece cuando `ana` entra por primera vez.

La lista de perfiles del equipo:

```powershell
Get-CimInstance Win32_UserProfile | Select-Object LocalPath, SID, LastUseTime
```

| Campo | Descripción |
|---|---|
| `LocalPath` | Carpeta del perfil. |
| `SID` | SID de la cuenta propietaria. |
| `LastUseTime` | Última vez que se usó. |

> **Captura 05-14** · `imagenes/capturas/tema05/05-14_perfiles.png`
>
> **Cómo obtenerla:** en PowerShell, ejecuta el comando anterior, o abre `sysdm.cpl`, la pestaña **Opciones avanzadas** y **Configuración** en el apartado **Perfiles de usuario**.
>
> **Debe verse:** la lista de perfiles con su ruta y tamaño (en la ventana gráfica: **Nombre**, **Tamaño**, **Tipo**, **Estado** y **Modificado**).

Hay varios tipos de perfil:

| Tipo | Descripción |
|---|---|
| **Local** | Se guarda en el equipo. Es lo habitual en el laboratorio. |
| **Móvil** (*roaming*) | Se guarda en un servidor y viaja con el usuario por los equipos del dominio. |
| **Obligatorio** | Un perfil de solo lectura: los cambios se pierden al cerrar sesión. Se usa en aulas con dominio. |
| **Temporal** | Windows lo crea cuando no puede cargar el perfil normal (por un error). El usuario ve el escritorio vacío y al cerrar sesión se pierden los cambios. |

En la pestaña **Perfil** de las propiedades del usuario (o con `net user nombre /profilepath:ruta`) se indica la **ruta del perfil móvil**. Cuando el usuario inicia y cierra sesión, Windows guarda ahí una copia de su perfil, en una carpeta con el nombre de la cuenta y el sufijo **`.V6`**, que identifica la versión del perfil (Windows 10 y 11, por ejemplo `C:\Perfiles\Roberto.V6`). La carpeta indicada debe existir y el usuario necesita permiso de escritura en ella. Normalmente es una carpeta compartida en un servidor.

**Borrar una cuenta no borra su perfil.** Los archivos del usuario siguen en `C:\Users`. Para eliminarlo bien (carpeta y registro):

```powershell
Get-CimInstance Win32_UserProfile | Where-Object LocalPath -eq "C:\Users\ana" | Remove-CimInstance
```

La opción gráfica es `sysdm.cpl` > **Opciones avanzadas** > **Perfiles de usuario > Configuración**, seleccionar el perfil y **Eliminar**.

> **Advertencia:** Borrar un perfil **elimina todos los archivos del usuario** de forma permanente. Comprueba antes que no hay datos que conservar, y no uses `Remove-Item C:\Users\ana`, que deja el registro del perfil huérfano.

---

## 7. Control de cuentas de usuario (UAC)

### 7.1. Cómo funciona

El **Control de cuentas de usuario** (*User Account Control*, UAC) es el mecanismo que evita que un programa haga cambios en el sistema sin que la persona usuaria lo sepa. Es la ventana oscura que pregunta **¿Quieres permitir que esta aplicación haga cambios en el dispositivo?**

Funciona así:

1. Cuando un administrador inicia sesión, Windows crea para él **dos tokens**: uno **completo**, con todos los privilegios de administrador, y otro **filtrado**, con privilegios de usuario estándar.
2. Todos sus programas (el escritorio, el Explorador, las consolas normales) se ejecutan con el token **filtrado**.
3. Cuando un programa necesita privilegios de administrador (por ejemplo, instalar algo), aparece el aviso. Si se acepta, **ese programa** pasa a ejecutarse con el token **completo**.
4. A una cuenta **estándar**, el aviso le **pide la contraseña de un administrador**.

> **Captura 05-15** · `imagenes/capturas/tema05/05-15_aviso_uac.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `regedit` y pulsa Intro. Aparecerá el aviso del UAC. Como la pantalla se oscurece, puede que la captura normal no funcione: haz una captura desde el exterior de la VM (con VirtualBox en **Ver > Hacer una captura de pantalla**).
>
> **Debe verse:** el cuadro **Control de cuentas de usuario** con el nombre de la aplicación, el editor verificado y los botones **Sí** y **No**.

Hay dos tipos de aviso:

| Aviso | Cuándo | Qué pide |
|---|---|---|
| **De consentimiento** | Un administrador necesita elevar un programa | Solo pulsar **Sí**. |
| **De credenciales** | Una cuenta estándar necesita elevar un programa | El **nombre y la contraseña de un administrador**. |

> **Nota:** La cuenta **Administrador** integrada (RID 500) **no está sujeta al UAC**: sus programas se ejecutan siempre con el token completo. Por eso se mantiene deshabilitada (apartado 2.4).

El **escritorio seguro** es la pantalla atenuada que aparece con el aviso: se muestra en un entorno aislado al que otros programas no tienen acceso, para que un programa malicioso no pueda pulsar el botón **Sí** por su cuenta.

> **Importante:** Un administrador **local** que no sea la cuenta integrada también recibe un **token filtrado cuando accede por la red**. Por eso, aunque `alumno` esté en `Administradores`, no puede acceder a recursos administrativos como `\\SERVIDOR\C$` desde otro equipo, y recibe «acceso denegado». Es el comportamiento esperado: es la política de seguridad `LocalAccountTokenFilterPolicy`. Se resuelve usando la cuenta integrada Administrador, o con ese valor del registro, que reduce la seguridad.

### 7.2. Niveles de aviso

El nivel se configura en un deslizador de cuatro posiciones:

| Nivel | Comportamiento | Recomendación |
|---|---|---|
| **Notificarme siempre** | Avisa en cualquier cambio, también los del usuario. | Muy estricto. |
| **Notificarme solo cuando las aplicaciones intenten hacer cambios** (predeterminado) | Avisa solo si un **programa** intenta cambios. | **El recomendado.** |
| **Igual, pero sin atenuar el escritorio** | Avisa, pero sin el escritorio seguro. | Solo con problemas de rendimiento. |
| **No notificarme nunca** | Desactiva los avisos. | **No hacerlo.** |

> **Captura 05-16** · `imagenes/capturas/tema05/05-16_uac_deslizador.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `useraccountcontrolsettings` y pulsa Intro.
>
> **Debe verse:** la ventana **Configuración de Control de cuentas de usuario** con el deslizador en el segundo nivel (predeterminado).

Los valores reales están en el registro, y se consultan sin riesgo con:

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" | Select-Object EnableLUA, ConsentPromptBehaviorAdmin, PromptOnSecureDesktop
```

| Valor | Significado |
|---|---|
| `EnableLUA` | `1` = UAC activado. `0` = desactivado (**no hacerlo**). |
| `ConsentPromptBehaviorAdmin` | Comportamiento del aviso para administradores. `5` (predeterminado) = pedir consentimiento para binarios que no sean de Windows. |
| `PromptOnSecureDesktop` | `1` = usar el escritorio seguro. |

> **Advertencia:** Desactivar el UAC (`EnableLUA = 0`) rompe aplicaciones de Windows 11 y la Tienda, y deja el equipo desprotegido. No se desactiva nunca.

### 7.3. Niveles de integridad

Además de los permisos, Windows asigna a cada proceso un **nivel de integridad**, que limita lo que puede **modificar**: un proceso de integridad baja no puede escribir en objetos de integridad superior.

| Nivel | Quién lo usa |
|---|---|
| **Bajo** (*Low*) | Procesos muy restringidos, como el navegador en modo protegido. |
| **Medio** (*Medium*) | Los programas de un **usuario normal**, y también los de un administrador **antes de elevar**. |
| **Alto** (*High*) | Programas **elevados** de un administrador. |
| **Sistema** (*System*) | Servicios del sistema. |

Para comprobar el nivel de una consola:

```powershell
whoami /groups
```

En la salida, la fila **Mandatory Label** muestra el nivel: **Medium Mandatory Level** en una consola normal y **High Mandatory Level** en una consola abierta como administrador.

> **Captura 05-17** · `imagenes/capturas/tema05/05-17_integridad.png`
>
> **Cómo obtenerla:** abre dos consolas, una normal (`Win + X`, `I`) y otra como administrador (`Win + X`, `A`), y ejecuta `whoami /groups` en cada una. Captura el final de la salida de cada una.
>
> **Debe verse:** en la normal, la etiqueta **Mandatory Label\Medium Mandatory Level**; en la elevada, **Mandatory Label\High Mandatory Level**.

### 7.4. Ejecutar como otro usuario o como administrador

Hay varias formas de ejecutar un programa con otra identidad:

| Forma | Cómo | Para qué |
|---|---|---|
| **Como administrador** (interfaz) | Clic derecho sobre el programa > **Ejecutar como administrador**, o `Ctrl + Shift + Intro` en Inicio | Elevar un programa. |
| **Como otro usuario** (interfaz) | `Shift` + clic derecho sobre el programa > **Ejecutar como otro usuario** | Probar con una cuenta estándar. |
| **`runas`** | `runas /user:ana cmd` | Abrir un programa como otro usuario, desde la consola. |
| **PowerShell** | `Start-Process powershell -Verb RunAs` | Abrir PowerShell elevado. |
| **PowerShell con credenciales** | `Start-Process notepad -Credential (Get-Credential)` | Ejecutar con otra cuenta. |

```powershell
runas /user:ana cmd
runas /user:WIN11-PRO-01\ana "notepad.exe"
Start-Process powershell -Verb RunAs
```

| Opción de `runas` | Descripción |
|---|---|
| `/user:EQUIPO\usuario` | La cuenta con la que se ejecuta. Pide la contraseña. |
| `/savecred` | Guarda la contraseña para no volver a pedirla. **No usar**: cualquier usuario del equipo podría ejecutar programas con esa cuenta. |
| `/netonly` | Usa las credenciales solo para conexiones de red. |

> **Nota:** `runas` es la forma más rápida de **probar** si un permiso de un usuario funciona, sin cerrar la sesión propia: `runas /user:ana cmd` abre una consola con la identidad de `ana`, y desde ella se prueba el acceso a las carpetas.

> **Recuerda:** Es el equivalente de `su - ana` y `sudo -u ana comando` en Linux (apunte 28 del curso de Linux).

---

## 8. Sesiones y métodos de inicio de sesión

### 8.1. Cambiar de usuario, bloquear y cerrar sesión

Una **sesión** es el periodo desde que un usuario inicia sesión hasta que la cierra. Windows permite **varias sesiones a la vez** en el mismo equipo.

| Acción | Cómo | Qué ocurre |
|---|---|---|
| **Bloquear** | `Win + L` | La sesión sigue abierta, pero oculta tras la pantalla de bloqueo. |
| **Cambiar de usuario** | `Win + L` y elegir otra cuenta en la pantalla de inicio, o **Inicio > nombre de usuario > otra cuenta** | La sesión del primero **sigue abierta** en segundo plano, con sus programas. |
| **Cerrar sesión** | **Inicio > nombre de usuario > Cerrar sesión** | La sesión se cierra y se pierde lo no guardado. |

> **Captura 05-18** · `imagenes/capturas/tema05/05-18_cambiar_usuario.png`
>
> **Cómo obtenerla:** abre el menú **Inicio** y pulsa el nombre del usuario en la esquina inferior izquierda.
>
> **Debe verse:** el menú con **Cambiar configuración de la cuenta**, **Bloquear**, **Cerrar sesión** y las demás cuentas del equipo.

> **Advertencia:** **Cambiar de usuario** deja la sesión anterior abierta y consumiendo memoria. En un equipo con poca RAM (una VM de 4 GB), conviene **cerrar sesión** antes de entrar con otro usuario.

### 8.2. Ver y cerrar sesiones por consola

En una edición Pro o superior, los comandos `quser` y `logoff` muestran y cierran las sesiones:

```powershell
quser
query session
logoff 2
```

| Comando | Descripción |
|---|---|
| `quser` | Lista los usuarios con sesión, con su **ID**, estado (`Activo`, `Desc.`) y hora de inicio. |
| `query session` | Lista las sesiones del equipo, incluida la de la consola. |
| `logoff ID` | Cierra la sesión con ese identificador. |
| `tsdiscon ID` | Desconecta la sesión sin cerrarla. |

> **Captura 05-19** · `imagenes/capturas/tema05/05-19_quser.png`
>
> **Cómo obtenerla:** con dos usuarios con sesión (uno cambiado con `Win + L`), ejecuta `quser` desde la consola de un administrador.
>
> **Debe verse:** las dos sesiones con su nombre, su ID, el estado y la hora de inicio.

> **Nota:** `quser` y `logoff` no están en todas las ediciones Home. Si no existen, se puede cerrar la sesión de otro desde el **Administrador de tareas** (pestaña **Usuarios**, clic derecho **Cerrar sesión**).

> **Recuerda:** El equivalente en Linux es `loginctl list-sessions` y `loginctl terminate-session`.

### 8.3. Windows Hello y PIN

Windows 11 impulsa los métodos de inicio de sesión **sin contraseña**. Se configuran en **Configuración > Cuentas > Opciones de inicio de sesión**.

> **Captura 05-20** · `imagenes/capturas/tema05/05-20_opciones_inicio_sesion.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Cuentas > Opciones de inicio de sesión**.
>
> **Debe verse:** la lista de métodos: **Reconocimiento facial**, **Reconocimiento de huellas digitales**, **PIN (Windows Hello)**, **Clave de seguridad**, **Contraseña** y **Contraseña de imagen**, según el hardware.

| Método | Descripción |
|---|---|
| **PIN** | Número o código que solo vale **en este equipo**. No viaja por la red. |
| **Reconocimiento facial y de huellas** | Requiere cámara infrarroja o lector de huellas compatibles. |
| **Clave de seguridad** | Llave USB, como las FIDO2. |
| **Contraseña** | La clásica. |

¿Por qué un PIN es **más seguro** que una contraseña si es más corto? Porque está **ligado al equipo y a su TPM** (tema 6): el PIN solo sirve en ese dispositivo, y el TPM bloquea los intentos repetidos. Una contraseña robada se puede usar desde cualquier sitio; un PIN robado, no.

> **Nota:** En una máquina virtual con TPM virtual, Windows Hello con PIN funciona. La cara y la huella no, por falta de hardware.

---

## 9. Directivas de cuenta y contraseñas

La **directiva de contraseñas** impone requisitos a las contraseñas locales: longitud mínima, caducidad, historial y bloqueo por intentos fallidos. Se consulta y modifica con `net accounts`:

```powershell
net accounts
net accounts /minpwlen:8 /maxpwage:90 /minpwage:1 /uniquepw:5
net accounts /lockoutthreshold:5 /lockoutduration:30 /lockoutwindow:30
```

| Opción | Descripción |
|---|---|
| `/minpwlen:N` | Longitud mínima de la contraseña. |
| `/maxpwage:N` | Días máximos de validez (`unlimited` para que no caduque). |
| `/minpwage:N` | Días mínimos antes de poder cambiarla. |
| `/uniquepw:N` | Cuántas contraseñas anteriores se recuerdan (no se pueden reutilizar). |
| `/lockoutthreshold:N` | Intentos fallidos antes de bloquear la cuenta. |
| `/lockoutduration:N` | Minutos de bloqueo. |
| `/lockoutwindow:N` | Minutos tras los que se reinicia el contador de fallos. |

> **Captura 05-21** · `imagenes/capturas/tema05/05-21_net_accounts.png`
>
> **Cómo obtenerla:** abre PowerShell como administrador y ejecuta `net accounts`.
>
> **Debe verse:** los valores actuales: duración forzada de cierre de sesión, antigüedad mínima y máxima de la contraseña, longitud mínima, historial y umbral de bloqueo.

> **Nota:** Los valores por defecto cambian entre compilaciones. En las versiones recientes de Windows 11, el bloqueo de cuenta viene activado por defecto con 10 intentos y 10 minutos. Consulta `net accounts` en tu máquina en lugar de dar nada por supuesto.

Una cuenta **bloqueada** por intentos fallidos se desbloquea con `net user ana /active:yes`, o desmarcando **La cuenta está bloqueada** en `lusrmgr.msc`.

Los requisitos de **complejidad** (mayúsculas, minúsculas, números, símbolos) y otras directivas más finas están en el **Editor de directiva de seguridad local**, que no existe en Home:

Las directivas de **Directiva de contraseñas** tienen su equivalente en `net accounts`:

| Directiva en `secpol.msc` | Opción de `net accounts` |
|---|---|
| **Exigir historial de contraseñas** (contraseñas recordadas) | `/uniquepw` |
| **Vigencia máxima de la contraseña** (días) | `/maxpwage` |
| **Vigencia mínima de la contraseña** (días) | `/minpwage` |
| **Longitud mínima de la contraseña** | `/minpwlen` |
| **La contraseña debe cumplir los requisitos de complejidad** | No tiene opción: solo `secpol.msc` o `secedit` |

La vigencia mínima impide que un usuario cambie la contraseña varias veces seguidas para volver a la anterior: mientras no pase ese tiempo, no puede cambiarla.

> **Captura 05-22** · `imagenes/capturas/tema05/05-22_secpol.png`
>
> **Cómo obtenerla:** (edición Pro o superior) pulsa `Win + R`, escribe `secpol.msc` y pulsa Intro. Ve a **Directivas de cuenta > Directiva de contraseñas**.
>
> **Debe verse:** la lista de directivas, con **La contraseña debe cumplir los requisitos de complejidad**, **Longitud mínima de la contraseña** y **Vigencia máxima de la contraseña**.

**Qué exige la complejidad.** Cuando la directiva está activada, la contraseña debe tener **al menos 6 caracteres**, **no contener el nombre de la cuenta** (ni partes largas del nombre completo) y mezclar **tres de estas cuatro categorías**: mayúsculas, minúsculas, números y símbolos. La contraseña de laboratorio `abc123.` **sí la cumple**: tiene 7 caracteres y usa minúsculas, números y un símbolo. En cambio, `abcd123` **no**: solo tiene dos categorías (minúsculas y números).

> **Importante:** Si la longitud mínima configurada es mayor que 7 (por ejemplo, 8 caracteres), `abc123.` deja de ser válida. Si Windows rechaza una contraseña con el error `2245`, revisa los valores con `net accounts` y con `secpol.msc`. Una contraseña que no cumple la directiva es rechazada también al **cambiarla** desde la pantalla de inicio de sesión, con un mensaje que indica que no cumple los requisitos de longitud, complejidad o historial.

Para **comprobar y desactivar** la complejidad en cualquier edición (también en Home), se puede usar `secedit`:

```powershell
secedit /export /cfg C:\sec.cfg
Select-String -Path C:\sec.cfg -Pattern "PasswordComplexity|MinimumPasswordLength"
(Get-Content C:\sec.cfg) -replace "PasswordComplexity = 1","PasswordComplexity = 0" | Set-Content C:\sec.cfg -Encoding Unicode
secedit /configure /db C:\Windows\security\local.sdb /cfg C:\sec.cfg /areas SECURITYPOLICY
```

| Paso | Descripción |
|---|---|
| `secedit /export` | Exporta la directiva de seguridad actual a un archivo de texto. |
| `Select-String` | Muestra el valor actual de la complejidad (`1` activada, `0` desactivada) y la longitud mínima. |
| `-replace` | Cambia `PasswordComplexity = 1` por `0` en el archivo. |
| `-Encoding Unicode` | **Necesario**: `secedit` genera el archivo en Unicode, y si se guarda con otra codificación no lo puede leer. |
| `secedit /configure` | Aplica el archivo modificado a la directiva del equipo. |

> **Advertencia:** Desactivar la complejidad **debilita la seguridad** del equipo. Es admisible solo en la máquina virtual del laboratorio. En un equipo real, mantén la complejidad activada y usa contraseñas largas y robustas.

---

## 10. Privilegios y derechos de usuario

Hay tres conceptos que se confunden y conviene distinguir:

| Concepto | Qué controla | Ejemplo | Dónde se configura |
|---|---|---|---|
| **Permiso** | El acceso a un **objeto** concreto (archivo, carpeta, recurso compartido, clave del registro) | «ana puede leer `C:\Clase\Material`» | Pestaña **Seguridad** del objeto, `icacls` |
| **Privilegio** | Una **acción del sistema** que no está ligada a un objeto | «ana puede cambiar la hora del sistema» | `secpol.msc` > **Asignación de derechos de usuario** |
| **Derecho de inicio de sesión** | **De qué forma** puede entrar en el equipo | «ana puede iniciar sesión por Escritorio remoto» | `secpol.msc` > **Asignación de derechos de usuario** |

Los privilegios y derechos se asignan a **usuarios o grupos** en el **Editor de directiva de seguridad local** (`secpol.msc`), en **Directivas locales > Asignación de derechos de usuario**. No existe en Home.

> **Captura 05-23** · `imagenes/capturas/tema05/05-23_asignacion_derechos.png`
>
> **Cómo obtenerla:** (edición Pro o superior) abre `secpol.msc` y ve a **Directivas locales > Asignación de derechos de usuario**.
>
> **Debe verse:** la lista de derechos con sus nombres (**Apagar el sistema**, **Cambiar la hora del sistema**, **Permitir el inicio de sesión local**…) y los grupos que los tienen (por ejemplo, **Administradores, Usuarios**).

Los derechos más usados en administración:

| Derecho o privilegio | Qué permite |
|---|---|
| **Permitir el inicio de sesión local** | Iniciar sesión en la consola del equipo. |
| **Denegar el inicio de sesión local** | Impedir el inicio de sesión local. **Prevalece** sobre el anterior. |
| **Acceder a este equipo desde la red** | Conectarse por la red (carpetas compartidas). |
| **Denegar el acceso desde la red a este equipo** | Lo impide. Por defecto está asignado a `Invitado`. |
| **Permitir el inicio de sesión a través de Servicios de Escritorio remoto** | Conectarse por Escritorio remoto. |
| **Apagar el sistema** | Apagar el equipo. |
| **Cambiar la hora del sistema** | Modificar la hora. |
| **Hacer copias de seguridad de archivos y directorios** | Leer cualquier archivo, aunque no tenga permiso, para copiarlo. |
| **Restaurar archivos y directorios** | Escribir cualquier archivo al restaurar. |
| **Tomar posesión de archivos y otros objetos** | Hacerse propietario de cualquier objeto. |
| **Depurar programas** | Inspeccionar cualquier proceso. Muy sensible. |

Los privilegios del usuario actual se consultan con `whoami /priv`:

```powershell
whoami /priv
```

> **Captura 05-24** · `imagenes/capturas/tema05/05-24_whoami_priv.png`
>
> **Cómo obtenerla:** ejecuta `whoami /priv` en una consola normal y en una de administrador.
>
> **Debe verse:** una tabla con el **Nombre de privilegio**, su descripción y su **Estado** (**Habilitada** o **Deshabilitada**). La consola de administrador muestra bastantes más privilegios que la normal.

Un caso práctico habitual: **impedir que un usuario inicie sesión en un equipo sin deshabilitar su cuenta**. Se añade al derecho **Denegar el inicio de sesión local**. La cuenta sigue existiendo y funcionando en otros equipos (por ejemplo, en un servidor), pero no puede entrar en este.

> **Importante:** Los permisos y los derechos son independientes. Un administrador puede ver una carpeta pero tener **denegado** el derecho de entrar por la red. Cuando algo falla, hay que mirar de qué tipo es el problema.

---

## 11. Control parental y horarios

### 11.1. Microsoft Family Safety

El **control parental** de Windows 11 se llama **Microsoft Family Safety** (**Seguridad familiar**). Funciona con **cuentas Microsoft** y se gestiona desde `family.microsoft.com` o la aplicación del mismo nombre.

| Función | Descripción |
|---|---|
| **Tiempo de pantalla** | Límite de horas al día y horario permitido, por dispositivo. |
| **Límites de aplicaciones y juegos** | Tiempo máximo para cada aplicación. |
| **Filtros de contenido** | Bloqueo de sitios web y búsquedas para adultos. Solo funciona con el navegador **Microsoft Edge**. |
| **Compras y gastos** | Aprobación de compras en la Microsoft Store. |
| **Ubicación** | Localización de los dispositivos de la familia. |

Se crea una **cuenta infantil** desde **Configuración > Cuentas > Familia > Agregar a alguien**. La persona adulta (organizadora) gestiona la configuración.

> **Captura 05-25** · `imagenes/capturas/tema05/05-25_familia.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Cuentas > Familia** (o **Familia y otros usuarios**, según la compilación).
>
> **Debe verse:** el apartado **Tu familia** con el botón **Agregar a alguien** y el enlace a **Administrar configuración familiar en línea**.

> **Advertencia:** El filtro web de Family Safety solo se aplica en **Edge**. Si el menor usa otro navegador, los filtros no actúan; la solución es bloquear esos navegadores desde Family Safety.

### 11.2. Limitar el horario con net user

Para **cuentas locales** (sin Microsoft), el horario de uso se limita con `net user /times`. Es útil en un aula o laboratorio sin conexión a Microsoft.

```powershell
net user ana /times:L-V,08:00-15:00
```

El ejemplo permite a `ana` iniciar sesión **solo de lunes a viernes entre las 8:00 y las 15:00**.

| Elemento | Descripción |
|---|---|
| `L-V` | Rango de días. En español: `L` (lunes), `M` (martes), `X` (miércoles), `J` (jueves), `V` (viernes), `S` (sábado), `D` (domingo). |
| `08:00-15:00` | Rango de horas, en formato de 24 h. |
| `;` | Separa tramos distintos: `L-V,08:00-15:00;S,09:00-13:00`. |
| `all` | Sin restricciones: `/times:all`. |
| (vacío) | `net user ana /times:` impide iniciar sesión nunca. |

> **Importante:** Las abreviaturas de los días **dependen del idioma**. En un sistema en inglés se escribe `M-F`. Comprueba las de tu sistema con `net help user`.

> **Captura 05-26** · `imagenes/capturas/tema05/05-26_horario.png`
>
> **Cómo obtenerla:** ejecuta el comando anterior en PowerShell como administrador y después `net user ana`.
>
> **Debe verse:** en la ficha, la línea **Horas de inicio de sesión autorizadas** con el horario configurado.

> **Advertencia:** `net user /times` **solo controla el inicio de sesión**: si el usuario ya está dentro cuando acaba su horario, **no se le echa**. Para forzar el cierre de sesión hay que activar la directiva **Seguridad de red: forzar el cierre de sesión cuando expire la hora de inicio de sesión** en `secpol.msc` (edición Pro o superior), dentro de **Directivas locales > Opciones de seguridad**.

Comparación de las dos herramientas:

| | Family Safety | `net user /times` |
|---|---|---|
| Requiere cuenta Microsoft | Sí | No |
| Funciona sin Internet | No | Sí |
| Cierra la sesión al acabar el horario | Sí | Solo con la directiva adicional |
| Limita tiempo total diario | Sí | No (solo horario) |
| Filtro de contenido | Sí (Edge) | No |
| Disponible en Home | Sí | Sí |

---

## 12. Permisos NTFS

### 12.1. Conceptos: ACL, ACE y propietario

El sistema de archivos NTFS (tema 2) controla quién puede hacer qué con cada archivo y carpeta mediante una **lista de control de acceso** (ACL, la DACL del apartado 1.4). Cada entrada de la lista, llamada **ACE** (*Access Control Entry*), indica:

| Elemento de una ACE | Pregunta que responde |
|---|---|
| **Entidad de seguridad** | ¿**A quién** se aplica? Un usuario o un grupo (por su SID). |
| **Tipo** | ¿**Permitir** o **Denegar**? |
| **Permisos** | ¿**Qué** permite o deniega? |
| **Herencia** | ¿**Hasta dónde** llega: a esta carpeta, a las subcarpetas, a los archivos? |

Y cada objeto tiene un **propietario**, que es quien siempre puede cambiar sus permisos, aunque no tenga ninguno.

Reglas fundamentales:

1. Los permisos de las distintas entradas se **suman**: si ana está en el grupo `Alumnos` (Lectura) y en `Profesores` (Modificar), tiene **Modificar**.
2. **Denegar** prevalece sobre **Permitir**.
3. Si ninguna entrada concede un permiso, **no hay acceso** (denegación implícita).
4. Los permisos **se heredan** de la carpeta superior (apartado 12.5).
5. El **propietario** puede cambiar los permisos siempre.

### 12.2. Los permisos básicos y los especiales

En la interfaz se ven los **permisos básicos**, que son agrupaciones de **permisos especiales** (los 13 permisos reales y atómicos del sistema).

Permisos básicos:

| Permiso básico | Lo que permite |
|---|---|
| **Control total** | Todo, incluido cambiar permisos y tomar posesión. |
| **Modificar** | Leer, escribir, ejecutar y eliminar. No cambia permisos ni toma posesión. |
| **Lectura y ejecución** | Ver y ejecutar archivos, y entrar en las carpetas. |
| **Mostrar el contenido de la carpeta** | Listar la carpeta (solo en carpetas). |
| **Lectura** | Ver el contenido y los atributos. |
| **Escritura** | Crear archivos y escribir datos. |
| **Permisos especiales** | Una combinación distinta de las anteriores. |

Los 13 permisos especiales y de cuáles se componen los básicos:

| Permiso especial | Lectura | Escritura | Lectura y ejecución | Modificar | Control total |
|---|:-:|:-:|:-:|:-:|:-:|
| Recorrer carpeta o ejecutar archivo | | | Sí | Sí | Sí |
| Mostrar carpeta o leer datos | Sí | | Sí | Sí | Sí |
| Leer atributos | Sí | | Sí | Sí | Sí |
| Leer atributos extendidos | Sí | | Sí | Sí | Sí |
| Crear archivos o escribir datos | | Sí | | Sí | Sí |
| Crear carpetas o anexar datos | | Sí | | Sí | Sí |
| Escribir atributos | | Sí | | Sí | Sí |
| Escribir atributos extendidos | | Sí | | Sí | Sí |
| Eliminar subcarpetas y archivos | | | | | Sí |
| Eliminar | | | | Sí | Sí |
| Permisos de lectura | Sí | Sí | Sí | Sí | Sí |
| Cambiar permisos | | | | | Sí |
| Tomar posesión | | | | | Sí |

![Permisos especiales que forman cada permiso básico de NTFS](../imagenes/recursos/permisos/permisos_especiales_ntfs.png)

*Permisos especiales (filas) incluidos en cada permiso básico (columnas). La columna **Mostrar el contenido de las carpetas** solo existe para carpetas.*

> **Importante:** **Modificar** y **Control total** se diferencian solo en tres permisos: **eliminar subcarpetas y archivos**, **cambiar permisos** y **tomar posesión**. Un usuario con **Modificar** puede borrar y escribir, pero no puede cambiar quién tiene acceso. Por eso lo habitual es dar **Modificar** y reservar **Control total** a los administradores.

> **Nota:** **Recorrer carpeta** permite **atravesar** una carpeta para llegar a otra de dentro **sin poder ver su contenido**. Es lo que permite que un usuario llegue a `C:\Clase\Entregas` aunque no tenga permiso de listar `C:\Clase`.

> **Nota:** El esquema incluye una fila más, **Sincronizar**, que está marcada en todos los permisos básicos. Permite que un programa espere a que un archivo termine de usarse y se usa en copias de seguridad; en la interfaz no se muestra entre los 13 permisos especiales.

Los permisos especiales se ven y editan en **Opciones avanzadas** (apartado 12.4), y en `icacls` tienen sus propias siglas (apartado 12.7).

### 12.3. Cómo decide Windows: el orden de evaluación

Cuando un usuario intenta acceder, Windows recorre las ACE **en un orden fijo** (el orden canónico):

| Orden | Tipo de entrada |
|:-:|---|
| 1 | **Denegar explícito** (puesto directamente en el objeto) |
| 2 | **Permitir explícito** |
| 3 | **Denegar heredado** (llegado de la carpeta superior) |
| 4 | **Permitir heredado** |

Dos consecuencias prácticas, que sorprenden la primera vez:

- Un **Denegar explícito** gana siempre a un **Permitir**.
- Un **Permitir explícito** gana a un **Denegar heredado**. Es decir, se puede dar acceso a un archivo concreto aunque la carpeta superior lo deniegue, **poniendo el permiso directamente** en el archivo.

Y el cálculo del permiso efectivo de un usuario es:

```mermaid
flowchart TB
    A["Se toman las ACE que afectan al usuario<br/>(a él o a CUALQUIERA de sus grupos)"] --> B["Se SUMAN todos los permisos<br/>concedidos (Permitir)"]
    B --> C["Se RESTAN los permisos<br/>denegados (Denegar)"]
    C --> D["Lo que queda es el<br/>PERMISO EFECTIVO"]
```

> **Advertencia:** Evita los **Denegar**. Son difíciles de depurar y a veces dan resultados inesperados (por ejemplo, denegar a `Todos` bloquea también a los administradores). Es mejor **no conceder** el permiso que **denegarlo**: lo que no se concede ya está prohibido.

Windows tiene una herramienta para ver el resultado final sin hacer la cuenta a mano: la pestaña **Acceso efectivo** (apartado siguiente).

### 12.4. Permisos desde el Explorador

Los permisos se consultan y modifican en las **Propiedades** de la carpeta o archivo, pestaña **Seguridad**.

> **Captura 05-27** · `imagenes/capturas/tema05/05-27_pestana_seguridad.png`
>
> **Cómo obtenerla:** crea una carpeta `C:\Datos`. Haz clic derecho sobre ella, elige **Propiedades** y abre la pestaña **Seguridad**.
>
> **Debe verse:** la lista de **Nombres de grupos o usuarios** (SYSTEM, Administradores, Usuarios, Usuarios autenticados) y, debajo, los **Permisos** del elemento seleccionado, con las casillas **Permitir** y **Denegar**.

Para cambiarlos hay dos botones: **Editar** (permisos básicos, de uso sencillo) y **Opciones avanzadas** (herencia, propietario, permisos especiales y acceso efectivo).

**Editar los permisos básicos, paso a paso:**

1. Pulsa **Editar...**
2. Pulsa **Agregar...**, escribe el nombre del grupo (`Alumnos`), pulsa **Comprobar nombres** y **Aceptar**.
3. Con el grupo seleccionado, marca en **Permitir** los permisos que quieras.
4. Pulsa **Aplicar** y **Aceptar**.

> **Captura 05-28** · `imagenes/capturas/tema05/05-28_editar_permisos.png`
>
> **Cómo obtenerla:** en la pestaña **Seguridad** de `C:\Datos`, pulsa **Editar...** y después **Agregar...**
>
> **Debe verse:** el cuadro **Permisos de Datos** con la lista de usuarios y grupos, y las casillas de **Permitir** y **Denegar** de **Control total**, **Modificar**, **Lectura y ejecución**, **Mostrar el contenido de la carpeta**, **Lectura** y **Escritura**.

**Opciones avanzadas** da acceso a todo lo demás:

> **Captura 05-29** · `imagenes/capturas/tema05/05-29_opciones_avanzadas_seguridad.png`
>
> **Cómo obtenerla:** en la pestaña **Seguridad** de `C:\Datos`, pulsa **Opciones avanzadas**.
>
> **Debe verse:** el **Propietario** de la carpeta, la lista de entradas de permiso con las columnas **Tipo**, **Entidad de seguridad**, **Acceso**, **Heredada de** y **Se aplica a**, y los botones **Deshabilitar herencia** y **Agregar**.

La columna **Heredada de** indica si el permiso se ha **recibido de la carpeta superior** (y de cuál) o se ha puesto directamente en esta (**Ninguno**). La columna **Se aplica a** concreta si afecta a la carpeta, a sus subcarpetas, a sus archivos o a todo.

La pestaña **Acceso efectivo** calcula los permisos que tendría **cualquier usuario o grupo** sobre la carpeta, sumando todas sus pertenencias, **sin tener que iniciar sesión con esa cuenta**. Es la mejor herramienta para depurar.

> **Captura 05-30** · `imagenes/capturas/tema05/05-30_acceso_efectivo.png`
>
> **Cómo obtenerla:** en **Opciones avanzadas de seguridad**, abre la pestaña **Acceso efectivo**, pulsa **Seleccione un usuario**, escribe `ana`, **Comprobar nombres**, **Aceptar** y **Ver acceso efectivo**.
>
> **Debe verse:** la lista de permisos especiales con una marca verde en los que `ana` tiene y una cruz roja en los que no, y el nombre de la cuenta en la parte superior.

> **Nota:** **Acceso efectivo** no tiene en cuenta los **permisos de recurso compartido** ni los derechos de usuario (apartado 10), solo los permisos NTFS.

### 12.5. Herencia

Por defecto, cualquier archivo o carpeta nuevo **hereda** los permisos de la carpeta que lo contiene. Se cambia un permiso arriba y se propaga hacia abajo. En la lista, los permisos heredados aparecen en **gris** (no se pueden editar desde ahí, solo desde la carpeta de origen).

Al **añadir** un permiso a una carpeta se elige a qué se **aplica**:

| Se aplica a | Efecto |
|---|---|
| **Solo esta carpeta** | No llega a su contenido. |
| **Esta carpeta, subcarpetas y archivos** | Es lo habitual. En `icacls`: `(OI)(CI)`. |
| **Esta carpeta y subcarpetas** | No llega a los archivos. En `icacls`: `(CI)`. |
| **Esta carpeta y archivos** | No llega a las subcarpetas. En `icacls`: `(OI)`. |
| **Solo subcarpetas y archivos** | No afecta a la carpeta en sí. En `icacls`: `(OI)(CI)(IO)`. |
| **Solo subcarpetas** | Solo a las carpetas de dentro, no a los archivos ni a la propia carpeta. En `icacls`: `(CI)(IO)`. |
| **Solo archivos** | Solo a los archivos de dentro. En `icacls`: `(OI)(IO)`. |

Por ejemplo, para que un usuario pueda leer los archivos de una carpeta pero no los de sus subcarpetas, se le concede el permiso con **Esta carpeta y archivos**.

Para romper la herencia hay que **deshabilitarla** en **Opciones avanzadas**. Windows pregunta qué hacer con los permisos heredados:

| Opción | Efecto |
|---|---|
| **Convertir los permisos heredados en permisos explícitos** | Se **copian** a la carpeta como propios. El acceso no cambia al principio, y se pueden quitar uno a uno. |
| **Quitar todos los permisos heredados** | Se **eliminan**. La carpeta queda **sin permisos** hasta que se añadan, y se pierde el acceso (incluido el tuyo, salvo que seas propietario). |

> **Captura 05-31** · `imagenes/capturas/tema05/05-31_deshabilitar_herencia.png`
>
> **Cómo obtenerla:** en **Opciones avanzadas de seguridad** de `C:\Datos`, pulsa **Deshabilitar herencia**.
>
> **Debe verse:** el cuadro **Bloquear herencia** con las dos opciones: **Convertir los permisos heredados en permisos explícitos en este objeto** y **Quitar todos los permisos heredados de este objeto**.

> **Advertencia:** Quitar todos los permisos heredados sin añadir antes otros deja la carpeta inaccesible. Solo el propietario y el sistema pueden arreglarlo. Es el error más habitual en esta práctica. Elige **Convertir** y quita después lo que sobre.

### 12.6. Propietario y toma de posesión

El **propietario** de un objeto es quien lo creó (o quien tomó posesión de él). Tiene un privilegio único: **siempre puede cambiar los permisos**, aunque la ACL no le conceda nada.

Se consulta en **Opciones avanzadas > Propietario**, o con PowerShell:

```powershell
(Get-Acl C:\Datos).Owner
```

**Tomar posesión** es hacerse propietario. Se necesita cuando una carpeta ha quedado inaccesible (por ejemplo, el perfil de un usuario borrado). Un administrador puede hacerlo porque tiene el derecho **Tomar posesión de archivos y otros objetos** (apartado 10):

```powershell
takeown /f C:\Datos /r /d s
icacls C:\Datos /setowner "Administradores" /t
icacls C:\Datos /grant "Administradores:(OI)(CI)F" /t
```

| Comando | Descripción |
|---|---|
| `takeown /f ruta` | Hace propietario al usuario actual (o al grupo `Administradores`, si se es administrador). |
| `/r` | Recursivo: también el contenido. |
| `/d s` | Responde **sí** a la pregunta de dar permiso de lectura de carpetas sin acceso. |
| `icacls ruta /setowner nombre` | Pone propietario concreto. |

> **Nota:** Los archivos de Windows pertenecen a **TrustedInstaller** (apartado 2.5). No tomes posesión de ellos sin un motivo muy claro: es lo que protege el sistema.

### 12.7. icacls

`icacls` (*Integrity Control Access Control Lists*) muestra y modifica los permisos desde la consola. Sustituye a los antiguos `cacls` y `xcacls`. Se ejecuta como administrador.

```powershell
icacls C:\Datos
```

La salida muestra una línea por cada ACE:

```text
C:\Datos BUILTIN\Administradores:(I)(OI)(CI)(F)
         NT AUTHORITY\SYSTEM:(I)(OI)(CI)(F)
         BUILTIN\Usuarios:(I)(OI)(CI)(RX)
         NT AUTHORITY\Usuarios autenticados:(I)(M)
```

| Elemento | Significado |
|---|---|
| `(I)` | Permiso **heredado** de la carpeta superior. |
| `(OI)` | *Object Inherit*: lo heredan los **archivos** que haya dentro. |
| `(CI)` | *Container Inherit*: lo heredan las **subcarpetas**. |
| `(IO)` | *Inherit Only*: solo se hereda, no se aplica a esta carpeta. |
| `(NP)` | *No Propagate*: se hereda un solo nivel. |

Permisos simples:

| Código | Permiso |
|:-:|---|
| `F` | Control total |
| `M` | Modificar |
| `RX` | Lectura y ejecución |
| `R` | Solo lectura |
| `W` | Solo escritura |
| `D` | Eliminar |

Permisos especiales (para lo que no cubren los anteriores):

| Código | Permiso especial |
|:-:|---|
| `RD` | Mostrar carpeta o leer datos |
| `WD` | Crear archivos o escribir datos |
| `AD` | Crear carpetas o anexar datos |
| `X` | Recorrer carpeta o ejecutar archivo |
| `RA` / `WA` | Leer / escribir atributos |
| `REA` / `WEA` | Leer / escribir atributos extendidos |
| `DC` | Eliminar subcarpetas y archivos |
| `DE` | Eliminar |
| `RC` | Permisos de lectura |
| `WDAC` | Cambiar permisos |
| `WO` | Tomar posesión |
| `S` | Sincronizar |

> **Captura 05-32** · `imagenes/capturas/tema05/05-32_icacls.png`
>
> **Cómo obtenerla:** abre PowerShell como administrador, crea `C:\Datos` con `New-Item -ItemType Directory C:\Datos` y ejecuta `icacls C:\Datos`.
>
> **Debe verse:** las entradas de `Administradores`, `SYSTEM`, `Usuarios` y `Usuarios autenticados` con sus códigos.

Las operaciones más habituales:

```powershell
icacls C:\Datos /grant "ana:(OI)(CI)M"
icacls C:\Datos /grant "Alumnos:(OI)(CI)RX"
icacls C:\Datos /deny "luis:(OI)(CI)W"
icacls C:\Datos /remove "ana"
icacls C:\Datos /inheritance:d
icacls C:\Datos /inheritance:r
icacls C:\Datos /reset /T
```

| Opción | Descripción |
|---|---|
| `/grant usuario:permisos` | **Añade** permisos a los que ya tiene la entrada. |
| `/grant:r usuario:permisos` | **Sustituye** los permisos de esa entrada por los indicados. |
| `/deny usuario:permisos` | Añade una entrada de **Denegar**. |
| `/remove usuario` | Quita todas las entradas del usuario (permitir y denegar). |
| `/inheritance:d` | **Deshabilita** la herencia **copiando** los permisos heredados como explícitos. |
| `/inheritance:r` | **Quita** los permisos heredados. |
| `/inheritance:e` | **Habilita** la herencia. |
| `/reset` | Vuelve a los permisos heredados por defecto. |
| `/setowner nombre` | Cambia el propietario. |
| `/T` | Aplica la operación también a subcarpetas y archivos. |
| `/C` | Continúa aunque haya errores. |
| `/save archivo` y `/restore archivo` | Guardan y restauran las ACL en un archivo (copia de seguridad de permisos). |

> **Importante:** Para que un permiso en una **carpeta** llegue a lo que hay dentro, hay que indicar `(OI)(CI)`. Sin ellos se aplica **solo a la carpeta**, no a sus archivos ni a sus subcarpetas.

> **Importante:** `/grant` **añade**, y `/grant:r` **reemplaza**. Si un usuario ya tiene `M` y se quiere dejar en solo lectura, `/grant ana:R` no quita el `M`: hay que usar `/grant:r ana:(OI)(CI)R`.

Un ejemplo completo: una carpeta `C:\Datos` donde el grupo `Alumnos` solo lee, el grupo `Profesores` modifica y nadie más entra.

```powershell
icacls C:\Datos /inheritance:d
icacls C:\Datos /remove "Usuarios" "Usuarios autenticados"
icacls C:\Datos /grant "Profesores:(OI)(CI)M" "Alumnos:(OI)(CI)RX"
icacls C:\Datos
```

El primer comando separa la carpeta de la herencia **conservando** los permisos, el segundo quita los grupos generales y el tercero concede permisos a los dos grupos. El último muestra el resultado.

Una **copia de seguridad de los permisos** de una carpeta y su restauración:

```powershell
icacls C:\Datos /save C:\permisos_datos.txt /T
icacls C:\ /restore C:\permisos_datos.txt
```

### 12.8. Get-Acl y Set-Acl

Los cmdlets `Get-Acl` y `Set-Acl` trabajan con la ACL como un **objeto** de PowerShell. Son más verbosos que `icacls`, pero útiles en scripts avanzados.

Para **leer** los permisos:

```powershell
(Get-Acl C:\Datos).Access | Format-Table IdentityReference, FileSystemRights, AccessControlType, IsInherited -AutoSize
```

| Columna | Descripción |
|---|---|
| `IdentityReference` | A quién se aplica. |
| `FileSystemRights` | Los permisos. |
| `AccessControlType` | `Allow` (permitir) o `Deny` (denegar). |
| `IsInherited` | Si es heredado. |

Para **añadir** un permiso, se crea una regla (ACE), se añade a la ACL y se **escribe** de nuevo la ACL:

```powershell
$acl = Get-Acl C:\Datos
$regla = New-Object System.Security.AccessControl.FileSystemAccessRule("Alumnos", "ReadAndExecute", "ContainerInherit,ObjectInherit", "None", "Allow")
$acl.AddAccessRule($regla)
Set-Acl -Path C:\Datos -AclObject $acl
```

| Argumento de la regla | Descripción |
|---|---|
| `"Alumnos"` | Usuario o grupo. |
| `"ReadAndExecute"` | Permiso (`Modify`, `FullControl`, `Read`, `Write`, `ReadAndExecute`…). |
| `"ContainerInherit,ObjectInherit"` | Herencia: subcarpetas y archivos (equivale a `(OI)(CI)`). |
| `"None"` | Propagación (`None` es lo normal). |
| `"Allow"` o `"Deny"` | Tipo de entrada. |

> **Nota:** Es habitual **copiar los permisos** de una carpeta a otra con `Get-Acl C:\Origen | Set-Acl C:\Destino`.

### 12.9. Copiar y mover archivos

Los permisos de un archivo cambian según lo que se haga con él:

| Operación | Permisos que tiene el archivo después |
|---|---|
| **Copiar** (en cualquier destino) | Heredará los de la **carpeta de destino**. El archivo copiado es nuevo, y quien lo copia es su **propietario**. |
| **Mover dentro del mismo volumen** | **Conserva** sus permisos originales (en realidad, solo cambia su ubicación en la tabla del sistema de archivos). |
| **Mover a otro volumen** | Se copia y se borra el original, así que hereda los **del destino**. |

> **Advertencia:** Mover una carpeta confidencial dentro del mismo volumen **no la protege** con los permisos de la carpeta de destino: conserva los suyos. Para forzar la herencia del destino, ejecuta `icacls ruta /reset /T` después de moverla.

> **Nota:** Copiar con `robocopy` (tema 8) puede **conservar los permisos** con la opción `/SEC` o `/COPYALL`. El Explorador no lo hace.

### 12.10. Permisos por defecto de las carpetas nuevas

Cuando se crea una carpeta nueva en la raíz de `C:` (como `C:\Datos`), **hereda los permisos de `C:\`**, que son:

| Entidad | Permisos | Se aplica a |
|---|---|---|
| **SYSTEM** | Control total | Todo |
| **Administradores** | Control total | Todo |
| **Usuarios autenticados** | **Modificar** | Subcarpetas y archivos (**no** a `C:\` en sí) |
| **Usuarios** | Lectura y ejecución | Esta carpeta, subcarpetas y archivos |

> **Importante:** Por eso, cualquier usuario que haya iniciado sesión **puede escribir** en una carpeta nueva creada en `C:\`. Si la carpeta debe ser privada, hay que **cambiar la herencia** y quitar a `Usuarios` y `Usuarios autenticados`, como en el ejemplo del apartado 12.7. Es el primer ajuste que se hace en cualquier carpeta compartida.

Los **directorios personales** de `C:\Users` tienen permisos propios: solo el **propietario**, `SYSTEM` y `Administradores`. Por eso un usuario estándar no puede entrar en la carpeta personal de otro, pero un administrador sí.

### 12.11. Comparación con Linux

Se compara con el modelo de permisos de Linux (apunte 28 del curso de Linux):

| Aspecto | Linux (`chmod`, `chown`) | Windows NTFS (`icacls`) |
|---|---|---|
| Modelo básico | Tres bloques: **propietario**, **grupo**, **otros**, con `rwx` | **Lista de entradas** (ACE) de cualquier longitud |
| Quién puede tener permisos | Un propietario, un grupo y «el resto» | **Cualquier número** de usuarios y grupos |
| Permisos | `r`, `w`, `x` | 13 permisos especiales agrupados en 5 básicos |
| Denegar | No existe (solo no conceder) | **Existe** (y prevalece) |
| Herencia | No (salvo permisos especiales como `setgid` o las ACL por defecto) | **Sí**, automática |
| Cambiar permisos | `chmod`, `setfacl` | `icacls`, pestaña Seguridad |
| Cambiar propietario | `chown` (solo `root`) | `takeown`, `icacls /setowner` |
| Ver permisos | `ls -l`, `getfacl` | `icacls`, `Get-Acl` |
| Máscara por defecto | `umask` | Heredada de la carpeta superior |
| El administrador | `root` ignora los permisos | `Administradores` **no** ignora los permisos, pero puede tomar posesión |

> **Importante:** En Windows, un **administrador no puede leer automáticamente** cualquier archivo: si la ACL se lo niega, tiene que **tomar posesión** y darse permiso. En Linux, `root` ignora los permisos. Es una diferencia de modelo.

---

## 13. Receta: dar acceso a una carpeta a un grupo

Este es el procedimiento **estándar** y el que se debe seguir siempre que haya que dar acceso a varias personas a una carpeta. Funciona igual en una empresa que en el aula.

1. **Crear el grupo** de acceso (`Alumnos`, `Profesores`).
2. **Añadir** a las personas al grupo.
3. **Crear la carpeta** y **romper la herencia** convirtiendo los permisos en explícitos.
4. **Quitar** los grupos genéricos (`Usuarios`, `Usuarios autenticados`).
5. **Conceder** a cada grupo solo el permiso que necesita, con `(OI)(CI)`.
6. **Comprobar** con **Acceso efectivo** o con `icacls`.
7. **Probar** de verdad con `runas /user:ana cmd`.
8. Si la carpeta se comparte por red, **dar Control total a Usuarios autenticados en el recurso compartido** y dejar el control a NTFS.

En comandos, para una carpeta `C:\Clase` donde los `Profesores` modifican y los `Alumnos` solo leen:

```powershell
net localgroup Profesores /add
net localgroup Alumnos /add
net localgroup Profesores luis /add
net localgroup Alumnos ana /add
New-Item -ItemType Directory -Path C:\Clase
icacls C:\Clase /inheritance:d
icacls C:\Clase /remove "Usuarios" "Usuarios autenticados"
icacls C:\Clase /grant "Profesores:(OI)(CI)M" "Alumnos:(OI)(CI)RX"
icacls C:\Clase
```

> **Importante:** Los permisos se dan a **grupos**, nunca a personas sueltas. Cuando alguien llega o se va, se le añade o quita del grupo, y no hay que tocar ningún permiso de ninguna carpeta.

---

## 14. Diagnóstico: «Acceso denegado»

Cuando un usuario no puede acceder a algo, no se prueba al azar. Se revisa en orden:

| Paso | Qué comprobar | Cómo |
|:-:|---|---|
| 1 | ¿Es **la cuenta correcta**? | `whoami`. Un error típico es estar con otra cuenta en la consola. |
| 2 | ¿Está **en el grupo** al que se dio el permiso? | `net user ana` o `whoami /groups`. |
| 3 | ¿Ha **cerrado sesión y vuelto a entrar** tras añadirlo al grupo? | El token solo se actualiza al iniciar sesión (apartado 1.3). |
| 4 | ¿Qué **permisos NTFS** tiene la carpeta? | `icacls ruta`, o la pestaña **Acceso efectivo**. |
| 5 | ¿Hay un **Denegar** que lo bloquee? | Buscar entradas de **Denegar** en `icacls` (`(DENY)`). |
| 6 | ¿Se puede **llegar** a la carpeta? | Hace falta **Recorrer carpeta** en las carpetas superiores. |
| 7 | ¿Es un **recurso compartido**? | Los permisos de recurso se combinan con los NTFS: gana el más restrictivo. |
| 8 | ¿Falta un **derecho** de inicio de sesión? | `secpol.msc` > **Asignación de derechos de usuario** (apartado 10). |
| 9 | ¿Es el **UAC**? Un administrador sin elevar tiene el token filtrado. | Abrir la consola **como administrador** (apartado 7). |
| 10 | ¿Está el archivo **en uso** o **protegido** por el sistema? | **Monitor de recursos**. Puede ser de `TrustedInstaller`. |

> **Captura 05-33** · `imagenes/capturas/tema05/05-33_acceso_denegado.png`
>
> **Cómo obtenerla:** con una cuenta estándar (por ejemplo, con `runas /user:ana cmd`), intenta escribir en una carpeta donde solo tenga lectura: `echo prueba > C:\Clase\Material\a.txt`.
>
> **Debe verse:** el mensaje **Acceso denegado** (o **Access is denied**) en la consola.

Herramientas útiles para depurar: `icacls ruta`, `whoami /all`, la pestaña **Acceso efectivo**, y el **Visor de eventos**, que registra los accesos auditados.

---

## 15. Resumen de comandos

| Tarea | Comando |
|---|---|
| Ver mi usuario y SID | `whoami /user` |
| Ver mis grupos y nivel de integridad | `whoami /groups` |
| Ver mis privilegios | `whoami /priv` |
| Listar usuarios | `net user` o `Get-LocalUser` |
| Crear usuario | `net user ana abc123. /add` |
| Ver ficha de usuario | `net user ana` |
| Deshabilitar o habilitar usuario | `net user ana /active:no` o `/active:yes` |
| Caducar cuenta | `net user ana /expires:30/06/2027` |
| Limitar horario | `net user ana /times:L-V,08:00-15:00` |
| Eliminar usuario | `net user ana /delete` |
| Crear grupo | `net localgroup Alumnos /add` |
| Añadir usuario a un grupo | `net localgroup Alumnos ana /add` |
| Ver miembros de un grupo | `net localgroup Alumnos` |
| Ver política de contraseñas | `net accounts` |
| Ejecutar como otro usuario | `runas /user:ana cmd` |
| Ver sesiones | `quser` |
| Cerrar una sesión | `logoff ID` |
| Ver permisos de una carpeta | `icacls C:\Datos` |
| Dar permiso | `icacls C:\Datos /grant "Alumnos:(OI)(CI)RX"` |
| Cortar herencia conservando permisos | `icacls C:\Datos /inheritance:d` |
| Quitar un usuario o grupo de la ACL | `icacls C:\Datos /remove "Usuarios"` |
| Restablecer permisos heredados | `icacls C:\Datos /reset /T` |
| Tomar posesión | `takeown /f C:\Datos /r /d s` |
| Ver propietario | `(Get-Acl C:\Datos).Owner` |
| Ver la ACL como objeto | `(Get-Acl C:\Datos).Access` |

---

## 16. Glosario

| Término | Definición |
|---|---|
| **ACE** | *Access Control Entry*. Una entrada de la ACL: a quién, qué, permitir o denegar, y herencia. |
| **ACL / DACL** | Lista de control de acceso: el conjunto de ACE que decide quién accede a un objeto. |
| **Acceso efectivo** | El resultado final de sumar y restar todos los permisos que afectan a un usuario. |
| **Autenticación** | Comprobar quién es el usuario (inicio de sesión). |
| **Autorización** | Comprobar qué puede hacer el usuario con un recurso. |
| **Cuenta local** | Cuenta que existe solo en un equipo. |
| **Derecho de usuario** | Permiso del sistema (apagar, cambiar la hora, iniciar sesión local), no ligado a un objeto. |
| **Elevar** | Pasar un programa de token filtrado a token completo, con la aceptación del UAC. |
| **Grupo** | Conjunto de cuentas al que se dan permisos. |
| **Herencia** | Propagación de permisos de una carpeta a lo que contiene. |
| **LSASS** | Proceso del sistema que autentica a los usuarios. |
| **Nivel de integridad** | Etiqueta (bajo, medio, alto, sistema) que limita lo que un proceso puede modificar. |
| **Perfil** | Carpeta del usuario (`C:\Users\...`) y su parte del registro. |
| **Privilegio** | Capacidad de realizar una acción del sistema, almacenada en el token. |
| **Propietario** | Quien siempre puede cambiar los permisos de un objeto. |
| **RID** | Último número de un SID; identifica la cuenta dentro de un equipo. |
| **SAM** | *Security Account Manager*. Base de datos de las cuentas locales. |
| **SID** | *Security Identifier*. Identificador único de una cuenta o grupo. |
| **Token de acceso** | «Pase» creado al iniciar sesión, con usuario, grupos y privilegios. |
| **UAC** | Control de cuentas de usuario: pide confirmación antes de usar privilegios de administrador. |
