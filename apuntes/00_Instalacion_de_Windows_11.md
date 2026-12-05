# Instalación de Windows 11: creación de la plantilla

## Índice

1. [Qué vamos a crear](#1-qué-vamos-a-crear)
2. [Crear la máquina virtual](#2-crear-la-máquina-virtual)
   - [Nombre, carpeta e imagen ISO](#21-nombre-carpeta-e-imagen-iso)
   - [Memoria, procesadores y firmware](#22-memoria-procesadores-y-firmware)
   - [Disco duro y red](#23-disco-duro-y-red)
3. [Instalar Windows 11](#3-instalar-windows-11)
   - [Idioma y teclado](#31-idioma-y-teclado)
   - [Opción de instalación y licencia](#32-opción-de-instalación-y-licencia)
   - [Disco y copia de archivos](#33-disco-y-copia-de-archivos)
4. [Configuración inicial](#4-configuración-inicial)
   - [País y teclado](#41-país-y-teclado)
   - [Sin conexión a Internet](#42-sin-conexión-a-internet)
   - [Usuario y contraseña](#43-usuario-y-contraseña)
   - [Privacidad](#44-privacidad)
   - [El primer escritorio](#45-el-primer-escritorio)
5. [Configuraciones adicionales](#5-configuraciones-adicionales)
   - [Desactivar las actualizaciones automáticas](#51-desactivar-las-actualizaciones-automáticas)
   - [Desactivar Cortana y las búsquedas en la web](#52-desactivar-cortana-y-las-búsquedas-en-la-web)
   - [Reducir los efectos visuales](#53-reducir-los-efectos-visuales)
   - [Instalar las Guest Additions de VirtualBox](#54-instalar-las-guest-additions-de-virtualbox)
6. [Permitir el ping desde fuera: el cortafuegos](#6-permitir-el-ping-desde-fuera-el-cortafuegos)
   - [Por qué no responde al ping](#61-por-qué-no-responde-al-ping)
   - [Desactivar el cortafuegos de un perfil](#62-desactivar-el-cortafuegos-de-un-perfil)

---

## 1. Qué vamos a crear

Este tema es la **primera práctica** del curso: se prepara una máquina virtual con **Windows 11** que servirá de **plantilla**. Una plantilla es una máquina ya instalada y configurada que se guarda tal cual está y de la que después se parte, o se hacen copias, para cada práctica. Así no hay que repetir la instalación cada vez.

Se instala la **ISO de evaluación de Windows 11 Enterprise**, que Microsoft ofrece de forma gratuita en su Centro de evaluación y funciona **90 días** sin clave de producto. Para un laboratorio es suficiente, y no hace falta ninguna licencia.

Se trabaja con **VirtualBox**, un programa que crea ordenadores virtuales dentro del ordenador real (el **anfitrión**). La máquina virtual se comporta como un equipo independiente, con su propio disco, memoria y red, pero se guarda en archivos del anfitrión.

> **Nota:** La instalación se explica de forma resumida: los pasos son los mismos que en cualquier instalación de Windows y se centran en lo que importa para el laboratorio. Al final se añaden ajustes que mejoran el rendimiento de la máquina virtual.

---

## 2. Crear la máquina virtual

### 2.1. Nombre, carpeta e imagen ISO

En VirtualBox se pulsa **Nueva** (*New*) y se rellena el asistente:

| Campo | Qué poner |
|---|---|
| **Nombre** (*Name*) | Un nombre descriptivo. El curso usa `WIN11-PRO-01` en todas las tareas. |
| **Carpeta** (*Folder*) | La carpeta del anfitrión donde se guardarán los archivos de la máquina. Debe tener espacio libre suficiente. |
| **Imagen ISO** (*ISO Image*) | El archivo `.iso` descargado de Windows 11 Enterprise Evaluation. |
| **Edición, Tipo y Versión** | VirtualBox los rellena solo al reconocer la ISO: *Microsoft Windows* y *Windows 11 (64-bit)*. |
| **Skip Unattended Installation** | **Marcada.** |

Una **ISO** es un archivo que contiene una copia exacta de un disco de instalación; VirtualBox la presenta a la máquina como si fuera un DVD insertado.

La casilla **Skip Unattended Installation** evita que VirtualBox instale Windows por su cuenta. Se omite para hacer la instalación **a mano** y ver cada pantalla, que es lo que se quiere aprender.

### 2.2. Memoria, procesadores y firmware

En la pantalla **Hardware** se configura:

| Ajuste | Valor | Por qué |
|---|---|---|
| **Memoria base** | **4096 MB** (4 GiB) | Es el mínimo que exige Windows 11. Si el anfitrión tiene poca memoria, con 3 GiB puede ir tirando. |
| **Procesadores** | **2** | Windows 11 necesita al menos dos núcleos. |
| **Enable EFI (special OSes only)** | **Marcada** | Imprescindible para instalar Windows 11. |

**EFI** (también llamado **UEFI**) es el firmware moderno que arranca el equipo y sustituye a la antigua BIOS. Windows 11 solo se instala en equipos con firmware UEFI; si no se marca esta casilla, el instalador no arranca o se queja del hardware.

### 2.3. Disco duro y red

En la pantalla del disco duro virtual se crea un disco nuevo de **100 GiB**. Con tamaño **asignado dinámicamente**, el archivo del anfitrión ocupa solo el espacio realmente usado y crece a medida que se llena, hasta el máximo indicado.

La **red** se configura después. En un primer momento se dejan **todos los adaptadores de red desactivados** (**Configuración > Red**, desmarcando **Habilitar adaptador de red** en cada uno): así la instalación no intenta conectarse a Internet.

---

## 3. Instalar Windows 11

Se inicia la máquina con el botón **Iniciar**. VirtualBox arranca desde la ISO y aparece el asistente de instalación de Windows 11.

### 3.1. Idioma y teclado

La primera pantalla pide la **configuración de idioma**: se elige **Español (España, internacional)** tanto para el idioma de instalación como para el formato de hora y moneda. Se pulsa **Siguiente**. La siguiente pantalla pide la **distribución del teclado**: **Español**.

![Seleccionar configuración de idioma](../imagenes/capturas/tema00/000.png)

*Captura 000. Idioma de instalación y formato de hora y moneda.*

![Seleccionar configuración de teclado](../imagenes/capturas/tema00/001.png)

*Captura 001. Teclado o método de entrada: Español.*

### 3.2. Opción de instalación y licencia

En **Seleccionar opción de configuración** se deja **Instalar Windows 11** y se marca la casilla que **acepta que se elimine todo**, incluidos archivos, aplicaciones y configuración. En una máquina nueva el disco está vacío, así que no se pierde nada.

![Seleccionar opción de configuración](../imagenes/capturas/tema00/002.png)

*Captura 002. Instalar Windows 11 y aceptar que se elimine el contenido del disco.*

Después se aceptan los **términos de licencia**: es el contrato entre Microsoft y quien usa el software. Sin aceptarlos no se puede continuar.

![Términos de licencia](../imagenes/capturas/tema00/003.png)

*Captura 003. Términos de licencia y avisos aplicables.*

> **Nota:** En los instaladores más antiguos, esta decisión se llama **Personalizada: instalar solo Windows** (frente a **Actualización**, que conserva archivos y solo funciona desde dentro de Windows). Es la opción que corresponde a una instalación limpia.

### 3.3. Disco y copia de archivos

La pantalla **Seleccionar ubicación para instalar Windows 11** muestra los discos disponibles. Con un disco virtual nuevo aparece un único **Disco 0 con espacio sin asignar**, de 100 GB. Se deja seleccionado, para que Windows use **todo el disco duro**, y se pulsa **Siguiente**.

![Seleccionar ubicación](../imagenes/capturas/tema00/004.png)

*Captura 004. El disco virtual sin asignar. El instalador creará las particiones por sí mismo.*

Windows crea solo las particiones que necesita (arranque, reservada, sistema y recuperación). Cómo son y para qué sirve cada una se explica en el tema 2.

La pantalla **Listo para instalar** resume lo que se va a hacer: la edición que se instala y que **no se mantiene nada**. Se pulsa **Instalar**.

![Listo para instalar](../imagenes/capturas/tema00/005.png)

*Captura 005. Resumen: Windows 11 Enterprise Evaluation y no mantener nada.*

Empieza entonces la **copia de archivos**. El equipo se **reinicia varias veces** por sí solo y el proceso puede tardar un rato.

![Instalando Windows 11](../imagenes/capturas/tema00/006.png)

*Captura 006. Instalando Windows 11: porcentaje completado.*

> **Importante:** Si durante los reinicios aparece *Press any key to boot from CD or DVD...*, **no pulses ninguna tecla**: así arranca desde el disco, ya instalado, y no vuelve a iniciar el instalador.

---

## 4. Configuración inicial

Al terminar la copia comienza la **primera configuración** (también llamada **OOBE**, *Out-Of-Box Experience*): una serie de pantallas a pantalla completa donde se indican la región, el teclado, la red y el usuario.

### 4.1. País y teclado

Se elige **España** como país o región y **Español** como distribución del teclado. Cuando pregunta si se quiere agregar una **segunda distribución de teclado**, se pulsa **Omitir**: no hace falta.

![País o región](../imagenes/capturas/tema00/007.png)

*Captura 007. País o región: España.*

![Distribución del teclado](../imagenes/capturas/tema00/008.png)

*Captura 008. Distribución del teclado: Español.*

![Segunda distribución de teclado](../imagenes/capturas/tema00/009.png)

*Captura 009. No se agrega una segunda distribución: Omitir.*

### 4.2. Sin conexión a Internet

En la pantalla **Vamos a conectarte a una red**, la máquina tiene todos los adaptadores de red desactivados y **no tiene Internet**. Windows 11 intenta obligar a conectarse, así que hay que indicarle que no hay conexión: se pulsa **No tengo Internet**.

![Vamos a conectarte a una red](../imagenes/capturas/tema00/010.png)

*Captura 010. Pantalla de red: No tengo Internet, abajo, junto a Siguiente.*

Aparece entonces la pantalla **Conéctese ahora para empezar rápidamente en el dispositivo**, que insiste en conectarse. Se pulsa **Continuar con la configuración limitada**. Hay que hacerlo en **dos pantallas** antes de poder seguir con la instalación.

> **Importante:** Sin conexión, Windows se instala con una **cuenta local** (un usuario que solo existe en este equipo), en lugar de una cuenta Microsoft. Para un laboratorio es lo más cómodo: no necesita correo ni conexión.

### 4.3. Usuario y contraseña

En **¿Quién va a usar este equipo?** se escribe el nombre del usuario local. En el curso se usa `admin`, aunque la captura se hizo con el nombre `usuario`.

![¿Quién va a usar este equipo?](../imagenes/capturas/tema00/011.png)

*Captura 011. Nombre del usuario local.*

A continuación pide una **contraseña**. En el curso se usa siempre `abc123.` (solo en máquinas de laboratorio) y se confirma en la pantalla siguiente. El botón del ojo permite ver lo escrito.

![Crear una contraseña](../imagenes/capturas/tema00/012.png)

*Captura 012. Contraseña del laboratorio.*

![Confirmar la contraseña](../imagenes/capturas/tema00/013.png)

*Captura 013. Confirmación de la contraseña.*

> **Nota:** Se puede crear el usuario **sin contraseña**: así Windows no hace las **preguntas de seguridad** para recuperarla, que son tediosas en una práctica. Si se pone contraseña y pide preguntas de seguridad, se responde con cualquier texto.

### 4.4. Privacidad

Windows pregunta varias veces qué datos puede enviar a Microsoft. Para un laboratorio se **desactiva todo lo posible**, y cada pantalla se acepta con **Aceptar** tras elegir la opción menos intrusiva:

| Pantalla | Opción |
|---|---|
| **Permitir que Microsoft y las aplicaciones usen tu ubicación** | **No** |
| **Encontrar mi dispositivo** | **No** |
| **Enviar datos de diagnóstico a Microsoft** | **Solo obligatorios** |
| **Mejorar las entradas manuscritas y la escritura** | **No** |
| **Obtener experiencias personalizadas gracias a los datos de diagnóstico** | **No** |
| **Permitir que las aplicaciones usen el id. de publicidad** | **No** |

![Ubicación](../imagenes/capturas/tema00/014.png)

*Captura 014. Ubicación: No.*

![Encontrar mi dispositivo](../imagenes/capturas/tema00/015.png)

*Captura 015. Encontrar mi dispositivo: No.*

![Datos de diagnóstico](../imagenes/capturas/tema00/016.png)

*Captura 016. Datos de diagnóstico: Solo obligatorios.*

![Entradas manuscritas](../imagenes/capturas/tema00/017.png)

*Captura 017. Entradas manuscritas y escritura: No.*

![Experiencias personalizadas](../imagenes/capturas/tema00/018.png)

*Captura 018. Experiencias personalizadas: No.*

### 4.5. El primer escritorio

Cuando acaba la configuración, aparece el **escritorio de Windows 11** por primera vez. En la esquina inferior derecha hay una **marca de agua** con el texto *Windows 11 Enterprise Evaluation*, la validez de la licencia (**90 días**) y el número de compilación.

![Escritorio de Windows 11](../imagenes/capturas/tema00/019.png)

*Captura 019. Primer escritorio. En el recuadro rojo, la marca de agua de la edición de evaluación.*

Como la máquina no tiene conexión a Internet, Windows **no puede activarse**. Cuando la licencia de evaluación caduca, o si la instalación no está activada, la marca de agua indica que la licencia ha expirado, y **el equipo se apaga solo cada hora** que está encendido. En un laboratorio no supone ningún problema: basta con volver a encender la máquina.

---

## 5. Configuraciones adicionales

Estos ajustes **optimizan y mejoran el rendimiento** de las máquinas virtuales. Se hacen una sola vez, en la plantilla, y se aplican solo en el laboratorio.

### 5.1. Desactivar las actualizaciones automáticas

Windows se actualiza solo en segundo plano, lo que consume procesador, disco y red, y reinicia el equipo cuando menos conviene. Para evitarlo se usa una **directiva de grupo local**, un ajuste de configuración del sistema que se edita con la herramienta `gpedit.msc`.

1. Se escribe `gpedit.msc` en el buscador de Inicio (o en `Win + R`) y se abre el **Editor de directivas de grupo local**.
2. Se navega a **Configuración del equipo > Plantillas administrativas > Componentes de Windows > Windows Update > Administrar la experiencia del usuario final**.
3. Se abre la directiva **Configurar Actualizaciones automáticas**, se marca **Deshabilitada** y se pulsa **Aplicar** y **Aceptar**.

![Configurar Actualizaciones automáticas](../imagenes/capturas/tema00/020.png)

*Captura 020. La directiva Configurar Actualizaciones automáticas con la opción Deshabilitada.*

Con esta directiva deshabilitada, las actualizaciones disponibles **no se instalan solas**: hay que descargarlas e instalarlas **manualmente**, buscando **Windows Update** desde el menú Inicio.

> **Advertencia:** Solo en máquinas de laboratorio. En un equipo real **no se desactivan** las actualizaciones: se quedaría sin parches de seguridad. Además, `gpedit.msc` no existe en Windows 11 Home (más sobre directivas locales en el tema 7).

### 5.2. Desactivar Cortana y las búsquedas en la web

El buscador de aplicaciones de Windows usa **Cortana**, el asistente de Microsoft. Aunque solo se quiera ejecutar una aplicación local, Cortana puede ponerse a **buscar en la red** aplicaciones parecidas, lo que hace que el resultado **tarde mucho** en aparecer. Lo mejor es desactivarlo, con otra directiva en `gpedit.msc`:

1. Se abre `gpedit.msc` y se navega a **Configuración del equipo > Plantillas administrativas > Componentes de Windows > Buscar**.
2. En **Permitir el uso de Cortana**, se marca **Deshabilitada**.
3. En **No permitir búsquedas en la Web**, se marca **Habilitada**.

![Directivas de Buscar](../imagenes/capturas/tema00/021.png)

*Captura 021. Carpeta Buscar: Permitir el uso de Cortana, Deshabilitada; No permitir búsquedas en la Web, Habilitada.*

### 5.3. Reducir los efectos visuales

Windows emplea muchos recursos en la **presentación visual** (animaciones, sombras, transparencias). En una máquina virtual no aportan nada y la hacen más lenta, así que se desactivan:

1. Se escribe `sysdm.cpl` en `Win + R` (o se busca **Ver la configuración avanzada del sistema**).
2. En la pestaña **Opciones avanzadas**, apartado **Rendimiento**, se pulsa **Configuración...**
3. En **Efectos visuales**, se elige **Ajustar para obtener el mejor rendimiento** y se pulsa **Aceptar**.

![Opciones de rendimiento](../imagenes/capturas/tema00/022.png)

*Captura 022. Propiedades del sistema y Opciones de rendimiento con la opción de mejor rendimiento.*

> **Nota:** Esta opción desmarca todos los efectos. Si se prefiere un punto intermedio, se elige **Personalizar** y se desmarcan solo las animaciones y las transparencias.

### 5.4. Instalar las Guest Additions de VirtualBox

Las **Guest Additions** son un conjunto de controladores y utilidades que se instalan **dentro** del Windows invitado. Mejoran el rendimiento gráfico, ajustan la resolución de la pantalla al tamaño de la ventana y permiten funciones como el portapapeles compartido, las carpetas compartidas y un ratón integrado sin tener que «capturarlo».

1. En la ventana de la máquina virtual, se abre el menú **Dispositivos** y se elige **Insertar imagen de CD de las «Guest Additions»...**
2. En Windows, se abre el **Explorador de archivos** y se entra en la **unidad de CD** (normalmente `D:`).
3. Se ejecuta `VBoxWindowsAdditions-amd64`.
4. En el asistente, se pulsa **Next** (bienvenida), **Next** (carpeta de destino), se dejan los componentes marcados y se pulsa **Install**.
5. Cuando Windows pregunta **¿Desea instalar este software de dispositivo?** (de *Oracle Corporation*), se marca **Siempre confiar en el software de «Oracle Corporation»** y se pulsa **Instalar**.
6. Al final se deja marcada la opción **Reboot now** y se pulsa **Finish** para reiniciar.

![Unidad de CD de las Guest Additions](../imagenes/capturas/tema00/023.png)

*Captura 023. Contenido de la unidad D:. Se ejecuta VBoxWindowsAdditions-amd64.*

> **Nota:** `amd64` indica la versión para procesadores de 64 bits, que es la que corresponde a Windows 11. Existen también versiones `x86` (32 bits) y `arm64`.

---

## 6. Permitir el ping desde fuera: el cortafuegos

Una vez instalada la máquina, lo primero que suele probarse es hacerle `ping` desde otro equipo, y **falla**. No es un fallo de red: es el **cortafuegos de Windows** (*Windows Defender Firewall*), que lo bloquea. Este apartado explica por qué ocurre y cómo desactivarlo desde la interfaz gráfica para un perfil de red.

### 6.1. Por qué no responde al ping

El `ping` envía un mensaje **ICMP de petición de eco** (*echo request*) y espera respuesta. En Windows, la regla de entrada que permite esa petición viene **deshabilitada** por defecto, de modo que el equipo no responde. Además, el cortafuegos aplica reglas distintas según el **perfil de red** de la conexión:

| Perfil | Cuándo se aplica |
|---|---|
| **Dominio** | Equipo unido a un dominio de empresa. |
| **Privado** | Redes de confianza (casa, laboratorio). |
| **Público** | Redes no confiables. Es el que Windows asigna a una red nueva si no se le indica otro; el más restrictivo. |

Además, el perfil depende de la red a la que esté conectada la máquina: el cortafuegos aplica las reglas del perfil que Windows asigna a cada conexión. Para comprobar con qué perfil trabaja el equipo, se puede usar `Get-NetConnectionProfile`, que muestra el campo `NetworkCategory` (`Public` o `Private`) de cada interfaz.

### 6.2. Desactivar el cortafuegos de un perfil

Hay que ser **administrador**. Desde el **Panel de control**, que muestra los perfiles Privado y Público en una sola pantalla:

1. Se pulsa `Win + R`, se escribe `firewall.cpl` y Intro.
2. En el panel de la izquierda, se pulsa **Activar o desactivar Firewall de Windows Defender**.
3. En **Configuración de red privada**, se marca **Desactivar Firewall de Windows Defender (no recomendado)**.
4. Si la red está en perfil **Público**, se hace lo mismo en **Configuración de red pública**. Se pulsa **Aceptar**.

![Personalizar configuración del firewall](../imagenes/capturas/tema00/024.png)

*Captura 024. Personalizar configuración: el cortafuegos desactivado en los perfiles privado y público.*

> **Advertencia:** Con esto quedan permitidas **todas** las conexiones entrantes en **todas** las interfaces que usen el perfil. Hazlo solo en un equipo de laboratorio y en una red aislada, y vuelve a activarlo al terminar la práctica.
