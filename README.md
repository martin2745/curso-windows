# Curso de Windows 11

<p align="center">
  <img alt="Windows 11" src="https://img.shields.io/badge/Windows-11-0078D4?style=for-the-badge&logo=windows11&logoColor=white">
  <img alt="Windows PowerShell 5.1" src="https://img.shields.io/badge/Windows%20PowerShell-5.1-5391FE?style=for-the-badge&logo=powershell&logoColor=white">
  <img alt="17 documentos de apuntes" src="https://img.shields.io/badge/apuntes-17-123a6b?style=for-the-badge">
  <img alt="Máquinas virtuales" src="https://img.shields.io/badge/laboratorio-VirtualBox-ff7a59?style=for-the-badge">
</p>

Apuntes, prácticas y laboratorios para aprender a **usar y administrar Windows 11**, desde la instalación hasta la automatización de tareas con **PowerShell**. Todo está escrito en Markdown para leerse directamente en GitHub, con ejemplos sobre una máquina virtual con Windows 11.

El curso se organiza en cinco partes:

| Parte | Qué contiene | Temas |
|---|---|:-:|
| [I. Fundamentos y laboratorio](#parte-i-fundamentos-y-laboratorio) | Windows como sistema propietario y montaje de la máquina virtual. | 1 a 2 |
| [II. Instalación y arranque](#parte-ii-instalación-y-arranque) | Discos, instalación de Windows 11, arranque y recuperación. | 3 a 5 |
| [III. Uso del entorno](#parte-iii-uso-del-entorno) | El escritorio y el Explorador de archivos. | 6 a 7 |
| [IV. Administración](#parte-iv-administración) | Usuarios, red, software, seguridad, copias y monitorización. | 8 a 12 |
| [V. Línea de comandos](#parte-v-línea-de-comandos) | CMD y scripting con PowerShell. | 13 a 17 |

> [!TIP]
> Los temas están numerados en el orden recomendado de estudio. Cada apartado indica cómo **llegar a la herramienta** (atajo de teclado, ruta de Configuración o comando) y marca con un recuadro **Captura** qué debe verse en pantalla.

> [!NOTE]
> Estado del curso: los 17 temas y sus tareas están disponibles. Las capturas de pantalla están marcadas en cada apunte (`Captura NN-MM`) con la forma de obtenerlas.

---

## Qué es Windows

**Windows** es el sistema operativo de Microsoft, un software **propietario** cuyo código fuente no es público. Nació en 1985 como una interfaz gráfica sobre MS-DOS y desde Windows XP (2001) se apoya en el núcleo **NT**, diseñado con multitarea real, usuarios con permisos y el sistema de archivos NTFS.

Es el sistema de escritorio más extendido y la base de la mayoría de los equipos de oficina, de los centros educativos y de muchas redes empresariales, normalmente gestionados con **Active Directory**. Conocerlo bien, y saber administrarlo tanto con la interfaz gráfica como con la línea de comandos, es una competencia básica para cualquier técnico de sistemas. En estos apuntes se trabaja con **Windows 11** y con **Windows PowerShell 5.1**, la versión que se incluye de serie en el sistema.

---

## Apuntes de Windows

### Parte I. Fundamentos y laboratorio

| | Documento | De qué trata | Estado |
|:-:|---|---|:-:|
| 01 | [Windows como sistema propietario](./apuntes/01_Windows_Como_Sistema_Propietario.md) | Software propietario y libre, licencias OEM, Retail y por volumen, activación, evolución hasta Windows 11, fin del soporte de Windows 10 y ediciones. | Disponible |
| 02 | [Montar el laboratorio: una máquina virtual con Windows 11](./apuntes/02_Laboratorio_Maquina_Virtual_Windows_11.md) | VirtualBox (instalación, creación de la VM con EFI, TPM y Secure Boot), modos de red, instantáneas, clonación, Guest Additions y `VBoxManage`. | Disponible |

### Parte II. Instalación y arranque

| | Documento | De qué trata | Estado |
|:-:|---|---|:-:|
| 03 | [Discos, particiones y sistemas de archivos](./apuntes/03_Discos_Particiones_y_Sistemas_de_Archivos.md) | MBR y GPT, BIOS y UEFI, particiones que crea Windows 11, NTFS, FAT32, exFAT y ReFS, y `diskpart`. | Disponible |
| 04 | [Instalación de Windows 11](./apuntes/04_Instalacion_de_Windows_11.md) | ISO oficial, fases de la instalación, cuenta Microsoft o local, tareas posteriores y arranque dual con Linux. | Disponible |
| 05 | [Arranque y recuperación](./apuntes/05_Arranque_y_Recuperacion.md) | UEFI, Windows Boot Manager y BCD, `msconfig`, modo seguro y entorno de recuperación (`bootrec`, `bcdedit`, `sfc` y `DISM`). | Disponible |

### Parte III. Uso del entorno

| | Documento | De qué trata | Estado |
|:-:|---|---|:-:|
| 06 | [El escritorio de Windows 11](./apuntes/06_El_Escritorio_de_Windows_11.md) | Menú Inicio, barra de tareas, Configuración rápida, Snap Layouts, escritorios virtuales y atajos de teclado. | Disponible |
| 07 | [El Explorador de archivos](./apuntes/07_El_Explorador_de_Archivos.md) | Interfaz, carpetas del sistema y perfil de usuario, bibliotecas, opciones de carpeta, búsqueda, compresión y OneDrive. | Disponible |

### Parte IV. Administración

| | Documento | De qué trata | Estado |
|:-:|---|---|:-:|
| 08 | [Usuarios, grupos y permisos](./apuntes/08_Usuarios_Grupos_y_Permisos.md) | SID y token de acceso, cuentas y grupos, `lusrmgr.msc`, `net user`, cmdlets y CSV, perfiles, UAC, directivas, derechos de usuario, permisos NTFS, `icacls`, `Get-Acl` y diagnóstico de «Acceso denegado». | Disponible |
| 09 | [Red y recursos compartidos](./apuntes/09_Red_y_Recursos_Compartidos.md) | Perfil de red, carpetas compartidas, permisos de recurso y NTFS, rutas UNC, `net use`, impresoras y cortafuegos. | Disponible |
| 10 | [Software, actualizaciones y seguridad](./apuntes/10_Software_Actualizaciones_y_Seguridad.md) | Microsoft Store y `winget`, Windows Update, Seguridad de Windows, BitLocker, TPM y Secure Boot. | Disponible |
| 11 | [Copias de seguridad y restauración](./apuntes/11_Copias_de_Seguridad_y_Restauracion.md) | Historial de archivos, imagen del sistema, puntos de restauración, Restablecer este PC y regla 3-2-1. | Disponible |
| 12 | [Monitorización](./apuntes/12_Monitorizacion.md) | Administrador de tareas, Monitor de recursos y de rendimiento, Visor de eventos y `msinfo32`. | Disponible |

### Parte V. Línea de comandos

| | Documento | De qué trata | Estado |
|:-:|---|---|:-:|
| 13 | [CMD](./apuntes/13_El_Simbolo_del_Sistema_CMD.md) | Windows Terminal, comandos de archivos, `robocopy`, redirecciones, variables, procesos, red, códigos de salida y lectura de `.bat`. | Disponible |
| 14 | [Introducción a PowerShell](./apuntes/14_Introduccion_a_PowerShell.md) | Cmdlets, ayuda, objetos y tubería, `Where-Object`, `Select-Object`, exportar datos, proveedores, módulos, política de ejecución y equivalencias con CMD y Linux. | Disponible |
| 15 | [Scripts en PowerShell](./apuntes/15_Scripts_en_PowerShell.md) | Crear y ejecutar guiones, variables y tipos, cadenas, operadores, `param`, entrada y salida, fechas, archivos y CSV. | Disponible |
| 16 | [Estructuras de control y funciones](./apuntes/16_Estructuras_de_Control_y_Funciones.md) | `if`, `switch`, arrays, tablas hash, bucles, menús, funciones avanzadas, ámbito y alta de usuarios desde un CSV. | Disponible |
| 17 | [Errores, módulos y automatización](./apuntes/17_Errores_Modulos_y_Programador_de_Tareas.md) | `try / catch`, registros, depuración, módulos propios, PowerShell Remoting y Programador de tareas (`Register-ScheduledTask`). | Disponible |

> [!NOTE]
> Se trabaja con **PowerShell** y no con archivos por lotes (`.bat`). Los guiones `.bat` solo se estudian lo imprescindible para poder leer los heredados, dentro del tema 13.

---

## Tareas de Windows

Cada tarea tiene el **enunciado** y la **solución** en documentos separados, igual que en el curso de Linux. Conviene intentarla primero y consultar la solución después. Cada uno de los 17 temas tiene al menos una tarea.

### Instalación y arranque

| | Tarea | Enunciado | Solución |
|:-:|---|:-:|:-:|
| 1.1 | Ficha técnica de Windows y análisis de licencias | [Ver](./apuntes/tareas/tarea1.1/1.1_tarea.md) | [Ver](./apuntes/tareas/tarea1.1/1.1_solucion.md) |
| 2.1 | Montar el laboratorio con VirtualBox | [Ver](./apuntes/tareas/tarea2.1/2.1_tarea.md) | [Ver](./apuntes/tareas/tarea2.1/2.1_solucion.md) |
| 3.1 | Práctica de particionado con diskpart y PowerShell | [Ver](./apuntes/tareas/tarea3.1/3.1_tarea.md) | [Ver](./apuntes/tareas/tarea3.1/3.1_solucion.md) |
| 4.1 | Instalación de Windows 11 y hoja de registro | [Ver](./apuntes/tareas/tarea4.1/4.1_tarea.md) | [Ver](./apuntes/tareas/tarea4.1/4.1_solucion.md) |
| 5.1 | Reparación del arranque y de los archivos del sistema | [Ver](./apuntes/tareas/tarea5.1/5.1_tarea.md) | [Ver](./apuntes/tareas/tarea5.1/5.1_solucion.md) |

### Administración

| | Tarea | Enunciado | Solución |
|:-:|---|:-:|:-:|
| 6.1 | Dominar el escritorio de Windows 11 | [Ver](./apuntes/tareas/tarea6.1/6.1_tarea.md) | [Ver](./apuntes/tareas/tarea6.1/6.1_solucion.md) |
| 7.1 | Trabajar con el Explorador de archivos | [Ver](./apuntes/tareas/tarea7.1/7.1_tarea.md) | [Ver](./apuntes/tareas/tarea7.1/7.1_solucion.md) |
| 8.1 | Usuarios, grupos y permisos NTFS | [Ver](./apuntes/tareas/tarea8.1/8.1_tarea.md) | [Ver](./apuntes/tareas/tarea8.1/8.1_solucion.md) |
| 8.2 | Permisos NTFS avanzados | [Ver](./apuntes/tareas/tarea8.2/8.2_tarea.md) | [Ver](./apuntes/tareas/tarea8.2/8.2_solucion.md) |
| 9.1 | Recursos compartidos entre dos equipos | [Ver](./apuntes/tareas/tarea9.1/9.1_tarea.md) | [Ver](./apuntes/tareas/tarea9.1/9.1_solucion.md) |
| 10.1 | Software, actualizaciones y seguridad | [Ver](./apuntes/tareas/tarea10.1/10.1_tarea.md) | [Ver](./apuntes/tareas/tarea10.1/10.1_solucion.md) |
| 11.1 | Copias de seguridad y restauración | [Ver](./apuntes/tareas/tarea11.1/11.1_tarea.md) | [Ver](./apuntes/tareas/tarea11.1/11.1_solucion.md) |
| 12.1 | Monitorización del sistema | [Ver](./apuntes/tareas/tarea12.1/12.1_tarea.md) | [Ver](./apuntes/tareas/tarea12.1/12.1_solucion.md) |

### Línea de comandos y PowerShell

| | Tarea | Enunciado | Solución |
|:-:|---|:-:|:-:|
| 13.1 | Administración básica desde CMD | [Ver](./apuntes/tareas/tarea13.1/13.1_tarea.md) | [Ver](./apuntes/tareas/tarea13.1/13.1_solucion.md) |
| 14.1 | Primeros pasos con PowerShell | [Ver](./apuntes/tareas/tarea14.1/14.1_tarea.md) | [Ver](./apuntes/tareas/tarea14.1/14.1_solucion.md) |
| 15.1 | Mi primer guion de administración | [Ver](./apuntes/tareas/tarea15.1/15.1_tarea.md) | [Ver](./apuntes/tareas/tarea15.1/15.1_solucion.md) |
| 16.1 | Estructuras de control y funciones | [Ver](./apuntes/tareas/tarea16.1/16.1_tarea.md) | [Ver](./apuntes/tareas/tarea16.1/16.1_solucion.md) |
| 17.1 | Errores, registros y tareas programadas | [Ver](./apuntes/tareas/tarea17.1/17.1_tarea.md) | [Ver](./apuntes/tareas/tarea17.1/17.1_solucion.md) |

---

## Cómo está organizado el repositorio

```mermaid
flowchart LR
    R(["curso-windows/"])

    R --> AP(["apuntes/"])
    R --> IMG(["imagenes/"])

    AP --> AP1["NN_Tema.md<br/>los apuntes, numerados"]
    AP --> AT(["tareas/tareaX.Y/"])
    AT --> AT1["X.Y_tarea.md<br/>enunciado"]
    AT --> AT2["X.Y_solucion.md<br/>solución"]
    AT --> AT3(["recursos/<br/>ficheros de apoyo"])

    IMG --> IMG1(["capturas/temaNN/<br/>capturas de cada tema"])
    IMG --> IMG2(["recursos/<br/>logotipos y esquemas"])
```

Las cajas redondeadas son carpetas; las rectangulares, documentos.

### Cómo están hechos los documentos

- Todos los apuntes abren con un **índice** enlazado y se dividen en apartados numerados, para poder citarlos con precisión («apartado 4.2 del documento 01»).
- Para cada herramienta se indica **cómo llegar a ella**: atajo de teclado (`Win + R`, `Win + X`), ruta en **Configuración** o comando, de modo que se pueda reproducir el paso y hacer la captura.
- Las **capturas** se marcan con un recuadro que indica el fichero de imagen, el camino para obtenerla y lo que debe verse. Se guardan en `imagenes/capturas/temaNN/` con el nombre `NN-MM_descripcion.png`.
- Las explicaciones se apoyan en **ejemplos reales** de PowerShell y de la interfaz gráfica, con la salida que se obtiene.
- Los avisos se distinguen por su tipo: **Nota**, **Importante**, **Advertencia** y **Recuerda**.
- Los conceptos que lo necesitan se acompañan de **diagramas** (Mermaid), que GitHub muestra directamente.
- Los nombres de menús se dan en **español**, con la equivalencia en inglés cuando conviene para localizar la opción en un sistema configurado en otro idioma.

---

## Agradecimientos

Los temas de PowerShell (14 a 17) toman como referencia los materiales del curso **Comandos e desenvolvemento de scripts en Bash e PowerShell** de FProfes (Platega), adaptados y ampliados a Windows 11. Se expresa el agradecimiento a sus autores.

---

## Autoría

© 2026-2027 **Martín Gil Blanco**.

| | |
|---|---|
| **Marcas citadas** | Windows, PowerShell, Hyper-V, BitLocker y OneDrive son marcas de Microsoft Corporation; VirtualBox, de Oracle Corporation; Linux, de Linus Torvalds. Este repositorio no está relacionado con ninguna de ellas ni cuenta con su respaldo. |
