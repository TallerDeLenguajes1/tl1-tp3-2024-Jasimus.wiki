# TP03
## Respuestas a las preguntas del punto 6
### ¿Qué es una Wiki?
Una _wiki_ de un repositorio es **una sección para alojar información** referida al proyecto en cuestión. Se puede usar para explicar el funcionamiento de algún código, aclarar su diseño, o algún principio básico del proyecto.

### ¿Para qué suele usarse?
Un archivo README proporciona información resumida del proyecto, pero no detallada. La _wiki_ es el **espacio para detallar** aquello que es necesario detallar de tu proyecto, mediante el uso de imágenes, links, gráficos, códigos, etc.

La información dentro de una _wiki_ se puede acomodar en **páginas**, así como en subpáginas a las cuales se puede acceder mediante un enlace ubicado a la derecha de la pantalla. A su vez, el encargado puede generar links a secciones específicas dentro de cada página.

## Respuestas a las preguntas del punto 7 
### Diferencias entre memoria estática y memoria dinámica
A grandes rasgos, el uso de _memoria estática_ no cambia en tiempo de ejecución, pero el uso de _memoria dinámica_ sí lo hace.

### ¿Cuáles son las características de cada una?
En la _memoria estática_ se guarda el programa compilado, así como los datos globales dentro del programa (datos usables en cualquier parte del programa), como lo son las **funciones en librerías, estructuras, _#define's_**; en la _memoria dinámica_ se guardan aquellas variables declaradas dentro de funciones (variables locales), que se agregan al _Stack_, y las variables a las que se les ha asignado un espacio en _memoria dinámica_, que se guardan en el _heap_.

![gráfico de memoria dinámica y estática](https://github.com/TallerDeLenguajes1/tl1-tp3-2024-Jasimus/blob/main/recursos/Memoria_Din%C3%A1mica.png)
### ¿En qué casos se debe usar cada una?
El programador puede hacer uso consciente de la _memoria estática_ y la _memoria dinámica_: 

si se quiere tener acceso a una variable desde cualquier parte del código, entonces esta se debe declarar de **forma global**, la cual se guardará en la _memoria estática_. También las funciones se declaran de forma global, y la **referencia** a la función se guarda en la _memoria estática_.

Si se quiere hacer uso de una **estructura de datos** y no se conoce su tamaño con antelación, entonces esa variable debe estar almacenada en _memoria dinámica_, dentro del _heap_. Después de pedir al usuario el tamaño, se dimensiona la variable.

