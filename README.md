# Dev_container_wsl_docker_windowslabsIoriyag
Configurar un entorno de desarrollo de WSL, aquí tienes una plantilla Markdown modular y bifurcable para documentar el flujo de trabajo completo. Está diseñada para integrarse fácilmente en tu repositorio, con secciones que puedes adaptar, versionar y extender según tus necesidades.
# 🧪 Entorno de Desarrollo con WSL: Guía Modular

> Documentación bifurcable para configurar, auditar y extender un entorno de desarrollo híbrido con WSL en Windows.

## 📦 Requisitos Previos

- Windows 10/11 con compilación **20262+**
- Acceso a PowerShell con privilegios de administrador
- Conexión a internet para descarga de paquetes

## ⚙️ Instalación de WSL

```powershell

wsl --install
Este comando:

Habilita WSL y la Plataforma de Máquina Virtual

Instala el kernel de Linux

Establece WSL 2 como predeterminado

Instala Ubuntu (por defecto)

📌 Reinicia el sistema tras la instalación.

👤 Configuración de Usuario Linux
Abre la distribución desde el menú Inicio

Crea un nombre de usuario y contraseña (modo ciego)

Este usuario será el administrador (sudo)

🔐 Para cambiar la contraseña:

passwd

🔧 Si olvidaste la contraseña:

powershell
wsl -u root
passwd <username>
🔄 Actualización de Paquetes
bash
sudo apt update && sudo apt upgrade
🧬 Agregar Distribuciones Adicionales
Microsoft Store

wsl --import

Distribuciones personalizadas

🖥️ Configuración de Windows Terminal
Instala desde Microsoft Store

Personaliza temas, colores, accesos directos

Usa "explorer.exe ." para abrir el directorio actual

🧑‍💻 Editor de Código
Visual Studio Code
bash
code .
Instala extensión de desarrollo remoto

Depura y edita directamente en WSL

Visual Studio
Compatible con CMake, WSL y SSH

Ideal para desarrollo multiplataforma

🔃 Control de Versiones con Git
Instala Git en WSL

Configura credenciales con git config

Usa .gitignore y gestiona finales de línea

🐳 Contenedores con Docker
Instala Docker Desktop

Configura contenedores remotos en WSL 2

🗃️ Bases de Datos en WSL
Compatible con: MongoDB, PostgreSQL, MySQL, Redis, SQLite

Instala y configura según la guía oficial

🚀 Aceleración GPU
Configura CUDA o DirectML para cargas de trabajo intensivas

🧮 Comandos Básicos WSL
powershell
wsl ls -la | findstr "git"
dir | wsl grep git
notepad.exe .bashrc
📂 Almacenamiento Óptimo
Para herramientas Linux: \\wsl$\<DistroName>\home\<UserName>\Project

Para herramientas Windows: C:\Users\<UserName>\Project

🧱 Montaje de Discos
Usa mount para conectar unidades externas en WSL 2

🖼️ Aplicaciones GUI de Linux
Configura entorno gráfico para ejecutar apps GUI en WSL

🧭 Bifurcaciones Sugeridas
Módulo	Descripción	Archivo sugerido
wsl-setup.md	Instalación y configuración base	/docs/wsl-setup.md
wsl-terminal.md	Personalización de Windows Terminal	/docs/wsl-terminal.md
wsl-editor.md	Configuración de VS Code y Visual Studio	/docs/wsl-editor.md
wsl-git.md	Flujo de trabajo con Git	/docs/wsl-git.md
wsl-docker.md	Contenedores remotos	/docs/wsl-docker.md
wsl-db.md	Bases de datos en WSL	/docs/wsl-db.md
wsl-gpu.md	Aceleración por GPU	/docs/wsl-gpu.md
🧠 Recursos Adicionales
Documentación oficial de WSL

Guía de VS Code con WSL

Contenedores Docker en WSL


