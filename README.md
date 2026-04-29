# Guía básica de Git y GitHub

## Introducción

- **Git** es un sistema de control de versiones que permite guardar los cambios realizados en un proyecto. Gracias a Git podemos controlar el historial de modificaciones, volver a versiones anteriores y trabajar de forma más organizada.

- **GitHub** es una plataforma online donde podemos subir repositorios creados con Git. Sirve para guardar proyectos en la nube, compartir código y colaborar con otros desarrolladores.

## Comandos básicos de Git

Algunos comandos básicos de Git son:

- **git init**: inicializa un repositorio Git en una carpeta.
- **git status**: muestra el estado actual del repositorio.
- **git add .**: añade todos los archivos al área de preparación.
- **git commit -m "mensaje"**: guarda los cambios con un mensaje descriptivo.
- **git remote add origin URL**: conecta el repositorio local con GitHub.
- **git branch -M main**: cambia el nombre de la rama principal a main.
- **git push -u origin main**: sube el proyecto a GitHub.
- **git clone URL**: descarga un repositorio desde GitHub.
- **git pull**: actualiza el repositorio local con los cambios de GitHub.

## Flujo de trabajo

El flujo básico de trabajo con Git y GitHub es el siguiente:

1. **Crear repositorio**

   Primero se crea una carpeta para el proyecto y se inicializa Git:

   ```bash
   mkdir evaluacion-git
   cd evaluacion-git
   git init

