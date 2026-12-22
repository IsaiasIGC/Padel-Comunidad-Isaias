# PádelComunidad 2.0 · Plantilla de partida

Proyecto integrador de **Diseño de Interfaces Web (0615) · 2.º DAW**.
Todo el alumnado parte de esta plantilla, use o no Figma.

## Puesta en marcha (2 minutos)

Requisitos: **Node.js 12.22 o superior** y **VS Code**. Compruébalo con `node -v` y `npm -v`.

Las dependencias (Sass y Stylelint) ya vienen dentro de la carpeta `node_modules`: **no hace falta ejecutar `npm install`** ni tener conexión a internet.

```bash
npm run dev        # compila scss/ → css/estilos.css y vigila cambios
```

Abre `guia.html` con **Live Preview** (clic derecho → *Show Preview*) o con tu navegador.
Al abrir la carpeta, VS Code te propondrá las extensiones recomendadas: acéptalas.

| Script | Qué hace |
| --- | --- |
| `npm run dev` | Compila en modo vigilancia mientras trabajas |
| `npm run build` | Compila una vez |
| `npm run lint` | Revisa el SCSS con las reglas del proyecto |
| `npm run check` | `build` + `lint`. **Debe terminar sin errores antes de cada commit** |

## Estructura

```text
scss/
├── main.scss          Hoja maestra: solo @use, en orden
├── _capas.scss        Orden de la cascada con @layer
├── abstracts/         No genera CSS: tokens, funciones, mixins, verificador de contraste
│   └── _tokens.scss   ← ÚNICA fuente de verdad del diseño. Empiezas aquí.
├── tokens/            Convierte los tokens Sass en Custom Properties (:root) y gestiona el tema
├── base/              Reset y estilos de etiquetas HTML (sin clases)
├── layout/            Estructura de página (contenedor, rejillas)
├── components/        Bloques BEM: botón (resuelto), turno (por hacer), guía
└── utilities/         Clases de utilidad; única capa donde se permite !important
css/estilos.css        Hoja compilada: la única que enlazan los HTML. No la edites a mano.
guia.html              Guía de estilo viva
docs/                  Ficha de caso, decisiones de diseño, registro de licencias
```

## Reglas que comprueba la plantilla

- **Contraste**: Sass detiene la compilación si un par de `$pares-contraste` no llega al mínimo, en tema claro u oscuro.
- **Stylelint**: hexadecimales solo en `_tokens.scss`, especificidad máxima (0,2,0), nada de IDs ni `!important`, BEM, anidado ≤ 3, prohibido `@import`.

## Ruta A · Vengo de Figma

1. En Figma, abre el panel de **Variables** (*Local variables*).
2. Copia cada color a `$primitivos` y cada alias a `$tema` en `scss/abstracts/_tokens.scss`.
3. Copia tamaños de texto, espaciados y radios **en px**: la plantilla los convierte a rem.
4. No copies código de plugins de Figma: genera posiciones absolutas y medidas fijas.

## Mediciones de `<main>`

Se ha medido el porcentaje del área visible del elemento `<main>` respecto al área total del viewport en las páginas Turnos y Confirmar reserva.

| Página | Viewport | Porcentaje | Captura |
| --- | --- | ---: | --- |
| Turnos | 390 × 844 | 74,1 % | [Ver captura](docs/medidas/index-390.png) |
| Turnos | 768 × 1024 | 80,8 % | [Ver captura](docs/medidas/index-768.png) |
| Turnos | 1440 × 900 | 71,6 % | [Ver captura](docs/medidas/index-1440.png) |
| Confirmar reserva | 390 × 844 | 62,3 % | [Ver captura](docs/medidas/reserva-390.png) |
| Confirmar reserva | 768 × 1024 | 80,8 % | [Ver captura](docs/medidas/reserva-768.png) |
| Confirmar reserva | 1440 × 900 | 71,6 % | [Ver captura](docs/medidas/reserva-1440.png) |

Todas las mediciones se encuentran dentro del rango establecido, entre el 50 % y el 85 % del área visible del viewport.

**Nota sobre la navegación inferior en móvil:** Se ha comprobado el área de solapamiento de la barra de navegación fija con `<main>` a 390 × 844 px. En las dos páginas no existe solapamiento, por lo que los porcentajes reales se mantienen: Turnos, 73,2 %, y Confirmar reserva, 66,9 %.

