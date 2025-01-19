# Guia de como entregar el proyecto para la competencia interna IREC


## Indicaciones generales

1. Instalar OpenRocket:
   + https://openrocket.info/
2. Ver videos de youtube:
   - [BYU Rocketry - OpenRocket Tutorial](https://www.youtube.com/watch?v=oqe0lTp1WH0&list=PLulIhjxR7aZQ4coWt7MRHb4xt9wz0Fz6h)
   - [Basics of OpenRocket](https://www.youtube.com/watch?v=z16_uUnMarE)
   - [Video extra](https://www.youtube.com/watch?v=dQw4w9WgXcQ)
3. Cree un Issue en el repositorio de la competencia interna. Los pasos estan en la seccion de [Indicaciones detalladas](#indicaciones-detalladas)
4. Clone el repositorio que está en su área personal y cambie a su rama de trabajo. No entrege en el main
5. En el repositorio local, dentro de la carpeta 2025/Competencia_Interna/General cree una carpeta con el nombre del proyecto.
6. Dentro de la carpeta del proyecto se crea  un archivo Readme.md, el proyecto de OpenRocket y opcional una imagen con un logo que represente la misión en formato png.
7. Una vez que tenga listo el documento Readme y el proyecto, de acuerdo a las restricciones, realice un pull request de su fork, al repositorio central en la organización del GIA en GitHub. 

## Requerimientos:

Los requerimientos cambian si la categoria es general o de certificados.

### Categoria General
El diseño debe cumplir con:
   - Impulso total menor a $5120Ns$
   - Dos etapas
   - Electrónica
   - Sistema de recuperación en ambas etapas
   - Descender a menos de 7m/s

El readme debe contar con:
   - Lista de materiales
   - Estimación de costos
   - Especificaciones de la electrónica de vuelo seleccionada
### Categoria Certificados

El diseño debe cumplir con:
   - Sin restricciones de impulso
   - Dos etapas
   - Electrónica
   - Sistema de recuperación en ambas etapas
   - Descender a menos de 7m/s

El readme debe contar con:
   - Lista de materiales
   - Estimación de costos
   - Especificaciones de la electrónica de vuelo seleccionada


### Informacion adicional
Puede usar las siguientes paginas para referencia:

- [Wildman Rocketry: Componentes generales](https://wildmanrocketry.com/)
- [Apogee Rockets: Componentes generales](https://www.apogeerockets.com/)
- [Madcow Rocketry: Componentes generales](https://www.madcowrocketry.com/)
- [LOC Precision: fuselajes](https://locprecision.com/)
- [Fruity Chutes: Paracaidas](https://fruitychutes.com/)
- [The Rocketman: Paracaidas](https://the-rocketman.com/chutes-html/)
- [Mach1 Rocketry: Fuselajes](https://www.mach1rocketry.com)
- [Aerotech Motors: Motores](https://aerotech-rocketry.com)

**No hace falta que contacten a las tiendas para cotizar**



## Calificacion general

Cada diseño se evaluará usando la siguiente ecuación:

```math
Puntaje = {Apogeo}_{Sutainer}*(3-e^{\frac{-n}{3}}-\frac{Isp}{4000})
```

Donde:
El apogeo es la altura máxima del sustainer en metros.
“n” es un factor de masa, el cual se calcula dividiendo la carga útil (${m}_{util}$) en kg, sin contar la **telemetría**, por un factor de 0.100:
	
```math
n = \frac{{m}_{util}}{0.100}
```
Finalmente el Isp es el impulso total sumado de ambas etapas.

## Calificacion certificados

Cada diseño se evaluará usando la siguiente ecuación:

```math
Puntaje_{certi} = {Apogeo}_{Sutainer}*\left(3-e^{\frac{-n}{3}}-\frac{Isp}{4000}\right)+t_{apogeo}*\left( 2-e^{\frac{-M_{number}}{2}}\right)
```

Donde:
El apogeo es la altura máxima del sustainer en metros.
El tiempo al apogeo es $t_{apogeo}$ en segundos y $M_{number}$ es el numero Mach maximo.
La variable $n$ es un factor de masa, el cual se calcula dividiendo la carga útil (${m}_{util}$) en kg, sin contar la **telemetría**, por un factor de 0.100:
	
```math
n = \frac{{m}_{util}}{0.100}
```
Finalmente el Isp es el impulso total sumado de ambas etapas.

## Ejemplo de carga util

En la imagena a continuacion se resalta en rojo la masa util del cohete de ejemplo. El cual se ubica en la seccion superior del cohete, en este caso llamada **payload section** la cual esta resalta en morado.

[[img/masa_util.png]]

En la imagen anterior, se puede observar en el recuadero verde que la masa util del ejemplo es de 0.95 kg. Por lo tanto, en este caso $n=9.5$.

---

# Indicaciones detalladas
Para entregar el proyecto de OpenRocket, se requiere que siga los siguientes pasos:

## Paso 1: Crear un issue en GitHub


1. Ve a la pagina de GitHub del repositorio del proyecto [Repositorio](https://github.com/Grupo-Ingenieria-Aeroespacial-UCR/IREC-General).

2. Haz clic en el boton "New issue" en la esquina superior derecha de la pantalla.

[[img/issue_crear.png]]
 
1. En el campo de descripcion, escribe un breve resumen del proyecto incluyendo el nombre de las personas participantes.
2. Haz clic en "Submit new issue" para crear el issue.
3. Una vez creado el issue has click donde dice: **Create a branch** 
   1. **NOTA:** En caso de que ya tenga un branch creado, pase al [Paso 2: Clonar el repositorio y trabajar en el branch](#paso-2-clonar-el-repositorio-y-trabajar-en-el-branch)

[[img/crear_branch_issue.png]]

6. En la ventana que sale presion **Create branch**

[[img/crear_branch_boton.png]]


## Paso 2: Clonar el repositorio y trabajar en el branch

Para clonar el repositorio hay multiples opciones, en este caso se explicara usando GitHub Desktop y git cli, desde la terminal. En caso de que ya haya clonado previamente el repositorio, pase al [Paso 3: Hacer commit a los archivos y subir los cambios](#paso-3-hacer-commit-a-los-archivos-y-subir-los-cambios)

### GitHub Desktop

1. Si no tiene la aplicacion de GitHub Desktop, puede descargarla en el siguiente [link](https://github.com/apps/desktop).
2. Abre la aplicacion de GitHub Desktop.
3. Asegurese de que la apliacion este usando su cuenta registrada en el repositorio del GIA.
4. Haga click en el boton de **Current repository** o **Repositorio actual**.
   [[img/github_dk_repo_actual.png]]
5. Selecciona el boton **Add** o **Agregar** y despues **Clone repository** o **Clonar repositorio**.
   [[img/github_dk_clonar_repo.png]]
6. En la ventana que aparece para clonar repositorios, seleccione la pestaña de **URL**:
   [[img/github_dk_url.png]]
7. Abra en el navegador la pagina del repositiorio que quiere clonar, en este caso el [Repositorio para IREC-General](https://github.com/Grupo-Ingenieria-Aeroespacial-UCR/IREC-General).
8. Dele click al boton verde **Code** y copie el **URL** de la pestana **HTTPS**
[[img/github_wb_url_clone.png]]
9. Vuelva **GitHub Desktop** y pegue el **URL** que copio de la pagina web en la casilla de la ventana que se abrio:
[[img/github_dk_pegar_url.png]]
10. Haz clic en el boton **Clone** para clonar el repo.
11. Una vez clonado el repositorio, presione el boton **Current branch** o **Rama actual** y seleccione de la lista el branch que le corresponde a su proyecto. En caso de que no salga su branch, verifique haya realizado el punto 5 del [Paso 1: Crear un issue en GitHub](#paso-1-crear-un-issue-en-github).
[[img/github_dk_cambiar_branch.png]]
12. En caso de que su branch siga sin aparecer, dele click al boton que dice **Fetch origin** resaltado con azul en la imagen anterior y repita el punto anterior.
13. El boton de **Current branch** ahora deberia contener su rama de trabajo.

### Git CLI (terminal)

1. Instala Git CLI de la pagina web [link](https://git-scm.com/downloads).
2. Abre el explorador de archivos y abre la carpeta donde quiere tener los repositorios.
3. Presiona **Shift+Click Derecho** en el explorador de archivos y selecciona **Abrir una terminal aqui**
[[img/git_cli_abrir.png]]
4. Escribe el comando `git clone <url-del-repositorio>` y presiona enter.
Por ejemplo, si deseas clonar el repositorio [https://github.com/Grupo-Ingenieria-Aeroespacial-UCR/IREC-General](https://github.com/Grupo-Ingenieria-Aeroespacial-UCR/IREC-General), el comando seria `git clone https://github.com/Grupo-Ingenieria-Aeroespacial-UCR/IREC-General`
5. Para cambiar al directorio del repositorio recien clonado, escribe el comando `cd <nombre de la nueva carpeta>` y presiona enter. En este caso seria `cd IREC-General`
6. Para cambiar de branch, escribe el comando `git checkout <nombre-de-la-rama>`. Si la rama no existe, Git te pedira que crees una nueva rama con el nombre especificado. Si la rama existe, el comando cambiara la rama actual a la especificada.

## Paso 3: Hacer commit a los archivos y subir los cambios

Una vez que tiene el repositorio clonado y ha confirmado que se encuentra trabajando en su rama, puede proceder agregar sus archivos en caso de que los haya terminado previamente o incluso empezar a trabajarlos.

### Commit GitHub Desktop

1. Abre la aplicacion de GitHub Desktop.
2. Selecciona el repositorio que deseas commitar en la lista de la izquierda.
3. Haz clic en el boton "Commit" en la esquina superior derecha de la pantalla.
4. Selecciona los archivos o carpetas que deseas agregar al commit.
5. Escribe un mensaje de commit en el campo de texto.
6. Haz clic en el boton "Commit" para crear el commit.

### Commit Git CLI

1. Instala Git CLI de la pagina web [link](https://git-scm.com/downloads).
2. Abre el explorador de archivos y abre la carpeta donde quiere tener los repositorios.
3. Presiona **Shift+Click Derecho** en el explorador de archivos y selecciona **Abrir una terminal aqui**
[[img/git_cli_abrir.png]]
4. Escribe el comando `git add <nombre-del-archivo-o-carpeta>` para agregar los cambios al staging. Puedes reemplazar `<nombre-del-archivo-o-carpeta>` con el nombre del archivo o carpeta que deseas agregar.
5. Escribe el comando `git commit -m "Mensaje de commit"` para crear un commit con el mensaje que desees.
6. Presiona Enter para crear el commit.



## Paso 4: Crear un Pull Request y entregar los resultados

[Como hacer un pull request para entregar sus cambios](howto_pullrequest)


