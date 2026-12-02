# Practica 1 y 2 - Git y GitHub U4.

## **Autor**: Àngel Miguel de Jesús Rodríguez.

#### **Fecha**: 30 de Nov, 2026

### Fundamentos de Ingenieria en Software.

# Practica 1

# Práctica de Git y GitHub

## Paso 1. Crear la carpeta e iniciar el repositorio

Se creó la carpeta de trabajo y se inicializó el repositorio local con Git.

![Paso 1](./img/Imagen%20pegada.png)

## Paso 2. Revisar el estado del repositorio

Se verificó el estado inicial del repositorio, comprobando que todavía no existían commits.

![Paso 2](<./img/Imagen%20pegada%20(2).png>)

## Paso 3. Crear el primer archivo

Se creó el archivo `pendientes.md` utilizando la redirección `>`, que permite escribir contenido en un archivo.

![Paso 3](<./img/Imagen%20pegada%20(3).png>)

## Paso 4. Agregar el archivo al staging y realizar el primer commit

Se agregó el archivo al área de preparación (_staging_) y se registró el primer commit.

![Paso 4](<./img/Imagen%20pegada%20(4).png>)

## Paso 5. Realizar un segundo cambio

Se añadieron nuevas líneas al archivo mediante la redirección `>>`, que permite agregar contenido sin sobrescribir el existente. Después se revisaron y confirmaron los cambios.

![Paso 5](<./img/Imagen%20pegada%20(5).png>)

## Paso 6. Crear un tercer commit con un archivo nuevo

Se creó el archivo `README.md`, se agregó al staging y se realizó un nuevo commit.

![Paso 6](<./img/Imagen%20pegada%20(6).png>)

## Paso 7. Consultar el historial

Se revisó el historial de Git para comprobar los tres commits realizados.

![Paso 7](<./img/Imagen%20pegada%20(7).png>)

## Paso 8. Crear el repositorio en GitHub

Se creó el repositorio remoto `practica-git` en GitHub, dejándolo vacío para conectarlo con el repositorio local.

![Paso 8](<./img/Imagen%20pegada%20(8).png>)

## Paso 9. Conectar el repositorio local con GitHub

Se configuró el repositorio remoto y se realizó la primera subida de archivos y commits a GitHub.

![Paso 9](<./img/Imagen%20pegada%20(9).png>)

# Práctica 2: Ramas y Pull Request

## Paso 1. Asegurarse de estar actualizado

Se cambió a la rama principal `master` y se actualizaron los archivos locales con los cambios del repositorio remoto.

![Paso 1](<./img/Imagen%20pegada%20(10).png>)

## Paso 2. Crear una rama nueva

Se creó la rama `agrega-seccion-metas` para trabajar de manera independiente sin modificar directamente la rama principal.

![Paso 2](<./img/Imagen%20pegada%20(11).png>)

## Paso 3. Hacer cambios en la rama

Se agregó una sección llamada **Metas** al archivo `README.md`, utilizando redirecciones para añadir contenido sin sobrescribir el existente. Después se revisaron y confirmaron los cambios.

![Paso 3](<./img/Imagen%20pegada%20(12).png>)

## Paso 4. Comprobar que master no cambió

Se verificó que los cambios realizados en `agrega-seccion-metas` no aparecieran en `master`. Posteriormente, se regresó a la rama de trabajo para comprobar que la sección estuviera presente.

![Paso 4](<./img/Imagen%20pegada%20(13).png>)

## Paso 5. Subir la rama a GitHub

Se publicó la rama `agrega-seccion-metas` en GitHub para que estuviera disponible en el repositorio remoto.

![Paso 5](<./img/Imagen%20pegada%20(14).png>)

## Paso 6. Abrir el Pull Request

Se creó un Pull Request desde `agrega-seccion-metas` hacia `master`, permitiendo revisar las modificaciones antes de fusionarlas.

![Paso 6](<./img/Imagen%20pegada%20(15).png>)

## Paso 7. Fusionar (Merge)

Se aprobó y confirmó la fusión del Pull Request para integrar los cambios de la rama de trabajo en `master`. Posteriormente, se eliminó la rama remota.

## Paso 8. Actualizar la copia local

Se actualizó la rama `master` con los cambios fusionados y se revisó el historial. Finalmente, se eliminó la rama local de trabajo.

![Paso 8](<./img/Imagen%20pegada%20(16).png>)

## Paso 9. Practicar cómo deshacer errores

Se realizaron dos pruebas:

