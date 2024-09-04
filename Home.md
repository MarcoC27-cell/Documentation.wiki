#  GIT
## Concepto de Git
Git es un sistema de control de versiones distribuido que permite a los desarrolladores rastrear los cambios en el código, colaborar con otros desarrolladores y gestionar diferentes versiones del código fuente en un proyecto. Creado por Linus Torvalds en 2005, Git es ampliamente utilizado en el desarrollo de software para mantener un historial de modificaciones, revertir cambios si es necesario y trabajar en diferentes ramas de desarrollo simultáneamente.
## Comandos comunes de Git y su propósito
1.	**git init:**
	Inicializa un nuevo repositorio de Git en un directorio. Crea un subdirectorio .git que contiene todos los archivos necesarios para el repositorio.
	Uso: Se utiliza cuando se comienza un nuevo proyecto o se quiere empezar a usar Git en un proyecto existente.
	Ejemplo: git init
2.	**git clone:**
	Clona un repositorio existente desde un servidor remoto a tu máquina local, copiando todo el historial de cambios y creando una copia del repositorio.
	Uso: Se utiliza para obtener una copia de un proyecto alojado en un repositorio remoto (por ejemplo, en GitHub).
	Ejemplo: git clone https://github.com/usuario/repositorio.git
3.	**git status:**
	Muestra el estado de los archivos en tu área de trabajo. Te dice qué archivos han sido modificados, cuáles están listos para ser confirmados (committed) y cuáles no están siendo rastreados.
	Uso: Se utiliza para revisar el estado actual de los archivos en el repositorio.
	Ejemplo: git status
4.	**git add:**
	Añade cambios en el directorio de trabajo al área de preparación (staging area). Es el primer paso antes de confirmar los cambios.
	Uso: Se utiliza para preparar archivos específicos o todos los archivos modificados para ser incluidos en el próximo commit.
	Ejemplos:
	Para añadir un solo archivo: git add archivo.txt
	Para añadir todos los cambios: git add .
5.	**git commit:**
	Registra los cambios en el repositorio con un mensaje descriptivo. Este comando crea una nueva entrada en el historial del proyecto.
	Uso: Se utiliza después de git add para confirmar los cambios que has preparado.
	Ejemplo: git commit -m "Mensaje del commit"
6.	**git push:**
	Envía tus commits al repositorio remoto, actualizando el historial de cambios en ese servidor.
	Uso: Se utiliza para compartir tus cambios con otros colaboradores enviándolos a un repositorio remoto (como GitHub).
	Ejemplo: git push origin main
7.	**git pull:**
	Obtiene los cambios del repositorio remoto y los fusiona con tu rama local.
	Uso: Se utiliza para actualizar tu rama local con los últimos cambios realizados por otros colaboradores.
	Ejemplo: git pull origin main
8.	**git branch:**
	Muestra una lista de las ramas en tu repositorio, o puede usarse para crear, renombrar o eliminar ramas.
	Uso: Se utiliza para trabajar en diferentes versiones del proyecto sin afectar la rama principal.
	Ejemplos:
	Para listar todas las ramas: git branch
	Para crear una nueva rama: git branch nueva-rama
9.	**git checkout:**
	Cambia entre ramas o restaura archivos a una versión específica.
	Uso: Se utiliza para moverse entre diferentes ramas o para revisar un commit específico.
	Ejemplos:
	Para cambiar a otra rama: git checkout nombre-rama
	Para crear y cambiar a una nueva rama: git checkout -b nueva-rama
10.     **git merge**
	Fusiona los cambios de una rama con otra. Combina el historial de dos ramas.
	Uso: Se utiliza para incorporar los cambios de una rama en otra (generalmente en la rama principal).
	Ejemplo: git merge nombre-rama
11.	**git log:**
	Muestra un historial de commits en el repositorio.
	Uso: Se utiliza para revisar el historial de cambios realizados en el proyecto.
	Ejemplo: git log
12.	**git config:**
	Configura los parámetros de Git, como el nombre de usuario y el correo electrónico que se utilizarán en los commits.
	Uso: Se utiliza para establecer configuraciones globales o específicas de un proyecto.
	Ejemplos:	Para configurar el nombre de usuario globalmente: git config --global user.name "Tu Nombre"
	Para configurar el correo electrónico globalmente: git config --global user.email "tuemail@example.com"
13.	**git reset:**
	Deshace cambios que aún no han sido confirmados (committed) o incluso vuelve a un commit anterior.
	Uso: Se utiliza para deshacer cambios en el área de preparación o para eliminar commits anteriores.
	Ejemplos:
	Para eliminar archivos del área de preparación: git reset archivo.txt
	Para deshacer el último commit: git reset --soft HEAD~1
14.	**git revert:**
	Crea un nuevo commit que revierte los cambios realizados en un commit anterior.
	Uso: Se utiliza cuando se quiere deshacer un commit anterior, pero manteniendo un historial claro y sin eliminar ningún commit.
	Ejemplo: git revert <commit_id>
15.	**git diff:**
	Muestra las diferencias entre archivos o commits.
	Uso: Se utiliza para ver qué ha cambiado en los archivos antes de añadirlos o hacer un commit.
	Ejemplo: git diff archivo.txt

