# Instrucciones para agentes: recetas de cocina

Recetario de cocina para Notas-Rust. Lo explica `readme.md`; este fichero
recoge solo las reglas para quien lo edite. Aquí no hay generador: las notas
se escriben a mano.

## Cada receta

- En `<letra>/<slug>`, por la primera letra del nombre en español. `<slug>` en
  minúsculas, sin tildes y con guiones (`ajoblanco-malagueno`).
- Tres ficheros con el mismo nombre: `<slug>.es.md` (español de España,
  `lang: es_ES`), `<slug>.en.md` (inglés de EE. UU., `lang: en_US`, con
  tazas, onzas y °F) y `<slug>.jpg`.
- Frontmatter con las claves en orden alfabético: `created`, `lang`, `tags`,
  `title`, `type: Recipe`.
- Cuerpo, en este orden: `# título`, la foto, el crédito de la foto en
  cursiva, la línea `🥣 Para **N personas** · ⏱️ tiempo · Dificultad: …`, el
  enlace a la otra versión, `## Ingredientes`, `## Preparación` (pasos
  numerados que empiezan por una etiqueta en negrita) y `## Consejos`.

## Foto

- Solo fotos libres de Wikimedia Commons (dominio público, CC0, CC BY o
  CC BY-SA), de 1280 px de ancho como mucho y con el autor y la licencia
  citados en la receta.
- Si no hay foto libre del plato, se usa la del ingrediente principal y la nota
  lo dice.

## Al terminar

- Añade la fila de la receta a la tabla de `readme.md`, en orden alfabético.
- Comprueba que las dos versiones se enlazan entre sí y que la foto existe.
- No inventes posiciones en los `desktop.ini`: las coloca la app.

Si trabajas desde la carpeta de Notas, la skill completa está en
`../../skills/recipes/SKILL.md`.
