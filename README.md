# Práctica 4.1 Repaso de selectores, cascada y depuración de estilos en CSS

En esta práctica trabajaremos con los diferentes **selectores CSS** vistos en la *Unidad 4.1*, así como con los mecanismos que utiliza el navegador para resolver
los conflictos entre diferentes reglas de estilo.

Además, utilizaremos las **herramientas de desarrollo del navegador** para analizar, comprobar y modificar los estilos aplicados a los elementos HTML.

## Parte 1 Aplicación de selectores CSS

Entorno de trabajo: Visual Studio Code.

A partir del documento HTML del repositorio [(ejercicio4.1.html)](https://github.com/javiertraseira/practica4-1-DI/blob/main/ejercicio4.1.html), realiza las siguientes tareas:

1. Añade los **selectores CSS** que falten para aplicar las reglas deseadas.

   Cada regla CSS incluye un comentario descriptivo en el que se explica a qué elementos debe aplicarse.

2. Comprueba en el navegador que cada regla se aplica únicamente a los elementos indicados en el comentario.

3. Separa el código CSS de la etiqueta `style` a un fichero externo denominado `estilos.css`, al que harás referencia desde la cabecera del documento HTML.

4. Comprueba que el resultado visual no ha cambiado tras separar el código CSS.

👉 No se permite modificar la estructura del documento HTML ni añadir nuevos atributos `class` o `id` para resolver los ejercicios.

ℹ️ Se recomienda utilizar *Visual Studio Code* para editar el código y previsualizar el resultado. No utilices herramientas de IA para resolver el ejercicio.

## Parte 2 Análisis de la cascada y especificidad

**Entorno de trabajo:** [CodePen](https://codepen.io/).

CodePen es un editor web que permite trabajar con HTML y CSS y visualizar los resultados en tiempo real.

Para cada ejercicio:

1. Crea un nuevo *Pen* e introduce el código HTML y CSS proporcionado en sus correspondientes paneles.
2. Analiza las reglas CSS, calcula la especificidad de los selectores implicados y responde a las preguntas planteadas.
3. Comprueba tus respuestas utilizando el **inspector de elementos** del navegador (F12).
4. Guarda el ejercicio e incluye su enlace en el fichero `README.md` de la práctica.

Incluye una captura del inspector por ejercicio en la que se puedan observar las declaraciones aplicadas y, cuando corresponda, las declaraciones descartadas.

### Ejercicio 2.1. Especificidad

Dado el siguiente código HTML:

```html
<div id="menu">
    <ul>
        <li class="activo">Inicio</li>
        <li>Servicios</li>
        <li>Contacto</li>
    </ul>
</div>
```

Y su correspondiente CSS:

```css
#menu ul li {
    color: gray;
}

#menu .activo {
    color: blue;
}

#menu ul li.activo {
    color: red;
}
```

- ¿De qué color será el texto del primer `li`?
- ¿De qué color serán los elementos restantes?
- ¿Cambiaría el resultado si invirtiéramos el orden de las tres reglas CSS? Justifica tu respuesta.


### Ejercicio 2.2. Herencia e importancia

Dado el siguiente código HTML:

```html
<div class="destacado">
    <p>Este es un párrafo destacado.</p>
</div>
```

Y su correspondiente CSS:

```css
body {
    color: gray;
}

.destacado {
    color: green !important;
}

p {
    color: blue;
}
```

- ¿De qué color se visualizará el texto del párrafo?
- ¿Por qué la declaración `!important` afecta o no afecta al resultado?
- ¿Qué ocurriría si elimináramos la regla correspondiente al selector `p`?
- ¿Qué diferencia existe entre aplicar una propiedad directamente a un elemento y recibirla mediante herencia?

👉 Comprueba ambos resultados utilizando el inspector del navegador.


### Ejercicio 2.3. Pseudoclases y orden

Dado el siguiente código HTML:

```html
<a href="https://ejemplo.com" class="link-rojo especial">
    Este es un enlace importante.
</a>
```

Y su correspondiente CSS:

```css
a.link-rojo {
    color: red;
}

.especial {
    color: blue;
}

a:hover {
    color: green;
}
```

- ¿De qué color se visualizará el enlace inicialmente?
- ¿De qué color será cuando el usuario pase el ratón sobre él?
- ¿Qué ocurriría si colocásemos la regla `a:hover` al principio de la hoja de estilos?

Utiliza las herramientas de desarrollo del navegador para forzar el estado `:hover` del enlace y comprobar las reglas aplicadas.


## Parte 3. Resolución de conflictos CSS

En los siguientes ejercicios deberás modificar una hoja de estilos existente para conseguir un resultado visual concreto.

Para resolverlos deberás respetar las siguientes **restricciones**:

- No modificar el código HTML proporcionado.
- No añadir clases ni identificadores a los elementos HTML.
- No eliminar ni modificar las reglas CSS originales.
- No utilizar `!important`.
- No utilizar estilos en línea mediante el atributo `style`.
- Añadir únicamente las reglas CSS necesarias.

Para cada ejercicio deberás entregar el código CSS añadido, una breve
justificación de los selectores utilizados y una captura del resultado.


### Ejercicio 3.1. Conflictos entre selectores

Dado el siguiente código HTML:

```html
<div id="principal">
    <p class="destacado">Primer párrafo</p>
    <p>Segundo párrafo</p>

    <section>
        <p class="destacado">Tercer párrafo</p>
    </section>
</div>
```

Y su correspondiente CSS:

```css
p {
    color: blue;
}

.destacado {
    color: green;
}

#principal p {
    color: red;
}

section p {
    color: orange;
}
```

Antes de modificar el código, identifica qué color tiene cada uno de los párrafos y por qué.

Añade las reglas CSS necesarias para conseguir el siguiente resultado:

| Elemento       | Color deseado  |
|----------------|----------------|
| Primer párrafo | Verde 🟢      |
| Segundo párrafo| Azul 🔵       |
| Tercer párrafo | Naranja 🟠    |

Justifica por qué las nuevas reglas prevalecen sobre las originales.



### Ejercicio 3.2. Estados de los elementos de un formulario

Dado el siguiente código HTML:

```html
<form id="registro">
    <label>Nombre:</label>
    <input type="text">

    <label>Correo electrónico:</label>
    <input type="email">

    <label>Código de usuario:</label>
    <input type="text" disabled>

    <button type="submit">Registrarse</button>
</form>
```

Y su correspondiente CSS:

```css
#registro input {
    border: 2px solid gray;
    background-color: white;
    padding: 8px;
}

#registro button {
    background-color: blue;
    color: white;
    padding: 10px;
}
```

Añade las reglas CSS necesarias para conseguir los siguientes comportamientos:

- Los campos de texto tendrán un borde verde cuando tengan el foco.
- El campo deshabilitado tendrá un fondo gris claro y un borde gris.
- El botón tendrá un fondo azul oscuro cuando se pase el ratón sobre él.
- El botón tendrá un fondo verde mientras se esté pulsando.

Comprueba los diferentes estados utilizando tanto el ratón y el teclado como las herramientas de desarrollo del navegador.


Dado el siguiente código HTML:

```html
<div id="catalogo">
    <h2>Productos disponibles</h2>

    <ul>
        <li>Monitor</li>
        <li class="oferta">Teclado</li>
        <li>Ratón</li>
        <li class="oferta">Webcam</li>
    </ul>

    <p>Precios con IVA incluido.</p>
    <p>Disponibilidad sujeta a existencias.</p>
</div>
```

Y su correspondiente CSS:

```css
#catalogo li {
    background-color: white;
    color: black;
    padding: 10px;
}

#catalogo p {
    color: gray;
}
```

Añade las reglas CSS necesarias para conseguir el siguiente resultado:

- Los elementos de la lista situados en posiciones pares tendrán un fondo gris claro.
- El primer elemento de la lista aparecerá en negrita.
- Los productos con la clase `oferta` tendrán el texto de color rojo y mostrarán la palabra «OFERTA» al final de su nombre mediante un pseudoelemento.
- Únicamente el párrafo situado inmediatamente después de la lista aparecerá en cursiva.