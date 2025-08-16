# Dashboard Administrativo (HTML + CSS Grid/Flexbox)

Dashboard responsive y accesible con **Grid para el layout principal** y **Flexbox para componentes internos**. Incluye **sidebar colapsable**, **cards de KPIs**, **tabla de datos** y **gráfico SVG**.

## Tecnologías
- HTML5 semántico (roles ARIA)
- CSS Grid & Flexbox
- Variables CSS
- Media Queries (desktop/tablet/móvil)
- JS mínimo para accesibilidad del sidebar

## Componentes
- Barra lateral (sidebar) colapsable en móvil
- Header con buscador y acciones de usuario
- Cards de resumen (Ventas, Usuarios, Ingresos, Retención)
- Gráfico SVG accesible (ventas semanales)
- Tabla de “Últimas ventas”
- Footer informativo

## Accesibilidad (mis decisiones)
- Añadí roles ARIA (banner, navigation, main, contentinfo).
- Botón de menú con aria-controls y aria-expanded.
- Incluí .skip-link para saltar al contenido.
- Contrasté colores y habilité :focus-visible.

## Decisiones de diseño (mis notas)
- Usé una paleta oscura para resaltar datos y mejorar el contraste.
- Grid para layout principal con grid-template-areas (header, sidebar, main, footer).
- Flexbox dentro de tarjetas y filas de tabla para alineación y distribución responsiva.
- Sidebar colapsable en móvil para priorizar el contenido.


## Evidencias
![Vista en escritorio](evidencias/desktop.png)
![Vista en tablet](evidencias/tablet.png)
![Vista en móvil](evidencias/mobile.png)

