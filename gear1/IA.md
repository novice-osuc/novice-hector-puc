<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>
```
# Es primera vez que voy a utilizar html y me mandaron a hcer una tarea, que es lo que tengo que hacer o que es lo que debo hacer: <h1 align="center">Misión 1: Las bases (HTML Semántico)</h1>
```

En esta misión construirán los cimientos de su proyecto empleando exclusivamente HTML semántico. El propósito es estructurar contenido con una jerarquía lógica que sea comprensible para navegadores, desarrolladores y tecnologías de asistencia.

### 1. Objetivo

Desarrollar una página principal y al menos tres artículos interconectados, aplicando las etiquetas semánticas correctas para definir la estructura. Se evaluará la intención y jerarquía del contenido por sobre el diseño visual; el objetivo es evitar el uso de contenedores genéricos para resolver la maquetación.

### 2. Temática

El sitio debe mantener una línea temática consistente transversal a todo el proyecto (por ejemplo: Librería Digital, Blog Personal o Portal de Noticias). El objetivo es que la portada y los artículos se perciban cohesionados como un producto único, no como páginas aisladas.

### 3. Estructura mínima

```
Como punto de partida, deben crear un archivo `index.html` en el directorio `gear1`, definiendo la estructura estándar de un documento (`<html>`, `<head>`, `<body>`). La composición del contenido debe apoyarse en etiquetas como `<header>`, `<main>`, `<section>` y `<article>`, limitando el uso de `<div>` estrictamente a casos donde no exista una alternativa semántica. El código debe ser autodescriptivo.
```


### 4. Contenido requerido

El proyecto debe incluir un mínimo de **3 artículos** (entradas, noticias o reseñas, según la temática elegida). Cada artículo debe residir en un archivo `.html` independiente (ej. `articulo_1.html`) y todos deben ser accesibles mediante enlaces funcionales desde el `index.html`.

*Ejemplo de artículo enlazado desde el index:*

```html
<article>
  <a href="como_usar_git.html">
    <h2>Cómo usar Git</h2>
  </a>
  <p>En esta entrada verán los comandos básicos...</p>
</article>
```


### 5. Flujo de entrega

El desarrollo debe aislarse en una rama dedicada (por ejemplo, `mision-1`) para mantener un historial limpio. Al finalizar, deben abrir un *Pull Request* (PR) hacia la rama `main` con el título `Misión 1 - [Breve descripción]` y completar la *checklist* de la plantilla.

> **Regla de oro:** Tienen prohibido realizar *merge* de sus propios PRs. Un mentor revisará el código y aprobará la integración.

### 6. Política de IA y recursos

El uso de Inteligencia Artificial se limita estrictamente a la resolución de dudas teóricas y apoyo conceptual. Para garantizar la transparencia del proceso de aprendizaje, es obligatorio registrar los enlaces de sus conversaciones con la IA en el archivo `IA.md`.

