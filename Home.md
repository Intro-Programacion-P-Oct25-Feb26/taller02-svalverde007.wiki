# Taller 2 (Laboratorio): Configuración de uso de Git y GitHub

## Actividades

En el presente repositorio realizar la siguientes tareas:

1. Clonar (git clone) el repositorio en sus máquinas personales; usar git-bash

EXPLICACION
Primero se crea la carpeta donde se va a clonar el repositorio

2. Crear un proyecto con el **IDE de programación Netbeans**, llamado **proyecto01**, el proyecto debe **ser ubicado en la carpeta** creada mediante el proceso de clonación.
<img width="1919" height="1199" alt="image" src="https://github.com/user-attachments/assets/09ebc9e5-a5b5-4723-a643-ace0f6989ef0" />

3. En la clase Java (.java) creada mediante el proyecto de Netbeans, agregar el siguiente texto, **dentro del método main**, para que se presente dicha información al ejecutar el programa:

```
Ejemplo básico de Java
Versionado a través de Git
Manejado desde GitHub
```
  Recuerde usar la sentencia

```java
System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");
```
<img width="1919" height="1199" alt="image" src="https://github.com/user-attachments/assets/f48d0426-4506-4df6-9562-6dfed88e1780" />

4. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada, pwd)
<img width="1919" height="265" alt="image" src="https://github.com/user-attachments/assets/dd2a98e8-6870-482e-89f8-d735d4246089" />

5. Ejecutar el comando

```
git status
```
<img width="828" height="214" alt="image" src="https://github.com/user-attachments/assets/9d4f255f-b4ea-4e30-bd9e-2805e5ee3257" />

Analizar la salida en consola

6. Ejecutar el comando

```
git add .
```
<img width="769" height="57" alt="image" src="https://github.com/user-attachments/assets/da2cb64f-417a-44b4-b715-46cd98ff7051" />

7. Ejecutar el comando

```
git commit -a -m "primer commit"
```
<img width="816" height="230" alt="image" src="https://github.com/user-attachments/assets/982d2da4-d0c9-40b3-8f78-637fb0f41f28" />

8. Ejecutar el comando

```
git push
```
<img width="775" height="198" alt="image" src="https://github.com/user-attachments/assets/16b30b23-4a89-4d89-be56-6444a1a388bb" />
Es posible que deba usar el proceso de autenticación con el token (creado previamente)

9. Verificar que el repositorio en su cuenta de GitHub esté actualizado; en caso de no estar actualizado, **debe revisar los casos previos**.
<img width="961" height="249" alt="image" src="https://github.com/user-attachments/assets/08929de0-068d-4b13-a0f6-c6d7010092df" />

10. Regresar al IDE Netbeans, en su máquina persona y modificar la clase de Java creada en el proyecto de Netbeans, con el siguiente texto, para que se muestre cuando se ejecute el programa:

```
Ejemplo de Java
Manejado desde GitHub
Versionado a través de Git
Creado por <ubicar su usuario de github>
```
<img width="1314" height="506" alt="image" src="https://github.com/user-attachments/assets/0e7777f3-905b-4a4b-bce2-f719d8580151" />

11. Ejecutar el comando

```
git add .
```
<img width="830" height="82" alt="image" src="https://github.com/user-attachments/assets/6d0f8d54-349c-4561-b8ff-328cfd0bbd68" />

En esta **circunstacia el comando git add sería opcional**; pues, no hay archivos nuevos que gestionar, solo archivos modificados.

12. Ejecutar el comando

```
git commit -a -m "segundo commit"
```
<img width="792" height="85" alt="image" src="https://github.com/user-attachments/assets/4b80ebcc-d7bd-4a54-8779-1de3194868a1" />

13. Ejecutar el comando

```
git push
```
<img width="853" height="197" alt="image" src="https://github.com/user-attachments/assets/dbc232f9-aa35-434e-8cb4-ff08185ceaca" />

14. Verificar que el repositorio en su cuenta de github esté actualizado.
<img width="1919" height="1028" alt="image" src="https://github.com/user-attachments/assets/65efd38f-0ba7-45de-9aad-9c6fc7d598eb" />

15. Crear un proyecto con el **IDE de programación Netbeans**, llamado proyecto02, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.
<img width="521" height="194" alt="image" src="https://github.com/user-attachments/assets/34917b1b-eb8c-4d10-8e15-0d4a0eeba163" />

16. En la clase de Java creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente al ejecutar el programa:

```
Ejemplo dos básico de Java
Versionado a través de Git
Manejado desde GitHub
Además se usar GitHubClassroom
```
<img width="1919" height="1035" alt="image" src="https://github.com/user-attachments/assets/af2b2c72-85c4-4444-8fa9-26937d4b3abe" />

17. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada)
18. Ejecutar el comando

```
git status
```
<img width="835" height="281" alt="image" src="https://github.com/user-attachments/assets/513eb680-7fc6-4910-9f24-c3da60452a40" />

Analizar la salida en consola

19. Ejecutar el comando

```
git add .
```
<img width="768" height="48" alt="image" src="https://github.com/user-attachments/assets/3b357db4-0192-4642-b2ed-7e4b023862c2" />


20. Ejecutar el comando

```
git commit -a -m "tercer commit, trabajando con Git y GitHubClassroom"
```
<img width="804" height="198" alt="image" src="https://github.com/user-attachments/assets/9757bf9a-f1fc-4baa-b4ee-211671c2b994" />

21. Ejecutar el comando

```
git push
```
<img width="768" height="171" alt="image" src="https://github.com/user-attachments/assets/04295795-9964-4451-a13f-a92d2120e714" />

22. Verificar que el repositorio en su cuenta de **GitHub** esté actualizado.

23. Simular un cambio remoto, para ello se generará un cambio directo en la plataforma GitHub

* Localiza el archivo README.md
* Haz clic en el ícono de edición (lápiz) para modificar el archivo directamente en GitHub.
* Agrega una línea de texto simple, como:

```md
# Cambio en GitHub
* Este cambio fue hecho directamente en GitHub
```
* Haz Commit del cambio directamente en la interfaz web de GitHub (usando el botón "Commit changes")
* **Atención**: El repositorio en GitHub tiene un commit que tu máquina local aún no tiene.
<img width="1919" height="1199" alt="image" src="https://github.com/user-attachments/assets/3fce2c54-3a4b-4e8c-80d4-4af9c8edcab5" />

24. Sincronizar cambios a la Máquina Local (Usando git pull)
* Regresar a Git-Bash en tu máquina local (dentro de la carpeta clonada)
* Analizar la salida en consola: Git mostrará que ha descargado un commit y ha fusionado (merged) los cambios en tu rama local.
<img width="826" height="232" alt="image" src="https://github.com/user-attachments/assets/f9b9ee12-3da9-4b28-9e09-f54ccffb30d4" />

25. Verificar la integración del Cambio
<img width="1919" height="1199" alt="image" src="https://github.com/user-attachments/assets/29252461-8bb2-4778-9a2c-3528516e4557" />
<img width="1919" height="1199" alt="image" src="https://github.com/user-attachments/assets/276b4ee1-d133-444d-93fc-a212dfabbb59" />

* Abrir el archivo README.md y verificar que la línea que agregaste en GitHub
# Cambio en GitHub
* Este cambio fue hecho directamente en GitHub
