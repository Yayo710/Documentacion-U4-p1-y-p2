# Practica 3 - Git y GitHub U4.

## **Autor**: Àngel Miguel de Jesús Rodríguez.

#### **Fecha**: 30 de Nov, 2026

### Fundamentos de Ingenieria en Software.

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