- **Opción A:** Se utilizó `git restore` para descartar modificaciones que todavía no tenían un commit.
- **Opción B:** Se creó un commit con texto equivocado y posteriormente se utilizó `git revert` para generar un nuevo commit que revirtiera los cambios, conservando el historial.

Finalmente, se sincronizaron los cambios con GitHub.

![Paso 9 - Opción A](<./img/Imagen%20pegada%20(17).png>)

![Paso 9 - Opción B](<./img/Imagen%20pegada%20(18).png>)

# Practica 3

## Paso 1. Partir de un estado limpio.

trabajar en la rama que ya trabajabamos e iniciar en la rama `master`.
![paso 1](<./img/Imagen%20pegada%20(19).png>)

## Paso 2. Empezar un cambio sin terminarlo.

Creación de una rediracción para añadir el texto mostrado al final dentro del archivo `pendientes.md`.
![paso 2](<./img/Imagen%20pegada%20(20).png>)

## Paso 3. Guardar el trabajo en el stash.

`**stash:**`: _guarda temporalmente tus cambios locales sin confirmar (preparados y sin preparar) y deja tu directorio de trabajo limpio para que puedas cambiar de rama o actualizar el código sin hacer un commit._
![paso 3](<./img/Imagen%20pegada%20(21).png>)

## Paso 4. Atender la urgencia

Ese bloque de comandos crea una rama nueva, modifica el archivo README.md, guarda el cambio y luego lo fusiona con la rama principal (master):

1. **git switch -c corrige-readme:**Crea una rama nueva llamada corrige-readme y se cambia a ella automáticamente.
2. **echo "Autor: TU NOMBRE" >> README.md:** Añade la línea Autor: TU NOMBRE al final del archivo README.md (si el archivo no existe, lo crea).
3. **git add README.md:** Prepara el archivo modificado en el área de staging para incluirlo en el próximo commit.
4. **git commit -m "Agrega autor al README":** Guarda permanentemente esos cambios en el historial de la rama corrige-readme.
5. **git switch master:** Regresa a la rama principal (master).
6. **git merge corrige-readme:** Trae los cambios que hiciste en corrige-readme y los une dentro de master.

![paso 4](<./img/Imagen%20pegada%20(22).png>)

## Paso 5. Recuperar tu borrador

![paso 5](<./img/Imagen%20pegada%20(23).png>)

## seccion B. Provocar y resolver un conflicto de fusión

### paso 1. Crear dos ramas que parten del mismo punto.

Entrar a la rama _master_, crear una nueva rama llamada _version-a_ y entrar en ella
![paso 5](<./img/Imagen%20pegada%20(24).png>)

Editar la primera línea de `pendientes.md`
![paso 5](<./img/Imagen%20pegada%20(25).png>)

Ahora la otra rama, también desde master:
![paso 5](<./img/Imagen%20pegada%20(26).png>)

### paso 2. Fusionar una rama sin problema.

![paso 5](<./img/Imagen%20pegada%20(27).png>)

### paso 3. Fusionar la segunda rama de conflicto.

![paso 5](<./img/Imagen%20pegada%20(28).png>)

### paso 4. Entender las marcas del conflicto.

![paso 5](<./img/Imagen%20pegada%20(29).png>)

### paso 5. Resolver.

![paso 5](<./img/Imagen%20pegada%20(30).png>)

### paso 6. Funalizar la fusión

![paso 5](<./img/Imagen%20pegada%20(31).png>)
![paso 5](<./img/Imagen%20pegada%20(32).png>)

## Parte C.

### paso 1.

![paso 5](<./img/Imagen%20pegada%20(33).png>)

### paso 2.

![paso 5](<./img/Imagen%20pegada%20(34).png>)

### paso 3.

![paso 5](<./img/Imagen%20pegada%20(35).png>)

### paso 4.

![paso 5](<./img/Imagen%20pegada%20(36).png>)

### paso 5.

![paso 5](<./img/Imagen%20pegada%20(37).png>)

### paso 6.

![paso 5](<./img/Imagen%20pegada%20(38).png>)

## Parte D

### paso 1

![paso 5](<./img/Imagen%20pegada%20(39).png>)

### paso 2

![paso 5](<./img/Imagen%20pegada%20(40).png>)

### paso 3

![paso 5](<./img/Imagen%20pegada%20(41).png>)

### paso 4

![paso 5](<./img/Imagen%20pegada%20(42).png>)

## Parte E

![paso 5](<./img/Imagen%20pegada%20(43).png>)
