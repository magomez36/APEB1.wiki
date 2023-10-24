## Configuración del uso de Git 
***
> ## 1. Primeramente abrí Git bash y coloqué los siguientes comandos
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/2.%20Uso%20de%20Git%20.jpg)
* **git config --global user.name "Manuel Gomez"** (para configurar mi nombre de usuario).
* **git config --global user.email magomez36@utpl.edu.ec** (para configurar mi email).
* **pwd** (para comprobar en que lugar del almacenamiento me encontraba).
***
> ## 2. Antes de Clonar el Repositorio
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/3.%20Uso%20de%20Git%20.jpg)
* Antes de clonar mi repositorio cerré **Git bash** y volví a abrir desde el escritorio.
* Por la razón de que el escritorio sea la **ruta** donde se vaya a clonar mi repositorio.
***
> ## 3. Clonar el Repositorio
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/4.%20Uso%20de%20Git%20.jpg)
* Con el comando **git clone** <link del repositorio>
* Esto hara bajar una copia de mi repositorio en mi escritorio
***
> ## 4. Nuevo Proyecto en NetBeans
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/6.%20Uso%20de%20Git%20.jpg)
* Me dirigo a **Apache NetBeans** para crear un nuevo proyecto
* Selecciono las dos opciones de "**Java with Ant**" y "**Java Application**"
***
> ## 5. Nombre y Ruta del Proyecto
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/7.%20Uso%20de%20Git%20.jpg)
* Puse el nombre de mi nuevo proyecto más la ruta donde se guardará.
* En este caso puse **proyecto01** en la carpeta de mi **repositorio** (APEB1).
***
> ## 6. Programa y Texto
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/8.%20Uso%20de%20Git%20.jpg)
* Para este paso agregué el siguiente conmando con un texto.
* **System.out.println**("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub").
* Luego ejecuto el programa donde me responde con el texto que escribí con la frase **BUILD SUCCESSFUL**.
* Por ultimo guardo todo el proyecto y cierro Apache Netbeans.
***
> ## 7. Antes de Selecionar el Proyecto
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/9.%20Uso%20de%20Git%20.jpg)
* Antes de subir el proyecto tengo que ubicar el git bash en el repositorio clonado.
* Para esto, pondre el siguente comando: cd (nombre del repositorio)/
* **cd APEB1/**
***
> ## 8. Análisis de la Salida en Consola
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/10.%20Uso%20de%20Git%20.jpg)
* Para analizar la salida en consola agrego el siguiente comando.
* **git status**
***
> ## 9. Seleccionar Archivos del Proyecto
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/11.%20Uso%20de%20Git%20.jpg)
* Para seleccionar los archivos del proyecto simplemente agrego el siguiente comando.
* **git add .**
***
> ## 10. Comprobación de Archivos Seleccionados
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/12.%20Uso%20de%20Git%20.jpg)
* Para este paso vuelvo a poner el comando: **git status** 
* Esto para comprobar si seleccione todos los archivos del proyecto para subirlos a **GitHub**.
* Donde me muestra los **nuevos archivos** que voy a subir a mi **repositorio de GitHub**.
***
> ## 11. Subir Archivos a Github
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/13.%20Uso%20de%20Git%20.jpg)
* Para subir los archivos de mi proyecto tengo que ejecutar dos comandos.
* **git commit -a -m "Texto que identifique por que hice el commit"** (en mi caso puse "primer commit")
* **git push**
***
> ## 12. Inicio de Sesion con Github 
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/14.%20Uso%20de%20Git%20.jpg)
* Aqui tuve que iniciar sesion con mi cuenta de **GitHub** para subir los archivos del proyecto a mi repositorio.
***
> ## 13. Comprobacion de Archivos Subidos
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/15.%20Uso%20de%20Git%20.jpg)
* Verifico que el repositorio de mi cuenta de **GitHub** esté actualizado.
* Donde efectivamente se subieron los archivos del proyecto.
***
> ## 14. Cambios en el Proyecto
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/16.%20Uso%20de%20Git%20.jpg)
* Ahora voy a realizar cambios en el proyecto, en este caso cambiaré solo el texto.
* Elimino el texto anterior y agrego uno nuevo, en el comando: **System.out.println**
* Ejecuto el programa donde me responde con el nuevo texto que agregué, con la frase **BUILD SUCCESSFUL**.
* Luego guardo los cambios del proyecto y cierro NetBeans
***
> ## 15. Verificación del Proyecto Modificado
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/17.%20Uso%20de%20Git%20.jpg)
* Regreso a git bash para ejecutar **git status** y verificar si estoy en el proyecto modificado.
***
> ## 16. Actualizacion del Proyecto Modificado
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/18.%20Uso%20de%20Git%20.jpg)
* Para este paso volvere a usar los comandos anteriores para actualizar el proyecto que está subido en mi repositorio de GitHub.
* **git commit -a -m "Texto que identifique por que hice el commit"** (ahora pondré "segundo commit")
* **git push**
*** 
> ## 17. Comprobacion de Archivos Actualizados
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/19.%20Uso%20de%20Git%20.jpg)
* Me dirigo a mi repositorio de **GitHub** para verificar si se actulizó el proyecto.
* Donde si se actulizaron los cambios.
***
> ## 18. Creación de otro Nuevo Proyecto
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/20.%20Uso%20de%20Git%20.jpg)
* Me dirigo a **Apache NetBeans** y creo un nuevo proyecto.
* Selecciono las dos opciones de "**Java with Ant**" y "**Java Application**"
***
> ## 19. Nombre y Ruta del Nuevo Proyecto
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/21.%20Uso%20de%20Git.jpg)
* Puse el nombre de mi nuevo proyecto más la ruta donde se guardará.
* En este caso puse **proyecto02** en la carpeta de mi **repositorio** (APEB1).
***
> ## 20. Programa y Texto del Nuevo Proyecto
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/26.%20Uso%20de%20Git.jpg?raw=true)
* Para este paso agregué el mismo conmando con el siguiente texto.
* **System.out.println**("Ejemplo dos básico de Java versionado a través de Git manejado desde GitHub además se usar GitHubClassroom").
* Luego ejecuto el programa donde me responde con el texto que escribí con la frase **BUILD SUCCESSFUL**.
* Por ultimo guardo todo el proyecto y cierro Apache Netbeans.
***
> ## 21. Análisis de la Salida en Consola
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/22.%20Uso%20de%20Git.jpg)
* Para analizar la salida en consola del nuevo proyecto, agrego el siguiente comando.
* **git status**
***
> ## 22. Selección y Comprobación de Archivos del Nuevo Proyecto
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/23.%20Uso%20de%20Git.jpg)
* Ahora selecciono los archivos del nuevo proyecto con el conmando **git add .**
* Despues compruebo si seleccioné los archivos del nuevo proyecto con el comando **git status**
***
> ## 23. Subir Archivos a Github
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/24.%20Uso%20de%20Git.jpg)
* Ahora vuelvo a usar los comandos anteriores para subir el nuevo proyecto a mi repositorio de GitHub.
* **git commit -a -m "Texto que identifique por que hice el commit"** (ahora pondré "tercer commit, trabajando con Git y GitHubClassroom")
* **git push**
***
> ## 24. Comprobacion de Archivos Subidos del Nuevo Proyecto
![](https://github.com/magomez36/APEB1/blob/main/Taller%202%20-%20Capturas%20del%20uso%20de%20Git/25.%20Uso%20de%20Git.jpg)
* Por último verifico que el repositorio de mi cuenta de **GitHub** esté actualizado.
* Donde puedo darme cuenta que **si se subieron** los archivos del nuevo proyecto.
***
