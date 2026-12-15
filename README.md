# Atlas de lo invisible

Tienda web de las ilustraciones de Alejandra Stassi: agendas, cuadernos con frases, ilustraciones impresas y pedidos personalizados, con pedidos por WhatsApp.

## Qué hay en esta carpeta

- `index.html`: la página completa (diseño, textos, tienda, carrito y mensajes de WhatsApp).
- `img/t/`: las 41 ilustraciones en tamaño chico (tarjetas y grillas).
- `img/f/`: las 41 ilustraciones en tamaño grande (vista ampliada).
- `img/real/`: fotos reales del cuaderno y de las postales (para cambiarlas, reemplazá los archivos con el mismo nombre).

## Publicar en GitHub Pages

1. Entrá a github.com e iniciá sesión (o creá una cuenta).
2. Arriba a la derecha tocá **+** y después **New repository**.
3. Nombre del repositorio: `atlas-de-lo-invisible`. Dejalo en **Public** y tocá **Create repository**.
4. En la página del repositorio vacío tocá **uploading an existing file**.
5. Arrastrá `index.html`, `README.md` y la carpeta `img` completa (con sus dos subcarpetas). Esperá a que terminen de subir y tocá **Commit changes**.
6. Andá a **Settings → Pages**. En **Source** elegí **Deploy from a branch**, en **Branch** elegí `main` y la carpeta `/ (root)`, y tocá **Save**.
7. Esperá uno o dos minutos y recargá esa misma pantalla: arriba aparece el link, que tiene esta forma:
   `https://TU-USUARIO.github.io/atlas-de-lo-invisible/`

## Cambios frecuentes (todo está en `index.html`)

Para editar, abrí `index.html` en GitHub, tocá el lápiz (**Edit this file**), hacé el cambio y tocá **Commit changes**. La página se actualiza en uno o dos minutos.

- **Número de WhatsApp:** buscá `const WA="5493468646658"`.
- **Precios y productos:** buscá `const P=[`. Cada producto tiene su nombre, descripción y precios.
- **Mostrar láminas y cuadros:** en esa misma lista, borrá `hidden:1` de esos productos cuando tengan precio y medidas.
- **Recargo por cambio de frases:** buscá `const FRX=10000`.
- **Instagram:** buscá `alejandrastassiyosoy`.
