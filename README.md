# Rosa de Sant Jordi

Proyecto en grupo de ASIR para Sant Jordi: una web para crear una rosa virtual con una dedicatoria y compartirla con un enlace. La web está en catalán.

## Qué hace

1. Escribes quién envía la rosa y para quién es.
2. Eliges el tono de la dedicatoria (romántico, dulce o poético) y el estilo de la tarjeta.
3. Puedes escribir tu propio mensaje o dejar que la web elija una frase al azar según el tono.
4. Se genera la tarjeta con un enlace que se puede compartir y abrir desde cualquier navegador.

![Página de inicio](capturas/01-inicio.png)

Mientras rellenas el formulario, la tarjeta se va actualizando en una vista previa:

![Formulario con la vista previa de la tarjeta](capturas/02-formulario.png)

Al generarla, se abre la tarjeta con el enlace listo para copiar:

![Tarjeta generada y enlace para compartir](capturas/03-rosa-generada.png)

La galería muestra unos ejemplos y las últimas rosas creadas en ese navegador:

![Galería de ejemplos](capturas/04-galeria.png)

## Cómo funciona por dentro

Toda la lógica va en el navegador, sin servidor de datos ni registro de usuarios:

- Los datos de la tarjeta viajan en la URL (`rosa.html?from=...&to=...&msg=...`), así que la tarjeta se reconstruye al abrir el enlace.
- Las últimas seis rosas creadas se guardan en `localStorage` para la galería.
- Las frases están en `assets/js/frases.js`, separadas por tono.

```
index.html      página de inicio
crear.html      formulario
rosa.html       tarjeta generada
galeria.html    ejemplos y últimas rosas
assets/
├── css/styles.css
├── js/app.js       lógica: formulario, URL, frase al azar, galería
├── js/frases.js    frases por tono
└── img/rose.svg
```

Para la presentación la servimos con Nginx dentro de un contenedor Docker. Para probarla en local basta con abrir `index.html` en el navegador.

## Seguridad

Aunque es una web sencilla, tuvimos en cuenta algunas cosas:

- Los campos tienen longitud máxima (30 caracteres los nombres y 140 el mensaje).
- Todo lo que escribe el usuario se escapa antes de mostrarlo (`escapeHtml` en `app.js`). Como el mensaje viaja en la URL, sin esto alguien podría preparar un enlace que inyectara código en la página.
- No se suben archivos ni se piden datos personales.

## Tecnologías

HTML5, CSS3 (diseño responsive), JavaScript, localStorage, Docker y Nginx.
