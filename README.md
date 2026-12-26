# A13I Lab

Landing del laboratorio de Axel Laban: experimentos, MVP funcionales y productos digitales, en formato portfolio.

Una sola página estática (`index.html`), sin build ni dependencias de compilación. Deploy en Vercel.

Sale en inglés; el toggle `EN / ES` de arriba a la derecha la pasa a español.

**Premisa:** entra todo en una pantalla, sin scroll. El detalle de cada proyecto está plegado y se abre al tocar la ficha.

## Correrlo local

```bash
python3 -m http.server 8080
# http://localhost:8080/index.html
```

## Agregar un proyecto

Todo sale del array `PROYECTOS`, en el `<script>` al final de `index.html`. Se agrega un objeto y listo — la ficha, la numeración y el panel de detalle se generan solos:

```js
{
  titulo: 'Universo Loro',                                     // igual en los dos idiomas
  pitch:  { en: 'The one line you see.', es: 'La única línea que se ve con la ficha cerrada.' },
  lead:   { en: '…', es: '…' },                                // opcional
  items: [                                                     // opcional
    { n: { en: '…', es: '…' }, d: { en: '…', es: '…' } }
  ],
  link:   'https://…',                                         // opcional
  art:    'loro'                                               // arte generado (objeto ART)
}
```

Detalle completo, sistema de diseño y convenciones: [CLAUDE.md](./CLAUDE.md).
