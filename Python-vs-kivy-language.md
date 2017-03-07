# Introducción

Si has llegado hasta aquí directamente y no conoces kivy te recomiendo empezar por la página de [[primeros pasos|Kivy-First-Steps]].

En estos dos ejemplos vamos a mostrar las diferencias entre python y kivy. Usaremos kivy para separar la interfaz gráfica de la funcionalidad.

# Python

En la versión de python tenemos unidas la interfaz gráfica y la funcionad de los botones. Al crecer nuestra aplicación puede hacer que el código sea más complicado de mantener. Usa la rama **buttons-grid-python** para ver el ejemplo: `git checkout buttons-grid-python`.

Y ejecuta el fichero `main.py`: `python3 main.py`.

## Comentamos el código

Dentro de la clase **ButtonsGrid** tenemos un build donde creamos toda la interfaz.

Para empezar creamos el layout, la base donde colocaremos todos los botones, en la línea 10. En el ejemplo se ha usado un **GridLayout** debido a que buscamos una interfaz de rejilla con un botón en cada celda. Para una vista más común podemos usar **BoxLayout** con orientación horizontal o vertical.

En la línea 12 empieza la magia. Al layout creado le agremaos un widget de tipo boton con un texto. Posteriormente creamos un botón con una funcionalidad básica de tipo "click" en la línea 20. A este segundo botón *customBtn* le agregamos algunas propiedades de estilo y enlazamos el método clicked al presionar el botón que simplemente mostrará el texto del botón por consola.

Terminamos agregando el resto de botones.

# Kivy

En kivy separamos la interfaz gráfica en un nuevo fichero que llamamo **buttonsgrid.kv** Si conoces yaml el formato del fichero te resultará muy familiar.

No es necesario que importemos cada librería para botones, etc. en nuestro main.py ya que kivy lo hace por defecto.

Para poder ver este ejemplo debemos cargar la rama donde se encuentra con: `git checkout buttons-grid-kivy`.

Y ejecuta el fichero `main.py`: `python3 main.py`.

## Comentamos el código

Asumimos que primero viste el código de python. Comparemos.

### main.py

Lo primero que notarás es que el `main.py` se ha reducido considerablemente. Ahora tenemos dos clases: en una agregamos un controlador para la interfaz gráfica y en la otra ejecutamos la aplicación.

Nótase que en **ButtonsGrid** le pasamos como parámetro **GridLayout**. Esto es así para que cargue la interfaz gráfica que hemos definido en `buttonsgrid.kv`.

### buttonsgrid.kv

Como mencionamos con anterioridad, buttonsgrid es similar a yaml. Vamos a echarle un vistazo más a fondo.

Empezamos agregando dos propiedades: cols y rows, para generar nuestro grid. Por defecto solo una es requerida. Podríamos crear 3 columnas y un número infinito de filas si no especificamos la propiedad `rows`.

Continuamos agregando widgets. En este simple ejemplo todos los widgets son de tipo botón con un texto salvo uno al que le agregamos algunos estilos visuales y un evento click, on press que llama kivy, que muestra el texto del botón por consola.

# Conclusiones

¿Qué te ha parecido kivy?

Personalmente opino que la separación de los elementos visuales en forma de árbol de kivy, de la propia funcionalidad, ayuda a comprender mejor nuestra aplicación y sus usos.