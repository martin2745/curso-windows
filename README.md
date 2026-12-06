# Curso de Windows 11

<p align="center">
  <img alt="Logo de Windows" src="./imagenes/recursos/logo_windows.png" width="200">
</p>

<p align="center">
  <img alt="Windows 11" src="https://img.shields.io/badge/Windows-11-0078D4?style=for-the-badge&logo=windows11&logoColor=white">
  <img alt="Windows PowerShell 5.1" src="https://img.shields.io/badge/Windows%20PowerShell-5.1-5391FE?style=for-the-badge&logo=powershell&logoColor=white">
  <img alt="10 documentos de apuntes" src="https://img.shields.io/badge/apuntes-10-123a6b?style=for-the-badge">
  <img alt="Máquinas virtuales" src="https://img.shields.io/badge/laboratorio-VirtualBox-ff7a59?style=for-the-badge">
</p>

Apuntes, prácticas y laboratorios para aprender a **usar y administrar Windows 11**, desde la instalación hasta la automatización de tareas con **PowerShell**. Todo está escrito en Markdown para leerse directamente en GitHub, con ejemplos sobre una máquina virtual con Windows 11.

El curso se organiza en cuatro partes:

| Parte | Qué contiene | Temas |
|---|---|:-:|
| [I. Instalación, fundamentos e interfaz](#parte-i-instalación-fundamentos-e-interfaz) | Plantilla de Windows 11 en una máquina virtual, qué es Windows y manejo de la interfaz. | 0 a 2 |
| [II. Almacenamiento](#parte-ii-almacenamiento) | Discos, particiones, sistemas de archivos, RAID, Storage Spaces, almacenamiento en red y cuotas. | 3 y 4 |
| [III. Seguridad y administración](#parte-iii-seguridad-y-administración) | Usuarios, grupos, permisos NTFS, cifrado y gestión de equipos. | 5 a 7 |
| [IV. Línea de comandos](#parte-iv-línea-de-comandos) | CMD, PowerShell y scripts. | 8 y 9 |

> [!TIP]
> Los temas están numerados en el orden recomendado de estudio. Cada apartado indica cómo **llegar a la herramienta** (atajo de teclado, ruta de Configuración o comando) y marca con un recuadro **Captura** qué debe verse en pantalla.

> [!NOTE]
> Estado del curso: los 10 temas (del 00 al 09) y sus tareas están disponibles. El tema 00 incluye ya sus capturas reales (`imagenes/capturas/tema00/`); en los demás, las capturas siguen marcadas en el texto con la forma de obtenerlas. Los apuntes de RAID y de permisos NTFS incluyen diagramas en `imagenes/recursos/`.

---

## Qué es Windows

**Windows** es el sistema operativo de Microsoft, un software **propietario** cuyo código fuente no es público. Nació en 1985 como una interfaz gráfica sobre MS-DOS y desde Windows XP (2001) se apoya en el núcleo **NT**, diseñado con multitarea real, usuarios con permisos y el sistema de archivos NTFS.

Es el sistema de escritorio más extendido y la base de la mayoría de los equipos de oficina, de los centros educativos y de muchas redes empresariales, normalmente gestionados con **Active Directory**. Conocerlo bien, y saber administrarlo tanto con la interfaz gráfica como con la línea de comandos, es una competencia básica para cualquier técnico de sistemas. En estos apuntes se trabaja con **Windows 11** y con **Windows PowerShell 5.1**, la versión que se incluye de serie en el sistema.

---

## Apuntes de Windows

### Parte I. Instalación, fundamentos e interfaz

| | Documento | De qué trata | Estado |
|:-:|---|---|:-:|
| 00 | [Instalación de Windows 11: creación de la plantilla](./apuntes/00_Instalacion_de_Windows_11.md) | Creación de la plantilla en VirtualBox: máquina virtual, instalación, configuración inicial sin Internet, optimización con `gpedit.msc`, Guest Additions, instantánea y cortafuegos para permitir el ping. | Disponible |
| 01 | [Windows como sistema propietario](./apuntes/01_Windows_Como_Sistema_Propietario.md) | Software propietario y libre, licencias OEM, Retail y por volumen, activación, evolución hasta Windows 11, fin del soporte de Windows 10 y ediciones. | Disponible |
| 02 | [Interfaz de Windows 11 y Explorador de archivos](./apuntes/02_Interfaz_y_Explorador_de_Archivos.md) | Escritorio, menú Inicio y menú `Win + X`, Configuración, consolas `.msc`, Explorador, carpetas del sistema, perfil de usuario y variables de entorno (incluido `PATH`). | Disponible |

### Parte II. Almacenamiento

| | Documento | De qué trata | Estado |
|:-:|---|---|:-:|
| 03 | [Discos, particiones y sistemas de archivos](./apuntes/03_Discos_Particiones_y_Sistemas_de_Archivos.md) | BIOS y UEFI, MBR y GPT, tipos de partición, NTFS, FAT, exFAT y ReFS, `diskpart` y PowerShell. | Disponible |
| 04 | [RAID, Storage Spaces y almacenamiento en red](./apuntes/04_RAID_Storage_Spaces_y_Almacenamiento.md) | Discos básicos y dinámicos, niveles RAID con diagramas, Espacios de almacenamiento, DAS, NAS y SAN, y cuotas de disco. | Disponible |

### Parte III. Seguridad y administración

| | Documento | De qué trata | Estado |
|:-:|---|---|:-:|
| 05 | [Usuarios, grupos y permisos](./apuntes/05_Usuarios_Grupos_y_Permisos.md) | SID y token de acceso, cuentas y grupos, `net user`, UAC, directivas de contraseña, permisos NTFS (con la matriz de permisos especiales), herencia, `icacls` y diagnóstico de «Acceso denegado». | Disponible |
| 06 | [Cifrado: EFS, BitLocker y TPM](./apuntes/06_Cifrado_EFS_BitLocker_y_TPM.md) | TPM, cifrado de archivos con EFS, cifrado de volúmenes con BitLocker y claves de recuperación. | Disponible |
| 07 | [Gestión de equipos](./apuntes/07_Gestion_de_Equipos.md) | Directivas de grupo locales, Sysprep, Winget y Chocolatey, y tareas programadas. | Disponible |

### Parte IV. Línea de comandos

| | Documento | De qué trata | Estado |
|:-:|---|---|:-:|
| 08 | [La línea de comandos: CMD y PowerShell](./apuntes/08_CMD_y_PowerShell.md) | Terminal, comandos de CMD, personalización de la consola, ficheros por lotes, cmdlets, objetos y tubería, filtros, exportación y política de ejecución. | Disponible |
| 09 | [Scripts en PowerShell](./apuntes/09_Scripts_en_PowerShell.md) | Guiones, variables, parámetros, condicionales, bucles, funciones, gestión de errores y registros. | Disponible |

---

## Tareas de Windows

Cada tarea tiene el **enunciado** y la **solución** en documentos separados, igual que en el curso de Linux. Conviene intentarla primero y consultar la solución después.

| | Tarea | Enunciado | Solución |
|:-:|---|:-:|:-:|
| 0.1 | Creación de la plantilla de Windows 11 | [Ver](./apuntes/tareas/tarea0.1/0.1_tarea.md) | [Ver](./apuntes/tareas/tarea0.1/0.1_solucion.md) |
| 1.1 | Ficha técnica de Windows y análisis de licencias | [Ver](./apuntes/tareas/tarea1.1/1.1_tarea.md) | [Ver](./apuntes/tareas/tarea1.1/1.1_solucion.md) |
| 2.1 | Práctica de particionado con diskpart y PowerShell | [Ver](./apuntes/tareas/tarea2.1/2.1_tarea.md) | [Ver](./apuntes/tareas/tarea2.1/2.1_solucion.md) |
| 3.1 | Volúmenes con RAID, Storage Spaces y cuotas | [Ver](./apuntes/tareas/tarea3.1/3.1_tarea.md) | [Ver](./apuntes/tareas/tarea3.1/3.1_solucion.md) |
| 4.1 | Interfaz y Explorador de archivos | [Ver](./apuntes/tareas/tarea4.1/4.1_tarea.md) | [Ver](./apuntes/tareas/tarea4.1/4.1_solucion.md) |
| 5.1 | Usuarios, grupos y permisos NTFS | [Ver](./apuntes/tareas/tarea5.1/5.1_tarea.md) | [Ver](./apuntes/tareas/tarea5.1/5.1_solucion.md) |
| 5.2 | Permisos NTFS avanzados | [Ver](./apuntes/tareas/tarea5.2/5.2_tarea.md) | [Ver](./apuntes/tareas/tarea5.2/5.2_solucion.md) |
| 6.1 | Cifrado con EFS y BitLocker | [Ver](./apuntes/tareas/tarea6.1/6.1_tarea.md) | [Ver](./apuntes/tareas/tarea6.1/6.1_solucion.md) |
| 7.1 | Directivas locales, software y tareas programadas | [Ver](./apuntes/tareas/tarea7.1/7.1_tarea.md) | [Ver](./apuntes/tareas/tarea7.1/7.1_solucion.md) |
| 8.1 | Primeros pasos con CMD y PowerShell | [Ver](./apuntes/tareas/tarea8.1/8.1_tarea.md) | [Ver](./apuntes/tareas/tarea8.1/8.1_solucion.md) |
| 9.1 | Mi primer guion de administración | [Ver](./apuntes/tareas/tarea9.1/9.1_tarea.md) | [Ver](./apuntes/tareas/tarea9.1/9.1_solucion.md) |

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
    IMG --> IMG2(["recursos/<br/>logotipo, diagramas RAID y matriz de permisos"])
```

Las cajas redondeadas son carpetas; las rectangulares, documentos.

### Cómo están hechos los documentos

- Todos los apuntes abren con un **índice** enlazado y se dividen en apartados numerados, para poder citarlos con precisión («apartado 4.2 del documento 01»).
- Para cada herramienta se indica **cómo llegar a ella**: atajo de teclado (`Win + R`, `Win + X`), ruta en **Configuración** o comando, de modo que se pueda reproducir el paso y hacer la captura.
- Las **capturas** se marcan con un recuadro que indica el fichero de imagen, el camino para obtenerla y lo que debe verse. Se guardan en `imagenes/capturas/temaNN/` con numeración correlativa (`000.png`, `001.png`...).
- Las explicaciones se apoyan en **ejemplos reales** de PowerShell y de la interfaz gráfica, con la salida que se obtiene.
- Los avisos se distinguen por su tipo: **Nota**, **Importante**, **Advertencia** y **Recuerda**.
- Los conceptos que lo necesitan se acompañan de **diagramas** (Mermaid), que GitHub muestra directamente.
- Los nombres de menús se dan en **español**, con la equivalencia en inglés cuando conviene para localizar la opción en un sistema configurado en otro idioma.

---

## Agradecimientos

El tema 00 (instalación de Windows 11) y los temas de PowerShell (8 y 9) toman como referencia los materiales del curso **Comandos e desenvolvemento de scripts en Bash e PowerShell** de FProfes (Platega), adaptados y ampliados a Windows 11. Se expresa el agradecimiento a sus autores.

Los temas 3, 4 y 5 se han ampliado con los apuntes *Administración de sistemas Windows* de Academia Pértiga. Los diagramas RAID proceden de un artículo de profesionalreview.com, citado en el tema 4.

---

## Autoría

© 2026-2027 **Martín Gil Blanco**.

| | |
|---|---|
| **Marcas citadas** | Windows, PowerShell, Hyper-V, BitLocker y OneDrive son marcas de Microsoft Corporation; VirtualBox, de Oracle Corporation; Linux, de Linus Torvalds. Este repositorio no está relacionado con ninguna de ellas ni cuenta con su respaldo. |