## Commits

Un commit al final de cada sesión: `S01: tokens de color del caso 07`.

## Conflictos de cascada y especificidad CSS

### Conflicto n.º 1 · Ejemplo de prioridad entre capas: layout frente a base

Para analizar la prioridad de las capas, planteamos un conflicto entre dos reglas que modifican la propiedad `padding-block` del elemento `main`.

**Regla de base (existente en `scss/base/_elementos.scss`):**

```scss
@layer base {
  main {
    padding-block: var(--espacio-l);
  }
}
```

Especificidad: **(0,0,1)**.

**Regla de layout (hipotética):**

```scss
@layer layout {
  main {
    padding-block: var(--espacio-s);
  }
}
```

Especificidad: **(0,0,1)**.

Ambos selectores tienen la misma especificidad. Sin embargo, gana la regla de `layout`, porque la capa `layout` aparece después de `base` en la declaración de `scss/_capas.scss`:

```scss
@layer reset, tokens, base, layout, components, utilities;
```

Por tanto, el valor aplicado sería `var(--espacio-s)`.

**Conclusión:** cuando dos reglas pertenecen a capas diferentes, la prioridad de las capas se resuelve antes que la especificidad. En este caso, `layout` prevalece sobre `base`.


### Conflicto n.º 2 · Módulo condicional de invitados

En el módulo condicional de invitados se enfrentan dos reglas que modifican la propiedad `display` del aviso de pago.

**Regla general del componente (en `scss/components/_aviso.scss`):**

```scss
.aviso {
  display: grid;
}
```

Especificidad: **(0,1,0)**.

Capa: `components`.

**Regla condicional (en `scss/components/_aviso.scss`):**

```scss
.reserva__formulario:has(:where([name="invitados"][value="0"]:checked)) .aviso {
  display: none;
}
```

Especificidad: **(0,2,0)**.

Capa: `components`.

Gana la regla condicional porque ambas pertenecen a la misma capa y su especificidad es mayor. Por tanto, cuando se selecciona la opción de cero invitados, el aviso queda oculto.

**Conclusión:** al pertenecer a la misma capa, la especificidad determina qué regla prevalece.

#### Cálculo de especificidad

A continuación se calcula la especificidad de dos selectores que realizan la misma función, pero tienen una especificidad diferente.

**Primer selector:**

```scss
.reserva__formulario:has([name="invitados"][value="0"]:checked) .aviso
```

Desglose:
- `.reserva__formulario`: (0,1,0), por ser una clase.
- `:has(...)`: (0,3,0), por los selectores `[name="invitados"]`, `[value="0"]` y `:checked`.
- `.aviso`: (0,1,0), por ser una clase.

**Especificidad total: (0,5,0).**

**Segundo selector:**

```scss
.reserva__formulario:has(:where([name="invitados"][value="0"]:checked)) .aviso
```

Desglose:
- `.reserva__formulario`: (0,1,0), por ser una clase.
- `:has(:where(...))`: (0,0,0), porque `:where()` siempre aporta especificidad cero.
- `.aviso`: (0,1,0), por ser una clase.

**Especificidad total: (0,2,0).**

**Conclusión:** Stylelint rechazaría el primer selector porque su especificidad (0,5,0) supera el máximo permitido por la configuración del proyecto (0,2,0). El segundo selector sí cumple el límite gracias a `:where()`.


#### Experimento 1 · Prioridad de las capas

Para comprobar la prioridad de las capas, movimos temporalmente la regla condicional que oculta el aviso desde `components` hasta `layout`.

Las dos reglas enfrentadas fueron:

**Regla general del componente:**

```scss
.aviso {
  display: grid;
}
```

- Especificidad: **(0,1,0)**.
- Capa: `components`.

**Regla condicional:**

```scss
.reserva__formulario:has(:where([name="invitados"][value="0"]:checked)) .aviso {
  display: none;
}
```

- Especificidad: **(0,2,0)**.
- Capa: `layout` (durante el experimento).

Al seleccionar la opción de cero invitados, el aviso siguió visible, aunque la regla condicional tenía mayor especificidad.

