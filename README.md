# KORTEZA — Donde cada logro brilla

Tienda web de **KORTEZA**, una marca colombiana de piezas artesanales en madera: medalleros para corredores, tablas de picar y sillas y mesas a medida.

🔗 **Sitio en vivo:** [korteza.netlify.app](https://korteza.netlify.app)

## ¿Qué hace?

- **Catálogo por categorías** (medalleros, tablas y mobiliario) con fotos, descripción, tipo de madera y especificaciones.
- **Carrito de compras** con opción de grabado personalizado y total en pesos colombianos (COP).
- **Pedidos por WhatsApp:** el carrito arma el mensaje del pedido y lo envía directo al negocio.
- **Galería con visor de imágenes** (lightbox) para ver cada producto en detalle.
- **Historia de carreras:** sección con las competencias del fundador, que conecta la marca con el running.
- **Páginas por producto** (`/p/1.html` … `/p/17.html`) con metadatos Open Graph, para que cada producto se vea con imagen grande al compartirlo en WhatsApp y redes.
- **Panel de administración** para publicar productos e historias, con inicio de sesión mediante Supabase *(en integración)*.

## Tecnologías

- HTML5, CSS y JavaScript
- Tailwind CSS
- Supabase (autenticación y base de datos, en integración)
- Despliegue en Netlify

## Estructura

```
index.html            # Tienda completa (catálogo, carrito, historia y panel admin)
p/                    # Páginas por producto para compartir en redes
*.jpg                 # Fotos de productos e historia
```

## Cómo verlo en local

No necesita instalación: clona el repositorio y abre `index.html` en el navegador.

```bash
git clone https://github.com/yangligomez/korteza.git
cd korteza
# abre index.html en tu navegador
```

## Estado

Proyecto en desarrollo activo. Próximos pasos: conectar Supabase para el panel de administración y el buzón de sugerencias.

## Autor

**Yang Li Gómez Uribe** — Desarrollador de software, Universidad del Valle.

## Licencia

El código está bajo la licencia [MIT](LICENSE). Las fotografías, el logo y la marca KORTEZA no están cubiertos por esa licencia: todos los derechos reservados.
