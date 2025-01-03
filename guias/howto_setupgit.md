# Guia de como configurar Git en Windows y Linux (Ubuntu)

Git es una herramienta esencial para el desarrollo de software y la colaboración en proyectos. A continuación, te explicaremos paso a paso como configurar tu entorno de Git en Windows y Linux (Ubuntu).

## Windows

### Paso 1: Descarga e instala Git

1. Ve a la pagina de descarga de Git en <https://git-scm.com/downloads> y selecciona la version para Windows.
2. Haz clic en el enlace de descarga y espera a que se complete la descarga.
3. Abre el archivo descargado (git-<version>-windows.exe) y sigue las instrucciones para instalar Git.

### Paso 2: Configura tu usuario y correo electronico

1. Abre una consola de Git (Git Bash) en Windows.
2. Escribe el siguiente comando para configurar tu usuario: `git config --global user.name "Tu nombre"`
3. Escribe el siguiente comando para configurar tu correo electrónico: `git config --global user.email "tu.correo@ejemplo.com"`

### Paso 3: Configura tu clave SSH

1. Abre una consola de Git (Git Bash) en Windows.
2. Escribe el siguiente comando para generar una clave SSH: `ssh-keygen -t rsa -b 4096`
3. Sigue las instrucciones para guardar la clave en un archivo (por defecto, se guarda en `C:\Users\<tu_usuario>\.ssh\id_rsa`).
4. Ve a la pagina de GitHub y ve a "Settings" > "SSH and GPG keys".
5. Haz clic en "New SSH key" y pega el contenido del archivo `id_rsa.pub` en el campo "Key".
6. Asigna un nombre a la clave SSH y haz clic en "Add SSH key".

## Linux (Ubuntu)

### Paso 1: Instala Git

1. Abre una terminal en Ubuntu.
2. Escribe el siguiente comando para instalar Git: `sudo apt-get install git`

### Paso 2: Configura tu usuario y correo electronico

1. Abre una terminal en Ubuntu.
2. Escribe el siguiente comando para configurar tu usuario: `git config --global user.name "Tu nombre"`
3. Escribe el siguiente comando para configurar tu correo electrónico: `git config --global user.email "tu.correo@ejemplo.com"`

### Paso 3: Configura tu clave SSH

1. Abre una terminal en Ubuntu.
2. Escribe el siguiente comando para generar una clave SSH: `ssh-keygen -t rsa -b 4096`
3. Sigue las instrucciones para guardar la clave en un archivo (por defecto, se guarda en `~/.ssh/id_rsa`).
4. Ve a la pagina de GitHub y ve a "Settings" > "SSH and GPG keys".
5. Haz clic en "New SSH key" y pega el contenido del archivo `id_rsa.pub` en el campo "Key".
6. Asigna un nombre a la clave SSH y haz clic en "Add SSH key".

Listo! Ahora tienes configurado tu entorno de Git en Windows y Linux (Ubuntu). Puedes empezar a utilizar Git para controlar tus proyectos y colaborar con otros desarrolladores.
