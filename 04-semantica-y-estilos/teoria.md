# Módulo 04: Semántica y estilos básicos

> Estado: en progreso.

## Semántica: etiquetas con significado

Un `div` agrupa, pero no dice qué es. Las etiquetas semánticas **describen el rol** de cada parte de la página. Ayudan a los lectores de pantalla, a Google (SEO) y a ti, que lees mejor tu propio código.

```html
<body>
  <header>
    <h1>Título del sitio</h1>
    <nav>
      <a href="index.html">Inicio</a>
      <a href="contacto.html">Contacto</a>
    </nav>
  </header>

  <main>
    <section>
      <h2>Una sección</h2>
      <article>
        <h3>Un artículo independiente</h3>
        <p>Contenido...</p>
      </article>
    </section>

    <aside>
      <p>Contenido secundario (datos extra, publicidad).</p>
    </aside>
  </main>

  <footer>
    <p>Pie de página, autor, derechos.</p>
  </footer>
</body>
```

| Etiqueta | Para qué sirve |
|----------|----------------|
| `header` | Encabezado de la página o de una sección (título, logo, menú) |
| `nav` | Bloque de enlaces de navegación |
| `main` | Contenido principal. **Solo uno** por página |
| `section` | Sección temática, normalmente con su `h2` |
| `article` | Contenido que tiene sentido por sí solo (noticia, reseña, tarjeta) |
| `aside` | Contenido relacionado pero secundario |
| `footer` | Pie de página o de una sección |

Regla práctica: si nada de esto encaja, entonces sí usa un `div`.

## Qué es CSS

CSS (Cascading Style Sheets) es el lenguaje que da **aspecto** a la página. HTML pone la estructura; CSS pone colores, tamaños, espacios y posiciones.

Una regla de CSS tiene esta forma:

```css
selector {
  propiedad: valor;
}
```

```css
h1 {
  color: darkred;
  text-align: center;
}
```

- **Selector:** qué elementos se estilizan.
- **Propiedad:** qué característica se cambia.
- **Valor:** cómo se cambia.
- Cada declaración termina en `;`.

## Tres formas de agregar CSS

### 1. CSS inline (en la etiqueta)
```html
<p style="color: blue; font-size: 20px;">Texto azul</p>
```
Solo afecta a esa etiqueta. Sirve para pruebas rápidas, pero es incómodo de mantener.

### 2. CSS interno (en `<style>`)
```html
<head>
  <style>
    p { color: blue; }
  </style>
</head>
```
Afecta a toda esa página, pero no se comparte con otras.

### 3. CSS externo (archivo `.css`)
Archivo `estilos.css`:
```css
p { color: blue; }
```
Y en el `<head>` del HTML:
```html
<link rel="stylesheet" href="estilos.css" />
```
Un solo archivo puede dar estilo a **muchas páginas**. Es la forma profesional y la que más vas a usar.

| Tipo | Dónde va | Alcance |
|------|----------|---------|
| Inline | Atributo `style` | Una etiqueta |
| Interno | `<style>` en el `head` | Una página |
| Externo | Archivo `.css` + `<link>` | Muchas páginas |

### ¿Cuál gana si chocan?
Por lo general, el más cercano a la etiqueta: **inline** gana a interno y externo. Entre interno y externo manda el que aparece **después**.

## Selectores básicos

```css
/* Por etiqueta: todos los p */
p { color: gray; }

/* Por clase: todos los que tengan class="destacado" (lleva punto) */
.destacado { background-color: yellow; }

/* Por id: el que tenga id="top" (lleva #) */
#top { text-align: center; }

/* Varios a la vez */
h1, h2, h3 { font-family: Arial, sans-serif; }

/* Elementos dentro de otros */
nav a { text-decoration: none; }
```

- `.nombre` selecciona por `class`.
- `#nombre` selecciona por `id`.

## Propiedades básicas

| Propiedad | Qué hace | Ejemplo |
|-----------|----------|---------|
| `color` | Color del texto | `color: #333;` |
| `background-color` | Color de fondo | `background-color: lightgray;` |
| `font-family` | Tipo de letra | `font-family: Arial, sans-serif;` |
| `font-size` | Tamaño de letra | `font-size: 18px;` |
| `font-weight` | Grosor | `font-weight: bold;` |
| `text-align` | Alineación | `text-align: center;` |
| `border` | Borde | `border: 1px solid black;` |
| `margin` | Espacio **por fuera** de la caja | `margin: 20px;` |
| `padding` | Espacio **por dentro** de la caja | `padding: 10px;` |
| `width` | Ancho | `width: 80%;` |

### Formas de escribir colores
```css
color: red;              /* nombre */
color: #ff0000;          /* hexadecimal */
color: rgb(255, 0, 0);   /* rgb */
```

## El modelo de caja

Todo elemento es una caja con capas, de adentro hacia afuera:

1. **Contenido:** el texto o imagen.
2. **Padding:** espacio entre el contenido y el borde.
3. **Border:** el borde.
4. **Margin:** espacio entre esta caja y las demás.

```css
.tarjeta-jefe {
  border: 2px solid darkred;
  padding: 15px;
  margin: 20px 0;
}
```

## Comentarios en CSS

```css
/* Esto es un comentario en CSS */
```

(No se usa `<!-- -->` como en HTML.)

## Experimentos
- **Inline vs interno vs externo:** ___
- **Cuál gana cuando chocan:** ___
- **Selector de clase vs id:** ___
- **margin vs padding:** ___
- **Olvidar el `;` o la llave `}`:** ___
- **Ruta incorrecta en el `<link>`:** ___

## Lo que aprendí
- ___
- ___

## Pendiente
- [ ] Ejercicio: semántica (cambiar `div` por etiquetas semánticas)
- [ ] Ejercicio: los tres tipos de CSS
- [ ] Ejercicio: selectores y modelo de caja
- [ ] Proyecto: darle diseño a una de mis páginas con CSS externo
- [ ] Completar "Lo que aprendí"