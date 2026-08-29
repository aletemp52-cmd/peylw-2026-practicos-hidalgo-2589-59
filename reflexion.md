# Reflexión Aplicada - Trabajo Práctico

### 1. Token Único Generado
`hidalgo-2589-59`

### 2. Salida de git status antes de realizar el primer commit
```text
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.html

nothing added to commit but untracked files present (use "git add" to track)
```

### 3. Diferencia entre el área de preparación (staging area) y el directorio de trabajo (working directory)

* **Directorio de Trabajo (Working Directory):** Es el espacio físico en mi computadora donde se encuentran los archivos reales del proyecto (como el archivo `index.html`). Aquí es donde creo, edito o elimino el código. Los cambios en esta zona están "libres" y Git los detecta en color rojo, pero todavía no los está controlando ni guardando de forma oficial.
* **Área de Preparación (Staging Area):** Es una zona intermedia, una especie de "sala de espera" virtual. Cuando ejecuto el comando `git add`, muevo los archivos del directorio de trabajo a esta área. Sirve para seleccionar de manera exacta y precisa qué cambios o archivos específicos quiero incluir en mi próximo punto de guardado (commit), actuando como un paso de confirmación previo antes de consolidar el historial.
