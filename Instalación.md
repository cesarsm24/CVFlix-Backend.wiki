
<img width="1500" height="180" alt="banner instalacion cvflix" src="https://github.com/user-attachments/assets/45f114d3-a66b-4ec2-86bc-b084aa4879ff" />


<br> 

Bienvenido a la guía de instalación del **backend de CVFlix**, una plataforma de análisis automático de vídeo basada en **computer vision** y **deep learning**.

Esta guía explica cómo preparar el entorno y ejecutar el backend de manera sencilla, incluso si no se tiene experiencia previa en programación.

---

## 1️⃣ Requisitos previos

No es necesario instalar manualmente la mayoría de herramientas. El script `install.sh` se encarga de:

- Detectar el sistema operativo y arquitectura.
- Instalar herramientas básicas del sistema:
  - macOS: `Homebrew`, `Xcode Command Line Tools`.
  - Linux/WSL: `wget`, `curl`, `git` (según distribución: Ubuntu, Debian, Fedora, Arch).
- Instalar `Conda` si no está presente.
- Crear un entorno Python específico para CVFlix.
- Instalar todas las dependencias de Python.
- Configurar archivos de entorno y scripts auxiliares para ejecutar el servidor.

> Se recomienda tener conexión a Internet estable y suficiente espacio en disco (al menos 5 GB libres) para descargar dependencias y almacenar datos temporales.

---

## 2️⃣ Sistemas operativos soportados

El script soporta automáticamente:

- [macOS](https://www.apple.com/macos/) (Intel y Apple Silicon ARM)
- [Linux](https://www.kernel.org/) (Ubuntu, Debian, Fedora, Arch)
- [WSL](https://learn.microsoft.com/windows/wsl/about) en Windows

---

## 3️⃣ Descargar el proyecto

1. Abrir una terminal en el equipo.

2. Clonar el repositorio oficial de CVFlix:

```bash
git clone https://github.com/cesarsm24/cvflix-backend.git
```

3. Acceder a la carpeta del proyecto:

```bash
cd cvflix-backend
```

---

## 4️⃣ Instalación automática

Ejecutar el script principal para instalar y configurar todo automáticamente:

```bash
bash install.sh
```

Este script realizará automáticamente:

1. Detectar el sistema operativo, arquitectura y gestor de paquetes.
2. Instalar herramientas básicas del sistema según corresponda.
3. Instalar Conda si no está presente.
4. Crear un entorno Python 3.11 llamado `cvflix`.
5. Instalar dependencias de Python:
   - `dlib`, `face-recognition`, `TensorFlow`
   - Resto de paquetes en `requirements.txt`
6. Configurar archivo `.env` con la clave `TMDB_API_KEY`.
7. Crear scripts auxiliares:
   - `start.sh` → iniciar el servidor
   - `activate.sh` → activar el entorno Python
8. Opcionalmente iniciar el servidor de desarrollo al finalizar.

---

## 5️⃣ Comandos útiles después de la instalación

- Iniciar el servidor manualmente:

```bash
./start.sh
```

- Activar el entorno Python de CVFlix:

```bash
./activate.sh
# o también
conda activate cvflix
```

- Verificar sistema sin instalar nada:

```bash
bash install.sh --check
```

- Limpiar todo (entorno, Conda instalado por el script, scripts y archivos de configuración):

```bash
bash install.sh --clean
```

---

## 6️⃣ Consideraciones importantes

Ejecutar siempre `bash install.sh` desde la carpeta raíz del proyecto.
- Si la instalación de `dlib` falla, el script continúa y `face recognition` se omite.
- En macOS ARM, se instalará automáticamente `tensorflow-macos` y `tensorflow-metal`.
- Para detener el servidor, presionar Ctrl+C.
- Para eliminar completamente el entorno y archivos generados, usar `bash install.sh --clean`.

---

## 7️⃣ Acceder a la API

Una vez iniciado el servidor, se puede acceder a la documentación de la API en el navegador:

http://127.0.0.1:8000/docs

