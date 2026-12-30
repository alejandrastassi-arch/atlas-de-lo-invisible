# Atlas de lo invisible

Tienda web de las ilustraciones de Alejandra Stassi: pedidos personalizados, postales, ilustraciones, cuadernos con frases y agendas 2027 en preventa. Los pedidos llegan por WhatsApp.

## Qué hay en esta carpeta

- `index.html`: la página completa (diseño, textos, tienda, carrito y mensajes de WhatsApp).
- `img/t/`: las 45 obras en tamaño chico (tarjetas y grillas). Van de `00.webp` a `44.webp`.
- `img/f/`: las mismas 45 obras en tamaño grande (vista ampliada).
- `img/real/`: fotos reales del cuaderno y de las postales.
- `img/alejandra.webp`: la foto de la sección "Sobre Alejandra".

Para cambiar una foto, subí la nueva con el mismo nombre exacto y reemplazá la anterior.

## Publicar en GitHub Pages desde cero

1. Entrá a github.com e iniciá sesión (o creá una cuenta).
2. Arriba a la derecha tocá **+** y después **New repository**.
3. Nombre del repositorio: `atlas-de-lo-invisible`. Dejalo en **Public** y tocá **Create repository**.
4. En la página del repositorio vacío tocá **uploading an existing file**.
5. Abrí la carpeta descomprimida y arrastrá **lo que está adentro** (`index.html`, `README.md` y la carpeta `img`), no la carpeta que los contiene. Si arrastrás la carpeta entera, la página da error 404.
6. Esperá a que terminen de subir todos los archivos y tocá **Commit changes**.
7. Andá a **Settings → Pages**. En **Source** elegí **Deploy from a branch**, en **Branch** elegí `main` y la carpeta `/ (root)`, y tocá **Save**.
8. Esperá uno o dos minutos y recargá esa misma pantalla: arriba aparece el link, con esta forma:
   `https://TU-USUARIO.github.io/atlas-de-lo-invisible/`

Para comprobar que quedó bien: en la portada del repositorio tienen que verse `index.html`, `README.md` y `img` sueltos, en la primera pantalla.

## Actualizar la página más adelante

- **Reemplazar archivos:** **Add file → Upload files**, arrastrá los archivos nuevos y tocá **Commit changes**. Los que tengan el mismo nombre se reemplazan.
- **Editar un texto o un precio:** abrí `index.html` en GitHub, tocá el lápiz (**Edit this file**), hacé el cambio y tocá **Commit changes**.

En los dos casos la página se actualiza en uno o dos minutos. Si no ves el cambio, recargá con Ctrl + F5 (en el celular, cerrá y volvé a abrir la pestaña).

## Dónde se cambia cada cosa (todo está en `index.html`)

Usá **Ctrl + F** dentro del editor para buscar estos textos:

- **Número de WhatsApp:** `const WA="5493468646658"`.
- **Productos, descripciones y precios:** `const P=[`. Están en el orden en que aparecen en la tienda.
  - Agenda 2027: `["Semanal",35000],["Diaria",35000]`.
  - Cuaderno con frases: `["Rayadas",33000]` y las otras dos opciones.
  - Ilustraciones: `["A5",20000],["A4",25000],["A3",35000]`.
- **Postales:** `const CPR=[5000,3000],CMIN=12`. Precio normal, precio por cantidad y desde cuántas postales se aplica.
- **Recargo por cambio de frases:** `const FRX=10000`.
- **Texto de la preventa de la agenda:** `const PRE=`.
- **Instagram:** `alejandrastassiyosoy`.
- **Cuadro enmarcado:** está oculto. Para mostrarlo cuando tenga precio, borrá `hidden:1` de su línea.

## Agregar una obra nueva

1. Prepará la imagen en dos tamaños, en formato `.webp`: una de 560 px de lado mayor para `img/t/` y otra de 1000 px para `img/f/`. Las dos llevan el mismo nombre, con el número que sigue (la próxima es `45.webp`).
2. En `index.html` buscá `const ART=[` y agregá al final de la lista, antes de `];`:
   - Sala 1: `,[ancho,alto,""]`
   - Frecuencias alquímicas: `,[ancho,alto,"","Símbolo",número atómico]`, por ejemplo `,[710,1000,"","Ni",28]`
   (ancho y alto son las medidas en píxeles de la imagen grande).
3. Subí los cambios. La obra aparece sola en las galerías y en todos los productos para elegir.
