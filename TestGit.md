
# Guia de uso github 

<img src="https://www.aluracursos.com/blog/assets/como-evitar-errores/en-caso-de-fuego.png" alt="github" width="200"/>

## Flujo típico

### Paso inicial(Único uso)
Cuando se realice algún cambio en este repositorio, se tendrá que generar una [rama individual](#Ramificaciones) con tu nombre
```shell
# Clonar tu repositorio usando https
git clone https://github.com/lgs5728/clusterio-c13.git
cd clusterio-c13

# Trabajar en una rama propia
git checkout -b <STAFF>  #CAMBIAR SEGUN TU NOMBRE

# Hacer cambios (editar archivos)
# Luego guardar:
git add .  #EL PUNTO SIGNIFICA QUE SELECCIONA TODA TU CARPETA
git commit -m <"Descripción del cambio">

# Subir cambios
# Si es la primera vez que subes tus cambios usar
git push --set-upstream origin <STAFF> #NOMBRE DE TU RAMA
```


### Actualizaciones
Verifica que estas en tu rama, debe tener una estructura similar a como se muestra en la [sección rama](#Ramificaciones)
```shell
# Actualizar desde main
git pull origin main 
```
Debe de mostrar el mensaje "Already up to date"

Ahora si puedes empezar a modificar tu rama

```shell
# Si ya has realizado cambios de ahora en adelante usaras
git push -u origin <STAFF> #EL NOMBRE DE TU RAMA

```

-----
## Instalar dependencias
1. Dentro de tu terminal linux corre los siguientes comandos

```shell
sudo apt update
```
2. A continuación, instala Git y GitHub con apt-get

```shell
sudo apt-get install git
```
3. Finalmente, verifica que Git se instaló correctamente

```shell
git --version
```
4. Ejecuta los siguientes comandos con tu información para establecer un nombre de usuario y un correo electrónico(**[Registrate](./Registrate)**).

<img src="https://media.geeksforgeeks.org/wp-content/uploads/20220123201842/emailname.jpg" alt="Registrar" width="500"/>


```shell
git config --global user.name "MV Thanoshan"
git config --global user.email "example@mail.com"
```
----------

## Trabajar con repositorios

### Clonar un repositorio

Copia la URL del repositorio (botón "Code" en GitHub).

<img src="https://docs.github.com/assets/cb-13128/images/help/repository/code-button.png" alt="Code" width="500"/>

Ejecuta:

```bash
git clone https://github.com/usuario/repositorio.git
```
Trabajar con cambios

### Crea o modifica archivos en tu repositorio local.

<img src="https://www.w3docs.com/uploads/media/default/0001/03/ad19114d2f18ae7f7e8b99a5110d1a2f339282c6.png" alt="CrearOModoficarArchivos" width="500"/>


Verifica cambios:

<img src="https://images.ctfassets.net/vtn4rfaw6n2j/22OsJeiYGHzXyRr5jLu51/2f4cf4997a46d71ec1c03b6e309d1ded/image5.png" alt="Status" width="500"/>

```bash
git status
```
Añade archivos para commit:

<img src="https://linuxier.com/wp-content/uploads/2023/07/adding-all-files-at-a-time-1024x785.jpg" alt="add" width="500"/>


```bash
git add nombre_archivo  # o `git add .` para todos
```
Guarda los cambios (commit):

<img src="https://www.softpost.org/git/committing-the-changes-to-local-repository.png" alt="Commit" width="500"/>

```bash
git commit -m "Descripción del cambio"
```
Subir cambios a GitHub (push)

<img src="https://media.geeksforgeeks.org/wp-content/uploads/20230512161942/git-push.webp" alt="push" width="500"/>

```bash
git push origin main  # o "master" en repositorios antiguos
```
### Actualizar tu repositorio local (pull)

<img src="https://www.jquery-az.com/wp-content/uploads/2018/07/8.0_1-Git-pull-conflict.png" alt="pull" width="500"/>

```bash
git pull origin main
```
## Ramificaciones

<img src="https://www.jquery-az.com/wp-content/uploads/2018/06/2.0_3-Git-checkout-branch.png" alt="branch" width="500"/>

Crear una rama:

<img src="https://www.novicedev.com/sites/novicedev/files/styles/blog_list/public/2022-09/How%20to%20Create%20a%20Branch%20in%20GIT%3F.png?itok=VmGrpvYQ" alt="crateBranch" width="500"/>

```bash
git branch nombre-rama
git checkout nombre-rama  # o `git switch nombre-rama`
```
Subir rama a GitHub:
```bash
git push -u origin nombre-rama
```

—-----
## Recomendaciones

### Seguridad y Configuración
**Nunca compartas claves o credenciales**

<img src="https://miro.medium.com/v2/resize:fit:1026/1*0O0DK-B2nMAH4H7-T5q-gA.png" alt="clavesError" width="500"/>


**Error:** Subir archivos como .env, id_rsa (clave SSH) o config.json con contraseñas.

**Solución:** Usa .gitignore para excluirlos:

<img src="https://blog.yarsalabs.com/content/images/2022/10/image-9.png" alt="gitignore" width="500"/>


```bash
echo ".env" >> .gitignore
git add .gitignore
git commit -m "Add .gitignore"
```

### Trabajo en Equipo y Permisos

2. No hacer push directo a main sin permisos

<img src="https://maximorlov.com/images/maxim_Maxims-MacBook-Pro____Code.png" alt="SinPermisos" width="500"/>

**Error:**
```bash
! [remote rejected] main -> main (permission denied)
```
**Solución:** En repositorios ajenos: Usa ramas y Pull Requests (PR):

<img src="https://docs.github.com/assets/cb-87213/images/help/pull_requests/pull-request-review-edit-branch.png" alt="PullRequest" width="500"/>

```bash
git checkout -b mi-rama
git push origin mi-rama
```
→ Luego crea un PR en GitHub para revisión.

### Gestión de Archivos
3. Evitar git add . sin revisar

**Error:** Subir archivos temporales o binarios innecesarios.

**Solución:** Revisa cambios con git status antes de agregar.

Usa .gitignore para excluir:

```
node_modules/
__pycache__/
*.log
.DS_Store
```

### Sincronización y Conflictos
4. Siempre hacer git pull antes de editar

**Error:** Conflictos al hacer push por cambios remotos no sincronizados.

**Solución:**
```
bash
git pull origin main
```

Si hay conflictos, resuélvelos y haz commit:

<img src="https://styde.net/wp-content/uploads/2015/10/conflicto-con-git-merge.png" alt="Conflictos" width="500"/>

```bash
git mergetool  # Usa una herramienta visual si es necesario
git commit -m "Resuelve conflictos"
```
Así se vería la interfaz de MergeTool

<img src="https://camo.githubusercontent.com/51308ff6157cd3678d805756b61e44d399f6ab516b7cab0fff022ad8f6f93374/68747470733a2f2f6170702e626f782e636f6d2f726570726573656e746174696f6e2f66696c655f76657273696f6e5f33373636313934383539342f696d6167655f323034382f312e706e673f7368617265645f6e616d653d7773393269753166746a69623870636d71306238686c79306877776e62316a68" alt="mergetool" width="500"/>


### Comandos de Rescate
Situación   Comando

**Deshacer git add*** ---- ```git reset archivo.txt```

**Modificar último commit   git commit** ---- ```amend -m "Nuevo mensaje"```

**Revertir un commit** ---- ```git revert <hash>```

**Recuperar commits borrados** ---- ```
git reflog → git checkout <hash>```