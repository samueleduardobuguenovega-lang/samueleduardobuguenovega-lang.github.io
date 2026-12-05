# Portafolio v2 — página personal de Samuel Bugueño Vega

**Objetivo:** una página pública (tipo LinkedIn propio) donde un tutor, un cliente o un
reclutador entienda en menos de un minuto qué hace Samuel, qué ha hecho y cómo contratarlo.
Público principal: los tres a la vez, cada uno con su sección.
**Referencia de calidad:** que un cliente que vio un trabajo suyo (por ejemplo Los Ñeñecos)
pueda reconocer acá ese mismo trabajo con captura y enlace.

## Decisiones del dueño (verbatim, 2026-11-20)

- **D1 — Públicos:** "Es una página medio todoterreno… que un reclutador, un tutor, quien quiera
  mis servicios puedan contratarme, saber qué es lo que hago, qué es lo que he hecho."
- **D2 — Tono:** "No quiero que se vean de principiante, quiero que sea una aplicación profesional
  porque va a ser mi portafolio de verdad."
- **D3 — Vida personal:** "No quiero que tenga demasiada información personal, sino la justa y
  necesaria para catalogarme como un trabajador y determinar mis habilidades."
- **D4 — Eje diferenciador:** "Sobre todo quiero destacar mis habilidades con el uso de agentes de
  inteligencia artificial" — "agentes con IA y he logrado todo esto gracias a ellos". Sin explicar
  el método: "no quiero exponer cómo trabajo, siento que mucho de mi trabajo es mi setup".
- **D5 — Modelos locales:** fuera. "El modelo local no ha funcionado bien del todo… quizás mi
  gráfica es de 2015." No se promete lo que no corre.
- **D6 — Los Ñeñecos:** es un **caso de referencia**, no el estilo del sitio. "Fue un ejemplo: que
  cuando alguien vea esta página y me quiera contratar pueda tomar referencia de que yo hice los
  ñeñecos."
- **D7 — Naming:** el producto es **Decide tu carrera**; *Brújula* es nombre interno y no aparece.
- **D8 — Orden de portada:** irrelevante. "Pueden estar todos; el orden es irrelevante."
- **D9 — Pasado:** guardia de seguridad solo como detalle curioso, una línea.
- **D10 — Idioma:** solo español. "Inglés manejo muy poco; una versión en inglés sería para
  demostrar que sé programarlo, pero no sé inglés."
- **D11 — Publicación:** él no sube nada; se publica desde acá en GitHub Pages.
- **D12 — Diseño:** no tiene vocabulario de diseño. Pidió 10 direcciones distintas para jugar a
  frío/caliente: "las disminuimos a 5… las vamos mezclando… para llegar al diseño perfecto".

## Gustos declarados (memoria reutilizable)

- Juegos: Team Fortress 2, Valorant, CS:GO, CS2, Dark Souls.
- Anime: Konosuba, Overlord, Shingeki no Kyojin, Omamori Himari, Senko-san.
- Color: morado. Personaje: Lisa (Genshin Impact), bruja bibliotecaria.
- Referentes de contenido: Gentleman Programming, La Chica de Sistemas.

## Estado

- v1 publicada: `samueleduardobuguenovega-lang.github.io` (página de reclutador, 5 casos).
- Ronda de diseño: `designs/01..10.html` + `designs/index.html` publicado en `/designs/`
  (noindex), commit `1499528`. Verificado a 390 px: cero desborde, cero imagen rota.
- **Pendiente del dueño:** elegir 3–5 direcciones y decir cuáles mezcla.
- **Pendiente de datos:** correo de contacto, LinkedIn, ciudad/disponibilidad exacta, CV PDF.

## Fuera de alcance

- Blog, notas, changelog público.
- Explicar el método de trabajo con agentes (setup, ODD, Engram, verificación).
- Versión en inglés mientras no exista traducción real.
- Mostrar el pasado de guardia de seguridad más allá de una línea.

## Supuestos

- Sin correo todavía: los CTA apuntan a `mailto:` vacío y se completan cuando lo pase.
- Bodega y Creando Sabores: Creando Sabores tiene captura real (túnel del 2026-11-20); la app de
  bodega no tiene captura pública, se presenta sin imagen en vez de con una captura falsa.

## Tareas

### T1 — Ronda de diseño (cerrada)
- S1 Diez direcciones con contenido real y responsive. Hecho.
- S2 Galería con selección y copia de elección. Hecho.
- S3 Publicada en `/designs/` con noindex. Hecho.

### T2 — Híbrido final
- S1 Tomar las direcciones elegidas y escribir el sistema de diseño (tokens, tipografía, ritmo).
- S2 Implementar la página definitiva en la raíz del repo, reemplazando la v1.
- S3 Verificar a 390 px: desborde, contraste AA, foco visible, imágenes con tamaño declarado.

### T3 — Datos y cierre
- S1 Correo y LinkedIn en los CTA.
- S2 Captura de la app de bodega (o dejarla sin imagen de forma definitiva).
- S3 Retirar `/designs/` cuando la nueva portada esté aprobada.