**Guía recomendada:**
[HTML Semántico: Qué es y buenas prácticas](https://es.semrush.com/blog/html-semantico/)

Te explico exactamente qué hacer y luego te creo los archivos listos para entregar.

## Resumen de la tarea

Debes construir un mini sitio web usando **solo HTML semántico** (sin CSS, sin JavaScript). La misión requiere:

- Un archivo `index.html` (página principal)
- Al menos **3 artículos** en archivos HTML separados (ej. `articulo_1.html`)
- Todo dentro de una carpeta `gear1/`

```
- Usar etiquetas semánticas: `<header>`, `<main>`, `<section>`, `<article>`, `<footer>`, etc. — **evitar `<div>`**
```


## Qué hace cada etiqueta semántica

| Etiqueta | Propósito |
| :-- | :-- |
| `<header>` | Cabecera del sitio o sección (logo, título, nav) |
| `<nav>` | Barra de navegación con enlaces |
| `<main>` | Contenido principal de la página (solo uno por página) |
| `<section>` | Agrupa contenido relacionado temáticamente |
| `<article>` | Contenido independiente y autocontenido (una entrada, una reseña) |
| `<aside>` | Contenido secundario relacionado (sidebar) |
| `<footer>` | Pie de página |
| `<time>` | Fechas/horas con formato semántico |

## Temática sugerida

Dado que estudias Ciencias de la Computación, te propongo un **Blog de Computación** — es coherente, tienes conocimiento real del tema, y los artículos se conectan naturalmente.

Ahora te genero los 4 archivos HTML listos:

---

## ¿Qué es `<nav>`?

`<nav>` es una etiqueta semántica de HTML5 que **marca una sección de la página dedicada a enlaces de navegación** — es decir, los enlaces que le permiten al usuario moverse entre las páginas o secciones del sitio.[^2_2]

```
Piénsalo así: es como un `<div>` contenedor, pero con significado. Al usar `<nav>`, le estás diciendo al navegador, a Google y a los lectores de pantalla *"aquí hay un menú de navegación"*.[^2_1]
```


## ¿Cómo se usa?

La estructura típica es `<nav>` con una lista de enlaces adentro:

```html
<nav>
  <ul>
    <li><a href="index.html">Inicio</a></li>
    <li><a href="articulo_1.html">Artículo 1</a></li>
    <li><a href="articulo_2.html">Artículo 2</a></li>
    <li><a href="articulo_3.html">Artículo 3</a></li>
  </ul>
</nav>
```

```
También puedes poner los enlaces directamente sin lista, aunque la lista (`<ul>` + `<li>`) es la práctica más común.[^2_5]
```


## ¿Dónde va dentro de tu tarea?

```
Para tu `index.html`, el `<nav>` normalmente va **dentro del `<header>`**:
```

```html
<header>
  <h1>Mi Blog de Computación</h1>
  <nav>
    <ul>
      <li><a href="index.html">Inicio</a></li>
      <li><a href="articulo_1.html">Punteros en C</a></li>
      <li><a href="articulo_2.html">SQL Avanzado</a></li>
      <li><a href="articulo_3.html">Git desde cero</a></li>
    </ul>
  </nav>
</header>
```


## ¿Cuándo NO usar `<nav>`?

No todo grupo de enlaces merece un `<nav>`. Solo úsalo para **bloques de navegación importantes**, como:[^2_4]

- El menú principal del sitio
- Una tabla de contenidos
- Links de secciones principales

```
Para enlaces secundarios (como links a redes sociales en el footer), simplemente usa `<a>` sin envolverlos en `<nav>`.
```

<span style="display:none">[^2_10][^2_3][^2_6][^2_7][^2_8][^2_9]</span>

<div align="center">⁂</div>

[^2_1]: https://lenguajehtml.com/html/semantica/etiqueta-html-nav/

[^2_2]: https://developer.mozilla.org/es/docs/Web/HTML/Reference/Elements/nav

[^2_3]: https://www.youtube.com/watch?v=zi-ZDEjQkjM

[^2_4]: https://joseramonbernabeu.com/pregunta/para-que-se-utiliza-la-etiqueta-nav/

[^2_5]: https://mayoralven.com/blog/etiqueta-nav-en-html.php

[^2_6]: https://htmldesdecero.es/etiquetas/nav/

[^2_7]: https://simplicitytree.com/uso-del-elemento-nav-en-html/

[^2_8]: https://www.youtube.com/watch?v=6G6x37A0hv4

[^2_9]: https://www.youtube.com/watch?v=h0dFPQQoORI

[^2_10]: https://es.stackoverflow.com/questions/234948/dónde-es-correcto-anidar-la-etiqueta-nav-nav-para-crear-un-menú-en-html5


---

# y cual es la diferencia con <a>

Son dos cosas completamente distintas y se usan juntas, no en lugar una de la otra:


|  | `<a>` | `<nav>` |
| :-- | :-- | :-- |
| **Tipo** | Etiqueta de contenido (inline) | Etiqueta semántica de sección (block) |
| **Qué hace** | **Crea el enlace** — hace que algo sea clickeable y lleve a otra página | **Agrupa** enlaces de navegación importantes |
| **Sin el otro** | Funciona solo (puedes poner `<a>` en cualquier parte) | Sin `<a>` adentro, un `<nav>` vacío no sirve de nada |
| **Lo ve el usuario** | Sí — es el texto azul subrayado clickeable | No directamente — es invisible, solo da estructura |

## La analogía

Piénsalo como una caja y su contenido:

- `<a>` es **el enlace** en sí (el objeto)
- `<nav>` es **la caja** que dice "aquí viven los enlaces de navegación" (el contenedor)


## En la práctica, siempre van juntos

```html
<!-- nav = la sección de navegación -->
<nav>
  <ul>
    <!-- a = los enlaces reales -->
    <li><a href="index.html">Inicio</a></li>
    <li><a href="articulo_1.html">Artículo 1</a></li>
    <li><a href="articulo_2.html">Artículo 2</a></li>
  </ul>
</nav>
```


## ¿Puedo usar `<a>` sin `<nav>`?

```
Sí, y es perfectamente válido. Por ejemplo, dentro de un `<article>` puedes tener un `<a>` que enlace a otro sitio:[^3_5]
```

```html
<article>
  <h2>Punteros en C</h2>
  <p>Lee más en <a href="https://cppreference.com">cppreference</a>.</p>
</article>
```

Ese `<a>` **no va dentro de `<nav>`** porque no es parte del menú de navegación del sitio — es solo un link de referencia dentro del contenido.[^3_5]

## Resumen de una línea

> **`<a>` crea el enlace. `<nav>` le dice al navegador que ese grupo de enlaces es el menú de navegación.**[^3_8]
<span style="display:none">[^3_1][^3_10][^3_2][^3_3][^3_4][^3_6][^3_7][^3_9]</span>

<div align="center">⁂</div>

[^3_1]: https://es.stackoverflow.com/questions/234948/dónde-es-correcto-anidar-la-etiqueta-nav-nav-para-crear-un-menú-en-html5

[^3_2]: https://lenguajehtml.com/html/semantica/etiqueta-html-nav/

[^3_3]: https://www.youtube.com/watch?v=h0dFPQQoORI

[^3_4]: https://www.reddit.com/r/web_design/comments/ew7b0/can_someone_explain_the_use_of_nav_for_me/

[^3_5]: https://accesibilidadenlaweb.blogspot.com/2011/03/la-etiqueta-de-html5.html

[^3_6]: https://es.linkedin.com/learning/aprende-semantica-web/en-que-consiste-y-para-que-se-usa-la-etiqueta-nav-de-html5

[^3_7]: https://htmldesdecero.es/etiquetas/nav/

[^3_8]: https://developer.mozilla.org/es/docs/Web/HTML/Reference/Elements/nav

[^3_9]: https://silicodevalley.com/introduccion-al-html5/

[^3_10]: https://academicos.azc.uam.mx/jfg/cursos_extra/responsivos/01_Estructura_General.pdf


---

# cual es la diferencia entre article y nav

Son completamente distintas en propósito. La clave es esta pregunta:

> **¿Es navegación del sitio, o es contenido?**


|  | `<nav>` | `<article>` |
| :-- | :-- | :-- |
| **Para qué** | Menú para moverse entre páginas | Contenido independiente y autocontenido |
| **Qué contiene** | Enlaces (`<a>`) | Texto, imágenes, encabezados, párrafos |
| **¿Tiene sentido solo?** | No — solo sirve dentro del sitio | Sí — puedes sacarlo del sitio y sigue teniendo sentido |
| **Ejemplos** | Menú principal, tabla de contenidos | Entrada de blog, noticia, reseña, comentario |

## La prueba del "¿tiene sentido solo?"

```
`<article>` representa contenido **autocontenido**. La prueba práctica es: si copias ese bloque y lo pones en otro sitio completamente diferente, ¿sigue teniendo sentido? Si la respuesta es sí → es un `<article>`. Un tweet, una noticia, una reseña de videojuego: todos funcionan fuera de su contexto original.[^4_5][^4_12]
```

`<nav>` en cambio solo tiene utilidad **dentro del sitio** — sus links no significan nada si los sacas de contexto.[^4_4]

## Cómo aparecen juntos en tu tarea

```html
<header>
  <h1>Mi Blog de Computación</h1>

  <nav>                          <!-- Menú para navegar -->
    <ul>
      <li><a href="index.html">Inicio</a></li>
      <li><a href="articulo_1.html">Punteros en C</a></li>
    </ul>
  </nav>
</header>

<main>
  <article>                      <!-- Contenido real del blog -->
    <h2>Punteros en C</h2>
    <p>Un puntero es una variable que almacena una dirección de memoria...</p>
  </article>
</main>
```


## Resumen de una línea

> `<nav>` = *¿a dónde vas?* — `<article>` = *¿qué estás leyendo?*[^4_6]
<span style="display:none">[^4_1][^4_10][^4_11][^4_13][^4_14][^4_15][^4_2][^4_3][^4_7][^4_8][^4_9]</span>

<div align="center">⁂</div>

[^4_1]: https://www.youtube.com/watch?v=UgXsrZnvLwg

[^4_2]: https://silicodevalley.com/introduccion-al-html5/

[^4_3]: https://borjaarandavaquero.com/blog/wordpress/html-semantico-main-section-article-header-footer-aside/

[^4_4]: https://developer.mozilla.org/es/docs/Web/HTML/Reference/Elements/nav

[^4_5]: https://seriesdeprogramacion.blogspot.com/2014/01/estructura-con-html5-nav-article.html

[^4_6]: https://www.instagram.com/p/DVzD2veEe8K/

[^4_7]: https://www.youtube.com/watch?v=rabfRSNmWG8

[^4_8]: https://www.youtube.com/watch?v=q4NAIkbg0GA

[^4_9]: https://webaccesible.xyz/estructura-pagina/

[^4_10]: https://www.w3schools.com/html/html5_semantic_elements.asp

[^4_11]: https://www.reddit.com/r/webdev/comments/rcl1fl/semantic_html_header_vs_nav_vs_main/

[^4_12]: https://codigonautas.com/article-html-guia-uso/

[^4_13]: https://www.youtube.com/watch?v=dR4F2LaEVD4

[^4_14]: https://www.reddit.com/r/webdev/comments/15q5pl9/whats_main_difference_between_section_and_article/

[^4_15]: https://www.docsity.com/es/docs/maricon68kwi92nw9192iw9/6032824/


---

# en mi tarea que me están pidiendo, que haga archivos html en las que coloque cualquier tipo de informacion o puedo hacer énfasis a páginas que existen

Basándome directamente en lo que dice tu tarea, te respondo:

## Debes crear contenido propio

La tarea pide que construyas **tus propios archivos HTML** con contenido original. Fíjate en estas frases clave del enunciado:

- *"desarrollar una página principal y al menos tres artículos"*
- *"cada artículo debe residir en un archivo `.html` independiente"*
- *"el código debe ser autodescriptivo"*

Eso implica que tú redactas el contenido, no que apuntes a páginas externas.

## ¿Puedo incluir links externos?

Sí, **dentro del contenido** de tus artículos puedes referenciar sitios externos con `<a>`, igual que una entrada de blog cita sus fuentes. Pero eso es distinto a reemplazar el artículo con un link.

Lo que **no puedes hacer** es crear un `articulo_1.html` vacío que solo tenga un enlace a Wikipedia, por ejemplo. El artículo debe tener **su propio contenido**: título, párrafos, estructura semántica.

## Ejemplo de lo correcto

```html
<!-- articulo_1.html — contenido propio con referencia externa -->
<article>
  <h1>Punteros en C</h1>
  <p>Un puntero es una variable que almacena una dirección de memoria...</p>
  <p>Para más detalles, puedes revisar 
    <a href="https://cppreference.com" target="_blank">cppreference</a>.
  </p>
</article>
```


## Lo que sí puedes elegir libremente

El **tema** de cada artículo es completamente tuyo. Puedes escribir sobre cualquier cosa que te interese (videojuegos, computación, música, etc.) siempre que los tres artículos mantengan una **línea temática consistente** entre sí y con el `index.html`.

---

# o sea que me piden hacer la página principal y los articulos?

Exacto. En concreto te piden crear **4 archivos HTML**:


| Archivo | Qué es |
| :-- | :-- |
| `index.html` | La página principal del sitio (la portada) |
| `articulo_1.html` | Primer artículo |
| `articulo_2.html` | Segundo artículo |
| `articulo_3.html` | Tercer artículo |

## Qué va en cada uno

**`index.html`** es la portada — muestra un resumen o lista de los artículos, y tiene los **enlaces** que llevan a cada uno. Es como la página de inicio de un blog.

```
**Cada `articulo_X.html`** es una página independiente con el contenido completo de ese artículo — su propio `<header>`, `<main>`, `<article>`, `<footer>`, etc.
```


## La conexión entre ellos

El `index.html` enlaza a los artículos (como te mostraba el ejemplo del enunciado):

```html
<!-- Esto va en index.html -->
<article>
  <a href="articulo_1.html">
    <h2>Punteros en C</h2>
  </a>
  <p>Aprende cómo funcionan los punteros en C...</p>
</article>
```

Y opcionalmente, cada artículo puede tener un link de vuelta al inicio:

```html
<!-- Esto va en articulo_1.html -->
<a href="index.html">← Volver al inicio</a>
```

Todo esto dentro de la carpeta `gear1/`, que es lo que especifica el enunciado.

---

# hay alguna forma de escribir <> sin que se active el comando, de cierta forma que quede en la página el <a> (por ejemplo) y que no se haga un hipervinculo

Sí, lo que buscas se llaman **entidades HTML**. Son códigos especiales para mostrar caracteres que normalmente el navegador interpretaría como código.

## Las entidades que necesitas

| Lo que escribes | Lo que se ve |
| :-- | :-- |
| `&lt;` | `<` |
| `&gt;` | `>` |
| `&amp;` | `&` |

`lt` = *less than* (menor que), `gt` = *greater than* (mayor que).

## Ejemplo

Si quieres que se vea `<a href="...">` en la página como texto:

```html
<p>La etiqueta &lt;a href=""&gt; crea un enlace.</p>
```

El navegador mostrará:
> La etiqueta `<a href="">` crea un enlace.

## ¿Por qué existe esto?

Porque el navegador lee `<` como inicio de una etiqueta HTML. Si escribes `<a>` directamente dentro de un párrafo, el navegador intentará interpretarlo como un enlace real en vez de mostrarlo como texto. Las entidades le dicen *"esto es un carácter, no código"*.

## Tip para tu tarea

Esto es útil si en algún artículo quieres **hablar sobre HTML** y mostrar etiquetas como ejemplos, como en una entrada tipo "¿Qué es la etiqueta `<nav>`?".
<span style="display:none">[^7_1][^7_10][^7_2][^7_3][^7_4][^7_5][^7_6][^7_7][^7_8][^7_9]</span>

<div align="center">⁂</div>

[^7_1]: https://es.stackoverflow.com/questions/548288/cómo-ocultar-el-atributo-href-de-la-etiqueta-a-a-través-de-css

[^7_2]: https://developer.mozilla.org/es/docs/Web/HTML/Reference/Elements/a

[^7_3]: https://www.reddit.com/r/learnjavascript/comments/12yyanx/how_to_hide_html_in_browser_url/

[^7_4]: https://www.youtube.com/watch?v=41mZC8C0NW0

[^7_5]: https://www.lenovo.com/es/es/glossary/html-a-tag/

[^7_6]: https://www.youtube.com/watch?v=rECW1tmYQFI

[^7_7]: https://es.wikihow.com/esconder-un-vínculo-en-HTML

[^7_8]: https://es.semrush.com/blog/ahref-link-explicados/

[^7_9]: https://www.webempresa.com/blog/como-ocultar-elementos-html.html

[^7_10]: https://support.zendesk.com/hc/es/articles/4408887701146-Flujo-de-trabajo-Ocultar-o-mostrar-HTML-según-el-rol-o-el-grupo-del-usuario


---

# hazlo para este texto: Etiquetas HTML Semánticas para Texto

Las etiquetas HTML semánticas para texto son etiquetas HTML que (además del formato) también transmiten la función semántica del texto.

Aquí tienes algunos de los ejemplos más comunes:

<h1> (encabezado): la etiqueta H1 marca el encabezado de nivel superior. Normalmente, solo hay un título H1 por página.
<h2> a <h6> (subtítulos): los subtítulos con varios niveles de importancia. Puede haber varios subtítulos del mismo nivel en una misma página.
<p> (párrafo): un párrafo de texto independiente.
<a> (anchor): se utiliza para marcar un hiperenlace de una página a otra.

```
<ol> (lista ordenada): lista de elementos que se muestran en un orden determinado, empezando por las viñetas. Las etiquetas <li> (elemento de lista) contienen un único elemento de la lista.
```

```
<ul> (lista desordenada): lista de elementos que no necesitan mostrarse en un orden determinado, empezando por los números ordinales. Las etiquetas <li> (elemento de lista) contienen un único elemento de la lista.
```

```
<q> / <blockquote>: una cita del texto. Utiliza <blockquote> para citas largas, de varias líneas, y <q> para citas más cortas, en línea.
```

<em> (resaltado): se usa para texto que debe destacarse.
<strong> (énfasis): se emplea para texto que debe enfatizarse.
<code>: indica un bloque de código.

```
Nota: solo hemos enumerado algunas de las etiquetas HTML semánticas más comunes. Puedes utilizar muchas otras como <summary>, <time>, <address>, <video>, etc., para facilitar la comprensión del contenido de tu web. Si quieres descubrir más elementos semánticos HTML, consulta la lista de todas las etiquetas HTML de W3Schools.
```

Aquí está el texto con todas las etiquetas escapadas correctamente:

***

Etiquetas HTML Semánticas para Texto

Las etiquetas HTML semánticas para texto son etiquetas HTML que (además del formato) también transmiten la función semántica del texto.

Aquí tienes algunos de los ejemplos más comunes:

<h1> (encabezado): la etiqueta H1 marca el encabezado de nivel superior. Normalmente, solo hay un título H1 por página.

<h2> a <h6> (subtítulos): los subtítulos con varios niveles de importancia. Puede haber varios subtítulos del mismo nivel en una misma página.

<p> (párrafo): un párrafo de texto independiente.

<a> (anchor): se utiliza para marcar un hiperenlace de una página a otra.

<ol> (lista ordenada): lista de elementos que se muestran en un orden determinado, empezando por las viñetas. Las etiquetas <li> (elemento de lista) contienen un único elemento de la lista.

<ul> (lista desordenada): lista de elementos que no necesitan mostrarse en un orden determinado, empezando por los números ordinales. Las etiquetas <li> (elemento de lista) contienen un único elemento de la lista.

<q> / <blockquote>: una cita del texto. Utiliza <blockquote> para citas largas, de varias líneas, y <q> para citas más cortas, en línea.

<em> (resaltado): se usa para texto que debe destacarse.

<strong> (énfasis): se emplea para texto que debe enfatizarse.

<code>: indica un bloque de código.

Nota: solo hemos enumerado algunas de las etiquetas HTML semánticas más comunes. Puedes utilizar muchas otras como <summary>, <time>, <address>, <video>, etc., para facilitar la comprensión del contenido de tu web.

***

```
Cada `<` fue reemplazado por `&lt;` y cada `>` por `&gt;`. Si pegas esto dentro de un `<p>` o `<li>` en tu HTML, el navegador mostrará las etiquetas como texto visible en vez de interpretarlas como código.
```


---

# haz lo mismo con este pero que lo que está entre <> que este con un <strong>: Aquí tienes la lista completa:

<header>: la etiqueta de encabezamiento define el contenido introductorio de una página o sección.

```
<nav>: la etiqueta de navegación se utiliza para los enlaces de navegación. Puede anidarse dentro de la etiqueta <header>, pero las etiquetas <nav> de navegación secundaria también suelen usarse en otras secciones de la página.
```

<main>: esta etiqueta contiene el contenido principal (también llamado cuerpo) de una página. Solo debería haber una etiqueta <main> por página.
<article>: la etiqueta artículo define el contenido independiente de la página o web en la que se encuentra. No significa necesariamente una "entrada del blog". Piensa en ella más bien como "una prenda de vestir": una etiqueta independiente que puede emplearse en varios contextos.

```
<section>: utilizar <section> es una forma de agrupar contenidos que tratan sobre temas similares. Las etiquetas de sección son diferentes a las de artículo, no son necesariamente autónomas, sino que forman parte de algo más. 
```

<aside>: un elemento "aside" define el contenido de menor importancia. Suele emplearse para las barras laterales, que incluyen información complementaria pero no esencial.

```
<footer>: usa <footer> en la parte inferior de una página. La etiqueta suele incluir información de contacto, derechos de autor y navegación por la web.
```

Aquí está el texto con las etiquetas escapadas y envueltas en `<strong>`:

***

Aquí tienes la lista completa:

```
&lt;<strong>header</strong>&gt;: la etiqueta de encabezamiento define el contenido introductorio de una página o sección.
```

```
&lt;<strong>nav</strong>&gt;: la etiqueta de navegación se utiliza para los enlaces de navegación. Puede anidarse dentro de la etiqueta &lt;<strong>header</strong>&gt;, pero las etiquetas &lt;<strong>nav</strong>&gt; de navegación secundaria también suelen usarse en otras secciones de la página.
```

```
&lt;<strong>main</strong>&gt;: esta etiqueta contiene el contenido principal (también llamado cuerpo) de una página. Solo debería haber una etiqueta &lt;<strong>main</strong>&gt; por página.
```

```
&lt;<strong>article</strong>&gt;: la etiqueta artículo define el contenido independiente de la página o web en la que se encuentra. No significa necesariamente una "entrada del blog". Piensa en ella más bien como "una prenda de vestir": una etiqueta independiente que puede emplearse en varios contextos.
```

```
&lt;<strong>section</strong>&gt;: utilizar &lt;<strong>section</strong>&gt; es una forma de agrupar contenidos que tratan sobre temas similares. Las etiquetas de sección son diferentes a las de artículo, no son necesariamente autónomas, sino que forman parte de algo más.
```

```
&lt;<strong>aside</strong>&gt;: un elemento "aside" define el contenido de menor importancia. Suele emplearse para las barras laterales, que incluyen información complementaria pero no esencial.
```

```
&lt;<strong>footer</strong>&gt;: usa &lt;<strong>footer</strong>&gt; en la parte inferior de una página. La etiqueta suele incluir información de contacto, derechos de autor y navegación por la web.
```


***

```
El patrón usado fue `&lt;<strong>nombre</strong>&gt;` — así el navegador muestra `<nombre>` con el nombre en negrita.
```


---

# agrega a cada punto un <li>

Aquí está con cada punto envuelto en `<li>`:

***

```html
<ul>
  <li>&lt;<strong>header</strong>&gt;: la etiqueta de encabezamiento define el contenido introductorio de una página o sección.</li>
  <li>&lt;<strong>nav</strong>&gt;: la etiqueta de navegación se utiliza para los enlaces de navegación. Puede anidarse dentro de la etiqueta &lt;<strong>header</strong>&gt;, pero las etiquetas &lt;<strong>nav</strong>&gt; de navegación secundaria también suelen usarse en otras secciones de la página.</li>
  <li>&lt;<strong>main</strong>&gt;: esta etiqueta contiene el contenido principal (también llamado cuerpo) de una página. Solo debería haber una etiqueta &lt;<strong>main</strong>&gt; por página.</li>
  <li>&lt;<strong>article</strong>&gt;: la etiqueta artículo define el contenido independiente de la página o web en la que se encuentra. No significa necesariamente una "entrada del blog". Piensa en ella más bien como "una prenda de vestir": una etiqueta independiente que puede emplearse en varios contextos.</li>
  <li>&lt;<strong>section</strong>&gt;: utilizar &lt;<strong>section</strong>&gt; es una forma de agrupar contenidos que tratan sobre temas similares. Las etiquetas de sección son diferentes a las de artículo, no son necesariamente autónomas, sino que forman parte de algo más.</li>
  <li>&lt;<strong>aside</strong>&gt;: un elemento "aside" define el contenido de menor importancia. Suele emplearse para las barras laterales, que incluyen información complementaria pero no esencial.</li>
  <li>&lt;<strong>footer</strong>&gt;: usa &lt;<strong>footer</strong>&gt; en la parte inferior de una página. La etiqueta suele incluir información de contacto, derechos de autor y navegación por la web.</li>
</ul>
```

Lo envolví en `<ul>` también ya que es una lista sin orden específico. Si prefieres `<ol>` (numerada) solo cambia esas dos etiquetas.

---

# si utilizo <a> puedo hacer un hipervinculo a una página web?

Sí, perfectamente. `<a>` sirve tanto para enlazar páginas de tu propio sitio **como** páginas externas de internet. La diferencia está en el atributo `href`:[^11_3]

## Enlace a página externa (internet)

```html
<a href="https://www.wikipedia.org">Visita Wikipedia</a>
```


## Enlace a página interna (dentro de tu proyecto)

```html
<a href="articulo_1.html">Ver artículo 1</a>
```


## Abrir en pestaña nueva con `target="_blank"`

Cuando enlazas a una página externa, es buena práctica abrirla en una pestaña nueva para que el usuario no salga de tu sitio:[^11_6]

```html
<a href="https://www.wikipedia.org" target="_blank">Visita Wikipedia</a>
```


## Resumen de atributos clave

| Atributo | Para qué sirve |
| :-- | :-- |
| `href` | La URL o ruta de destino (obligatorio) |
| `target="_blank"` | Abre el enlace en una pestaña nueva |
| `target="_self"` | Abre en la misma pestaña (es el comportamiento por defecto) |

## En tu tarea

Para los artículos de tu blog, podrías referenciar fuentes externas así:

```html
<p>Para más información consulta 
  <a href="https://developer.mozilla.org" target="_blank">MDN Web Docs</a>.
</p>
```

<span style="display:none">[^11_1][^11_10][^11_2][^11_4][^11_5][^11_7][^11_8][^11_9]</span>

<div align="center">⁂</div>

[^11_1]: https://lenguajehtml.com/html/enlaces/etiqueta-html-a/

[^11_2]: https://www.youtube.com/watch?v=41mZC8C0NW0

[^11_3]: https://developer.mozilla.org/es/docs/Web/HTML/Reference/Elements/a

[^11_4]: https://www.youtube.com/watch?v=rECW1tmYQFI

[^11_5]: https://www.mediummultimedia.com/web/como-se-utiliza-a-en-html/

[^11_6]: https://dropcoding.com/etiqueta-a-ancla-html/

[^11_7]: https://blog.soyhenry.com/diccionariodev-que-son-las-etiquetas-html/

[^11_8]: https://www.youtube.com/watch?v=_pHuzyX5UVQ

[^11_9]: https://w3schoolsua.github.io/tags/tag_a_es.html

[^11_10]: https://www.iebschool.com/hub/que-es-etiqueta-html-analitica-usabilidad/

