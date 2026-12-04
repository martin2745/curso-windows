# El escritorio de Windows 11

## Índice

1. [Elementos del escritorio](#1-elementos-del-escritorio)
2. [El menú Inicio](#2-el-menú-inicio)
   - [Estructura](#21-estructura)
   - [El menú de usuario avanzado (Win + X)](#22-el-menú-de-usuario-avanzado-win--x)
3. [La barra de tareas](#3-la-barra-de-tareas)
4. [Configuración rápida y notificaciones](#4-configuración-rápida-y-notificaciones)
5. [Organizar ventanas y escritorios](#5-organizar-ventanas-y-escritorios)
   - [Snap Layouts](#51-snap-layouts)
   - [Escritorios virtuales y Vista de tareas](#52-escritorios-virtuales-y-vista-de-tareas)
6. [Configuración frente a Panel de control](#6-configuración-frente-a-panel-de-control)
   - [Dos herramientas para lo mismo](#61-dos-herramientas-para-lo-mismo)
   - [Abrir cualquier página de Configuración desde la consola](#62-abrir-cualquier-página-de-configuración-desde-la-consola)
7. [Personalización](#7-personalización)
8. [Accesibilidad](#8-accesibilidad)
9. [Chuleta de atajos de teclado](#9-chuleta-de-atajos-de-teclado)
10. [Cómo hacer capturas de pantalla para los apuntes](#10-cómo-hacer-capturas-de-pantalla-para-los-apuntes)

---

## 1. Elementos del escritorio

El **escritorio** es la pantalla principal de Windows: la superficie donde se trabaja con ventanas, archivos y programas. Windows 11 mantiene los mismos elementos que sus predecesores, pero con una **interfaz rediseñada**: esquinas redondeadas, iconos centrados en la barra de tareas y menús más sencillos.

```mermaid
flowchart TB
    subgraph E["Pantalla"]
        direction TB
        A["Fondo de escritorio<br/>iconos, accesos directos y Papelera"]
        B["Ventanas de los programas abiertos"]
        subgraph T["Barra de tareas (parte inferior)"]
            direction LR
            T1["Inicio"] --- T2["Búsqueda"] --- T3["Vista de tareas"] --- T4["Programas fijados<br/>y abiertos"] --- T5["Área de notificación<br/>y reloj"]
        end
    end
```

| Elemento | Descripción |
|---|---|
| **Fondo** | Imagen o color de la pantalla. Sobre él se colocan iconos y accesos directos. |
| **Iconos** | Representan archivos, carpetas y programas. Por defecto solo está la **Papelera de reciclaje**. |
| **Menú Inicio** | Punto de partida para abrir programas, buscar y apagar el equipo. |
| **Barra de tareas** | Muestra los programas fijados y los abiertos, y da acceso al área de notificación. |
| **Área de notificación** | Zona de la derecha con la hora, el volumen, la red y los iconos de los programas en segundo plano. |

> **Nota:** Un **acceso directo** es un archivo (`.lnk`) que apunta a otro programa o carpeta. Se reconoce por la flecha en la esquina del icono. Eliminarlo no borra el programa original.

---

## 2. El menú Inicio

### 2.1. Estructura

El menú Inicio se abre con la tecla `Win` (la del logotipo de Windows) o con el botón **Inicio** de la barra de tareas. Tiene tres zonas:

| Zona | Contenido |
|---|---|
| **Fijado** | Cuadrícula de aplicaciones elegidas por el usuario. Se pueden fijar y desfijar con clic derecho. |
| **Recomendado** | Archivos recientes y aplicaciones recién instaladas. Se puede reducir o desactivar en Configuración. |
| **Barra inferior** | Nombre del usuario (con las opciones de cuenta) y el botón de **Energía** (suspender, apagar, reiniciar). |

El botón **Todas las aplicaciones** muestra la lista alfabética completa. También se puede **escribir directamente** al abrir el menú para buscar aplicaciones, archivos y configuración.

> **Captura 06-01** · `imagenes/capturas/tema06/06-01_menu_inicio.png`
>
> **Cómo obtenerla:** pulsa la tecla `Win` una vez.
>
> **Debe verse:** el menú Inicio con las zonas **Fijado**, **Recomendado**, el cuadro de búsqueda arriba y el nombre de usuario y el botón de energía abajo.

> **Captura 06-02** · `imagenes/capturas/tema06/06-02_todas_las_aplicaciones.png`
>
> **Cómo obtenerla:** abre el menú Inicio y pulsa **Todas las aplicaciones**.
>
> **Debe verse:** la lista alfabética de aplicaciones instaladas.

Un truco útil para el administrador: al buscar un programa desde Inicio, pulsa `Ctrl + Shift + Enter` en lugar de `Intro` para **abrirlo como administrador**.

### 2.2. El menú de usuario avanzado (Win + X)

Al hacer **clic derecho en el botón Inicio** (o pulsar `Win + X`) aparece un menú con accesos directos a las herramientas de administración. Es el atajo que más se usa durante el curso.

> **Captura 06-03** · `imagenes/capturas/tema06/06-03_menu_win_x.png`
>
> **Cómo obtenerla:** pulsa `Win + X`.
>
> **Debe verse:** el menú con entradas como **Aplicaciones instaladas**, **Opciones de energía**, **Visor de eventos**, **Sistema**, **Administrador de dispositivos**, **Administración de discos**, **Terminal**, **Terminal (administrador)**, **Administrador de tareas**, **Configuración**, **Explorador de archivos** y **Ejecutar**.

| Entrada | Se usa en el tema |
|---|---|
| Administración de discos | 3 |
| Administrador de dispositivos | 4 y 10 |
| Visor de eventos | 12 |
| Administración de equipos | 8 y 9 |
| Terminal (administrador) | Todos los de línea de comandos |
| Administrador de tareas | 12 |

> **Nota:** En el menú aparece **Terminal** o **Windows PowerShell**, según la compilación. Se abre con `Win + X` y después `I` (normal) o `A` (administrador).

---

## 3. La barra de tareas

La barra de tareas es la franja inferior de la pantalla. Muestra los **programas fijados** y los **que están abiertos** (con una raya bajo el icono). Por defecto los iconos están **centrados**, pero se pueden alinear a la izquierda como en versiones anteriores.

Operaciones habituales:

| Operación | Cómo se hace |
|---|---|
| **Fijar** un programa | Clic derecho sobre el icono en Inicio o sobre el programa abierto > **Anclar a la barra de tareas**. |
| **Cambiar de ventana** | Clic en el icono; si hay varias ventanas, aparece una vista previa de cada una. |
| **Abrir otra ventana del mismo programa** | Clic central (rueda del ratón) sobre el icono, o `Shift` + clic. |
| **Lista de accesos** (*jump list*) | Clic derecho sobre el icono: muestra archivos recientes y tareas frecuentes. |
| **Mostrar el escritorio** | Clic en el extremo derecho de la barra, o `Win + D`. |

Las opciones de la barra se encuentran en **Configuración > Personalización > Barra de tareas**.

> **Captura 06-04** · `imagenes/capturas/tema06/06-04_config_barra_tareas.png`
>
> **Cómo obtenerla:** haz clic derecho en un espacio vacío de la barra de tareas y elige **Configuración de la barra de tareas**. También: **Configuración** (`Win + I`) > **Personalización** > **Barra de tareas**.
>
> **Debe verse:** los interruptores de los elementos (Búsqueda, Vista de tareas, Widgets) y el apartado **Comportamientos de la barra de tareas** con la **Alineación de la barra de tareas** (Centro o Izquierda).

> **Nota:** El botón **Widgets** y el cuadro de búsqueda se pueden quitar de la barra para dejarla más limpia. En un equipo de aula es habitual dejar solo **Inicio**, **Explorador** y **Terminal**.

---

## 4. Configuración rápida y notificaciones

En el extremo derecho de la barra de tareas hay dos paneles que se abren al hacer clic sobre los iconos de la derecha o con atajos de teclado.

| Panel | Atajo | Contenido |
|---|---|---|
| **Configuración rápida** | `Win + A` | Interruptores de Wi-Fi, Bluetooth, modo avión, ahorro de batería y accesibilidad, y controles de volumen y brillo. |
| **Notificaciones y calendario** | `Win + N` | Lista de notificaciones recibidas y calendario del mes. |

> **Captura 06-05** · `imagenes/capturas/tema06/06-05_configuracion_rapida.png`
>
> **Cómo obtenerla:** pulsa `Win + A`.
>
> **Debe verse:** el panel con los mosaicos de **Wi-Fi**, **Bluetooth**, **Modo avión**, **Accesibilidad** y los deslizadores de **volumen** y **brillo**.

> **Captura 06-06** · `imagenes/capturas/tema06/06-06_notificaciones.png`
>
> **Cómo obtenerla:** pulsa `Win + N`.
>
> **Debe verse:** el centro de notificaciones y, debajo o al lado, el calendario del mes actual.

El modo **No molestar** (o **Concentración**) silencia las notificaciones. Se activa desde el centro de notificaciones y es útil durante un examen o una presentación.

Para cambiar qué aplicaciones pueden notificar: **Configuración > Sistema > Notificaciones**.

---

## 5. Organizar ventanas y escritorios

### 5.1. Snap Layouts

**Snap** coloca una ventana ocupando una parte de la pantalla, de forma que se puedan ver dos o más a la vez. Hay tres formas de usarlo:

| Forma | Cómo |
|---|---|
| **Arrastrar** | Arrastra la ventana hasta el borde izquierdo o derecho (mitad de pantalla) o hasta una esquina (cuarto de pantalla). |
| **Teclado** | `Win + ←` o `Win + →` ajustan la ventana a la izquierda o a la derecha. `Win + ↑` la maximiza y `Win + ↓` la restaura o minimiza. |
| **Snap Layouts** | Coloca el ratón sobre el botón **Maximizar** (o pulsa `Win + Z`) y elige una distribución del cuadro que aparece. |

> **Captura 06-07** · `imagenes/capturas/tema06/06-07_snap_layouts.png`
>
> **Cómo obtenerla:** con una ventana abierta (por ejemplo, el Explorador), pasa el ratón unos segundos sobre su botón **Maximizar** (el cuadrado, arriba a la derecha) o pulsa `Win + Z`.
>
> **Debe verse:** el desplegable con las distribuciones de ventanas (dos columnas, tres columnas, cuadrícula) y cada zona resaltada.

Al ajustar una ventana, Windows ofrece **rellenar** el resto de la pantalla con otra de las ventanas abiertas. A un grupo de ventanas ajustadas se le llama **grupo de Snap**; se recupera pasando el ratón sobre el icono del programa en la barra de tareas.

### 5.2. Escritorios virtuales y Vista de tareas

Los **escritorios virtuales** son varias «pantallas» independientes en el mismo monitor, cada una con sus propias ventanas. Sirven para separar tareas: uno para el trabajo, otro para las consultas, otro para las pruebas del laboratorio.

La **Vista de tareas** (`Win + Tab`) muestra todas las ventanas abiertas y la barra de escritorios virtuales en la parte inferior.

| Acción | Atajo |
|---|---|
| Abrir la Vista de tareas | `Win + Tab` (o el botón de la barra de tareas) |
| Crear un escritorio nuevo | `Win + Ctrl + D` |
| Cambiar al escritorio anterior o siguiente | `Win + Ctrl + ←` o `Win + Ctrl + →` |
| Cerrar el escritorio actual | `Win + Ctrl + F4` |
| Cambiar entre ventanas (sin Vista de tareas) | `Alt + Tab` |

> **Captura 06-08** · `imagenes/capturas/tema06/06-08_vista_tareas.png`
>
> **Cómo obtenerla:** abre dos o tres ventanas, pulsa `Win + Ctrl + D` para crear un escritorio nuevo y después `Win + Tab`.
>
> **Debe verse:** las ventanas del escritorio actual y, en la parte inferior, las miniaturas **Escritorio 1** y **Escritorio 2**.

> **Nota:** Al cerrar un escritorio virtual, sus ventanas **no se cierran**: pasan al escritorio anterior. Y al reiniciar, los escritorios virtuales se conservan, pero hay que volver a abrir los programas.

---

## 6. Configuración frente a Panel de control

### 6.1. Dos herramientas para lo mismo

Windows 11 tiene dos lugares donde cambiar ajustes:

| | **Configuración** | **Panel de control** |
|---|---|---|
| Estilo | Moderno, con buscador y páginas guiadas | Clásico, heredado de Windows 95 |
| Atajo | `Win + I` | `Win + R`, `control` |
| Estado | Es el destino de todos los cambios nuevos | Se mantiene, pero Microsoft traslada sus funciones a Configuración |
| Cobertura | La mayoría de ajustes de uso diario | Opciones avanzadas que aún no se han migrado |

> **Captura 06-09** · `imagenes/capturas/tema06/06-09_configuracion.png`
>
> **Cómo obtenerla:** pulsa `Win + I`.
>
> **Debe verse:** la ventana de **Configuración** con el cuadro de búsqueda, el menú lateral (Sistema, Bluetooth y dispositivos, Red e Internet, Personalización, Aplicaciones, Cuentas, Hora e idioma, Juegos, Accesibilidad, Privacidad y seguridad, Windows Update) y la pantalla de inicio con los datos del equipo.

> **Captura 06-10** · `imagenes/capturas/tema06/06-10_panel_control.png`
>
> **Cómo obtenerla:** pulsa `Win + R`, escribe `control` y pulsa Intro. En el desplegable **Ver por**, elige **Iconos grandes**.
>
> **Debe verse:** el Panel de control con sus iconos clásicos (Herramientas de Windows, Opciones de energía, Programas y características, Centro de redes y recursos compartidos…).

Muchos applets del Panel de control tienen un **comando directo**, muy útil para llegar rápido o desde un guion:

| Comando (`Win + R`) | Abre |
|---|---|
| `appwiz.cpl` | Programas y características (desinstalar programas) |
| `ncpa.cpl` | Conexiones de red (adaptadores) |
| `powercfg.cpl` | Opciones de energía |
| `sysdm.cpl` | Propiedades del sistema (nombre del equipo, protección del sistema) |
| `inetcpl.cpl` | Opciones de Internet |
| `timedate.cpl` | Fecha y hora |
| `intl.cpl` | Región |
| `main.cpl` | Propiedades del ratón |
| `mmsys.cpl` | Sonido |
| `desk.cpl` | Pantalla (abre Configuración) |
| `firewall.cpl` | Firewall de Windows Defender |

### 6.2. Abrir cualquier página de Configuración desde la consola

Cada página de **Configuración** tiene una **dirección** que empieza por `ms-settings:`. Se puede abrir desde `Win + R`, desde PowerShell o desde un guion:

```powershell
Start-Process ms-settings:about
Start-Process ms-settings:windowsupdate
Start-Process ms-settings:network
```

`Start-Process` abre el recurso con el programa asociado; en este caso, la aplicación Configuración.

| Dirección | Página |
|---|---|
| `ms-settings:about` | Sistema > Acerca de |
| `ms-settings:windowsupdate` | Windows Update |
| `ms-settings:network` | Red e Internet |
| `ms-settings:personalization-background` | Personalización > Fondo |
| `ms-settings:yourinfo` | Cuentas > Tu información |
| `ms-settings:recovery` | Sistema > Recuperación |
| `ms-settings:storagesense` | Sistema > Almacenamiento |

> **Nota:** Las direcciones `ms-settings:` están documentadas por Microsoft y se mantienen estables entre versiones. Algunas páginas concretas pueden cambiar de ubicación en versiones nuevas, pero la dirección suele seguir funcionando.

---

## 7. Personalización

Las opciones están en **Configuración > Personalización**:

| Apartado | Qué permite |
|---|---|
| **Fondo** | Imagen, color sólido, presentación de diapositivas o Windows Spotlight (imágenes de Microsoft). |
| **Colores** | Modo claro u oscuro y color de énfasis. |
| **Temas** | Conjuntos de fondo, colores y sonidos. |
| **Pantalla de bloqueo** | Imagen y datos que se muestran antes de iniciar sesión. |
| **Inicio** | Qué muestra el menú Inicio (recomendados, carpetas junto al botón de energía). |
| **Barra de tareas** | Elementos y alineación. |
| **Fuentes** | Tipos de letra instalados. |

> **Captura 06-11** · `imagenes/capturas/tema06/06-11_personalizacion.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Personalización**. Para cambiar al modo oscuro: **Colores > Elige tu modo**.
>
> **Debe verse:** la vista previa del tema actual y la lista de apartados (Fondo, Colores, Temas, Pantalla de bloqueo, Inicio, Barra de tareas…).

> **Recuerda:** Si Windows **no está activado** (tema 1), la personalización aparece bloqueada con el aviso *Activa Windows para personalizar tu equipo*. Es una de las limitaciones de una copia sin activar.

---

## 8. Accesibilidad

**Configuración > Accesibilidad** reúne las funciones que facilitan el uso a personas con dificultades visuales, auditivas, motoras o cognitivas. Para un técnico, conocerlas también es útil por el servicio de soporte.

| Categoría | Funciones | Atajo |
|---|---|---|
| **Visión** | Tamaño del texto, **Lupa**, contraste alto, filtros de color, tamaño del puntero | Lupa: `Win + +` (y `Win + Esc` para salir) |
| **Visión** | **Narrador** (lector de pantalla) | `Win + Ctrl + Intro` |
| **Audición** | Subtítulos en directo, audio mono, alertas visuales | `Win + Ctrl + L` (subtítulos en directo) |
| **Interacción** | **Teclado en pantalla**, **Acceso por voz**, control con la mirada | `Win + Ctrl + O` (teclado en pantalla) |
| **Teclado** | **Teclas especiales** (pulsar `Shift` cinco veces activa las teclas especiales) | Cinco pulsaciones de `Shift` |

> **Captura 06-12** · `imagenes/capturas/tema06/06-12_accesibilidad.png`
>
> **Cómo obtenerla:** abre **Configuración** (`Win + I`) y ve a **Accesibilidad**. En inglés: *Settings > Accessibility*.
>
> **Debe verse:** las secciones **Visión** (Tamaño del texto, Efectos visuales, Puntero del mouse, Lupa, Filtros de color, Temas de contraste, Narrador), **Audición** e **Interacción**.

> **Nota:** El cuadro de aviso que aparece al pulsar `Shift` cinco veces es una de las consultas más frecuentes en soporte («se me ha puesto un mensaje raro»). Es la función de **Teclas especiales** y se desactiva en **Accesibilidad > Teclado**.

---

## 9. Chuleta de atajos de teclado

Los atajos de teclado ahorran mucho tiempo. En esta tabla están los que se usan en el curso, agrupados por tarea.

**Sistema y ventanas**

| Atajo | Acción |
|---|---|
| `Win` | Abrir el menú Inicio |
| `Win + D` | Mostrar el escritorio |
| `Win + E` | Abrir el Explorador de archivos |
| `Win + R` | Abrir **Ejecutar** |
| `Win + I` | Abrir Configuración |
| `Win + X` | Menú de usuario avanzado |
| `Win + L` | Bloquear el equipo |
| `Win + Pausa` | Abrir **Sistema > Acerca de** |
| `Win + S` | Abrir la búsqueda |
| `Win + P` | Elegir la salida de pantalla (duplicar, extender) |
| `Win + A` | Configuración rápida |
| `Win + N` | Notificaciones y calendario |
| `Ctrl + Shift + Esc` | Abrir el Administrador de tareas |
| `Ctrl + Alt + Supr` | Pantalla de seguridad (bloquear, cambiar de usuario, cerrar sesión) |
| `Alt + F4` | Cerrar la ventana actual (o apagar si no hay ventanas) |

**Organización de ventanas**

| Atajo | Acción |
|---|---|
| `Alt + Tab` | Cambiar entre ventanas abiertas |
| `Win + Tab` | Vista de tareas |
| `Win + ← / →` | Ajustar la ventana a la izquierda o a la derecha |
| `Win + ↑ / ↓` | Maximizar o restaurar y minimizar |
| `Win + Z` | Snap Layouts |
| `Win + M` | Minimizar todas las ventanas |
| `Win + Ctrl + D` | Crear escritorio virtual |
| `Win + Ctrl + ← / →` | Cambiar de escritorio virtual |
| `Win + 1`, `Win + 2`… | Abrir o ir al programa fijado en esa posición de la barra |

**Capturas y portapapeles**

| Atajo | Acción |
|---|---|
| `Win + Shift + S` | Recorte de pantalla (rectángulo, ventana o pantalla completa) |
| `Impr Pant` | Copiar la pantalla al portapapeles (o abrir el recorte, según configuración) |
| `Win + Impr Pant` | Guardar la pantalla como archivo en **Imágenes > Capturas de pantalla** |
| `Win + V` | Historial del portapapeles |
| `Win + .` | Panel de emojis y símbolos |

**Línea de comandos**

| Atajo | Acción |
|---|---|
| `Win + X`, `I` | Abrir Terminal |
| `Win + X`, `A` | Abrir Terminal como administrador |
| `Ctrl + Shift + Intro` | Ejecutar como administrador (desde Inicio, Ejecutar o la búsqueda) |
| `Ctrl + C` / `Ctrl + V` | Copiar y pegar (en la Terminal actual también funcionan) |
| `F7` (en CMD) | Mostrar el historial de comandos de la sesión |

---

## 10. Cómo hacer capturas de pantalla para los apuntes

Durante el curso necesitas hacer muchas capturas. Estas son las formas más cómodas, de menos a más control:

| Método | Cómo | Dónde queda |
|---|---|---|
| **Recorte de pantalla** | `Win + Shift + S`, elegir el modo (rectángulo, ventana, pantalla completa) y seleccionar | En el portapapeles y en una notificación que abre la **Herramienta de recorte** para guardar |
| **Pantalla completa a archivo** | `Win + Impr Pant` | `C:\Users\<usuario>\Pictures\Screenshots` (**Imágenes > Capturas de pantalla**) |
| **Herramienta de recorte** | Buscar **Herramienta de recorte** en Inicio | Permite capturar con retardo y anotar |

> **Captura 06-13** · `imagenes/capturas/tema06/06-13_recorte.png`
>
> **Cómo obtenerla:** pulsa `Win + Shift + S`. Verás la barra del recorte en la parte superior de la pantalla.
>
> **Debe verse:** la pantalla atenuada y la barra con los iconos de recorte rectangular, de forma libre, de ventana y de pantalla completa.

Recomendaciones para que las capturas del curso queden homogéneas:

- Guarda cada captura con el **nombre que indica el recuadro** del apunte (por ejemplo, `06-03_menu_win_x.png`) en la carpeta `imagenes/capturas/temaNN/`.
- Usa formato **PNG** (sin pérdida de calidad en el texto).
- Haz la captura de la **ventana o zona** relevante, no de toda la pantalla, salvo que el escritorio sea lo que se muestra.
- En máquinas virtuales, captura **desde dentro** de Windows con estos atajos, no desde el anfitrión, para evitar bordes y reducir el tamaño.
- Antes de capturar, cierra datos personales (correos, nombres de usuario reales) o usa una cuenta de laboratorio.

> **Recuerda:** Si prefieres capturar con PowerShell, `Win + Impr Pant` es lo más rápido. Para ver dónde guarda las capturas: `Get-ChildItem "$env:USERPROFILE\Pictures\Screenshots"`.
