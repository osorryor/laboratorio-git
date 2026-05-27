# Entrega 4: GIT

## 1. ¿Qué es Git?
Git es un sistema de control de versiones distribuido y de código abierto. Sirve para registrar los cambios realizados en los archivos de un proyecto a lo largo del tiempo. Esto permite regresar a versiones anteriores, trabajar en diferentes "ramas" (branches) sin alterar el código principal, y colaborar con otros desarrolladores sin que el trabajo de uno pise el del otro.

---

## 2. ¿Cuál es el flujo de trabajo de Git?
El flujo de trabajo básico de Git se compone de tres estados principales o zonas localizadas en tu ordenador antes de subirse a la nube (GitHub):

1. **Working Directory (Directorio de Trabajo):** Es la carpeta local en tu ordenador donde modificas, creas o borras los archivos de tu proyecto.
2. **Staging Area / Index (Área de preparación):** Una zona temporal donde seleccionas y preparas los cambios que quieres incluir en tu próximo "guardado". Los archivos se añaden aquí con el comando `git add`.
3. **Local Repository (Repositorio Local):** Es la base de datos interna de Git en tu ordenador (la carpeta oculta `.git`). Aquí se guardan permanentemente las "fotos" o versiones de tu proyecto cuando haces un `git commit`.
4. **Remote Repository (Repositorio Remoto):** La plataforma en la nube (como GitHub) donde subes tus commits con `git push` para compartir el proyecto o tener un respaldo seguro.

---

## 3. Comandos realizados durante la práctica

A continuación, se detallan los comandos de Git utilizados en SourceTree/Consola y su función:

* **`git add`**: Sirve para trasladar los archivos modificados desde el *Working Directory* al *Staging Area*. Es el paso previo para decirle a Git qué archivos queremos guardar.
* **`git commit`**: Registra de forma definitiva los cambios que estaban en el *Staging Area* dentro del *Repositorio Local*. Crea un punto de control en la historia del proyecto. Siempre va acompañado de un mensaje descriptivo (por ejemplo: `git commit -m "Añadido archivo de documentación"`).
* **`git push`**: Sube todos los commits que has guardado en tu *Repositorio Local* hacia el *Repositorio Remoto* en GitHub.
* **`git pull`**: Descarga los últimos cambios que haya en el *Repositorio Remoto* (GitHub) y los fusiona directamente en tu *Directorio de Trabajo* local. Se usa para actualizar tu proyecto si otra persona ha subido cambios.
* **`git fetch`**: Descarga la información y el historial del *Repositorio Remoto*, pero **no altera** tus archivos locales ni fusiona nada. Te permite ver qué hay de nuevo en la nube antes de decidir integrarlo.
* **`git merge`**: Fusiona dos ramas distintas. En el flujo básico, se utiliza para integrar los cambios descargados de otra rama o del repositorio remoto en tu rama actual.

> **[AQUÍ DEBES PONER TU CAPTURA DE SOURCETREE]**
> Pon una captura de pantalla de tu interfaz de SourceTree donde se vea el historial de tus commits o los comandos que has usado.
> Recuerda guardar la foto en la carpeta 'Images' con el nombre 'captura_comandos.jpg' y usar la siguiente línea:
![Historial de comandos en SourceTree](/Images/captura_comandos.jpg)

---

## 4. ¿Qué es un conflicto de Git, qué lo causa y cómo podemos solucionarlo?

### ¿Qué es y qué lo causa?
Un conflicto en Git ocurre cuando el sistema no es capaz de fusionar automáticamente dos versiones de un mismo archivo. 

Esto pasa típicamente cuando **dos personas modifican la misma línea de un mismo archivo** en ramas diferentes (o en el repositorio remoto y local) y luego intentan unirlas (`git merge` o `git pull`). Como ambas líneas son distintas, Git no sabe cuál de las dos es la correcta y se detiene, pidiendo ayuda al usuario.

### ¿Cómo se soluciona?
1. **Identificar el conflicto:** Git nos avisará indicando qué archivo está en conflicto. Al abrir ese archivo, veremos unas marcas como estas:
   ```text
   <<<<<<< HEAD
   Código o texto que tú escribiste en tu rama local
   =======
   Código o texto que escribió la otra persona en GitHub
   >>>>>>> nombre_de_la_otra_rama