Esto ocurre porque el orden de las capas se resuelve antes que la especificidad. En `scss/_capas.scss` se establece el siguiente orden:

```scss
@layer reset, tokens, base, layout, components, utilities;
```

Por tanto, `components` tiene prioridad sobre `layout` y prevalece la declaración `display: grid` de `.aviso`.

**Conclusión:** cuando dos declaraciones normales pertenecen a capas diferentes, prevalece la capa que aparece más adelante en el orden establecido, independientemente de la especificidad de sus selectores.

Después del experimento, devolvimos la regla condicional a su capa original, `components`, para recuperar el funcionamiento del módulo.

#### Experimento 2 · Prioridad por orden de aparición

Para comprobar cómo influye el orden de las reglas, colocamos temporalmente el bucle `@for` antes de la regla que oculta todos los importes.

Las dos reglas enfrentadas fueron:

**Regla que muestra el importe seleccionado:**

```scss
.reserva__formulario:has(:where([name="invitados"][value="2"]:checked)) .aviso__total--2 {
  display: inline;
}
```

- Especificidad: **(0,2,0)**.
- Capa: `components`.

**Regla que oculta todos los importes:**

```scss
.reserva__formulario .aviso__total {
  display: none;
}
```

- Especificidad: **(0,2,0)**.
- Capa: `components`.

Al seleccionar dos invitados, el importe de 4,00 € no aparecía porque la regla que lo ocultaba estaba situada después del bucle `@for`.

Ambas reglas tienen la misma especificidad y pertenecen a la misma capa. Por tanto, prevalece la que aparece más tarde en la hoja de estilos.

**Conclusión:** cuando dos reglas tienen la misma prioridad y modifican la misma propiedad, decide el orden de aparición. Para que funcione correctamente, la regla que oculta todos los importes debe aparecer antes del bucle `@for`, que muestra el importe correspondiente a la opción seleccionada.

Después del experimento, restauramos el orden original y comprobamos que el importe de 4,00 € volvía a mostrarse correctamente.

### Conflicto n.º 3 · Tema oscuro frente a impresión

Al seleccionar el tema oscuro, se enfrentan dos reglas que modifican la propiedad `color-scheme`: la del tema oscuro y la de la hoja de impresión.

**Regla del tema oscuro (en `scss/tokens/_index.scss`):**

```scss
:where(:root:has([name="tema"][value="oscuro"]:checked)) {
  color-scheme: dark;
}
```

- Especificidad: **(0,0,0)**, porque `:where()` anula la especificidad de todo su contenido.
- Capa: `tokens`.

**Regla de impresión (en `scss/themes/_impresion.scss`):**

```scss
@layer impresion {
  @media print {
    :root {
      color-scheme: light;
    }
  }
}
```

- Especificidad: **(0,1,0)**, por el selector `:root`.
- Capa: `impresion`.

Al imprimir con el tema oscuro seleccionado, el papel aparece en claro porque la capa `impresion` tiene prioridad sobre la capa `tokens`. Esto se debe al orden establecido en `scss/_capas.scss`:

```scss
@layer reset, tokens, base, layout, components, impresion, utilities;
```

Aunque el selector de impresión tiene también mayor especificidad, el factor determinante es que `impresion` aparece después de `tokens`.

Además, la hoja de impresión sustituye los valores de los tokens de color por los definidos en el mapa `$impresion`, utilizando blanco y negro para el papel.

**Conclusión:** las capas permiten que los estilos de impresión prevalezcan sobre los temas de pantalla sin necesidad de aumentar la especificidad ni utilizar `!important`. Así, el documento se imprime con fondo blanco y texto negro independientemente del tema seleccionado.

## Estilos en línea

El único `style` del proyecto se utiliza en las barras de ocupación de `mis-turnos.html`:

```html
<span class="ocupacion" style="--ocupacion: 75%">3 de 4 plazas</span>
```

Se utiliza para indicar el porcentaje de ocupación de cada reserva, ya que puede cambiar de una fila a otra. El diseño de la barra se controla desde el archivo `_ocupacion.scss`.

No sería buena idea poner directamente `width` y `background` en el HTML, porque estaríamos mezclando los datos con los estilos. Es mejor mantener el diseño en los archivos SCSS para poder modificarlo y reutilizarlo más fácilmente.
