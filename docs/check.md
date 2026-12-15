## A1

```
--paso-menos-1: clamp(0.8333rem, 0.8111rem + 0.099vw, 0.9rem);
```

Según la documentación el tamaño mínimo es 16px y el máximo es 18px.
El termino rem es obligatorio porque un tamaño solo en vw no crece ampliando el texto e incumple la

```
Docente: la normativa es WCAG 1.4.4
```

```
color: var(--color-acento);
```
Este trozo de código estable el tema para el color del elemento con los valores primitivos establecidos en el _token.scss:

```
"acento": ("acento-700", "acento-400"),
```

```
Docente: haberme indicado que la función var permite acceder al valor de una variable css, en este caso --color-acento. y que --color-acento es una varibale que sirve entre otras cosas para que si mañana cambia el color corporativo, solo se toca esta variable y esta línea sigue igual. Además el token que debías buscar es --color-acento y no acento.
```

## A2
Para trabajar en una empresa con un equipo me planteria el uso de Figma como alternativa ya que una de sus ventajas es que te permite trabajar en simultaneo con tus compañeros. Por otro lado hay gente que prefiere trabajar directamente con el codigo lo que supone una desventaja ya que no dispone de algo similar

```
Docente: Te indicaría justo lo contrario, el código que genera Figma no es mantenible, mientras que trabajar con el código te otorga control total del desarrallo, aunque es cierto, que para el diseño de la interfaz trajar con Figma es una ventaja por el trabajo en equipo (como bien has comentado) y otorga un prototipo navegable.
```
## A3

--color-acento

1. Este token pasa por _tokens.scss, _index.scss.

```
Docente: También pasa por _elementos.scss, _aviso.scss, _boton.scss etc.
```
2. Porque Stylelint marca @import como error y será eliminado en la versión 3 por lo que hace que el código no sea escalable.
```
Docente: 
@use carga cada módulo una sola vez y con espacio de nombres, sin variables globales que choquen
@forward reexporta los módulos desde un _index.scss.
```

3. Falso, porque Chrome solo lee estilos.css
```
Docente: porque los navegadores sólo interpretan css
```
## A4

1. Se llegará desde el menú principal mediante un elemento <a> dentro del <header>
2. Se vuelve a través del menú principal
3. Cabecera -> Menú: Incidencias -> incidencias.html .
4. Debe ir ya que comprobando en diferentes pantallas gracias a chrome vemos que aún tenemos espacio suficiente para hacerlo responsive.
