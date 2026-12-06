# Web de Dempo Studio87

Web de la marca: **Apps que conectan personas**. Se publica sola en GitHub Pages cada vez que hay un cambio en `main`.

## Añadir una app nueva
Abre `index.html`, busca la lista `APPS` (al final, en el `<script>`) y copia un bloque:

```js
{ nombre: "Nueva app", inicial: "N", fondo: "#123456", color: "#FFFFFF",
  estado: "soon", estadoTxt: "Próximamente en Google Play",
  texto: "Descripción corta de la app.",
  enlace: "", enlaceTxt: "" },
```

- `estado`: `live` (verde, disponible), `soon` (amarillo, próximamente) o `idea`.
- `pagina`: página propia de la app en esta web (por ejemplo `clubsorteo.html`), opcional.
- `enlace`: dirección de la app o de su ficha en Google Play (vacío si aún no hay).

Si añades páginas nuevas, añádelas también a `sitemap.xml`.

## Archivos
- `index.html`: la web completa.
- `aviso-legal.html`: aviso legal, privacidad y cookies (LSSI/RGPD). Al darse de alta como autónomo, añadir NIF y domicilio.
- `fuentes/`: tipografía Poppins servida desde la propia web (sin conexiones a Google).
- `favicon.svg`: icono de la pestaña.
- `marca/`: logotipos en SVG (icono, símbolo, horizontal a color, negativo, negro y blanco).

Colores: azul #0F1C45 · amarillo #FFC41F · tipografía Poppins.
