<p align="center">
  <img src="assets/pagekit-banner.png" alt="PageKit — 16 skills. Una web. Sin código." width="100%" />
</p>

# PageKit — la skill para hacer páginas web con Claude Code

## Índice

- [Qué te llevas](#qué-te-llevas)
- [Instalación (30 segundos)](#instalación-30-segundos)
  - [1. Consigue las skills](#1-consigue-las-skills)
  - [2. Pide una landing](#2-pide-una-landing)
  - [3. Ya está. Puedes empezar.](#3-ya-está-puedes-empezar)
- [Qué necesitas](#qué-necesitas)
- [Qué pasa después](#qué-pasa-después)
- [La parte que los demás se saltan](#la-parte-que-los-demás-se-saltan)
  - [Y si la página está en español](#y-si-la-página-está-en-español)
- [Qué construye](#qué-construye)
- [Para trabajo de cliente](#para-trabajo-de-cliente)
- [Qué lleva dentro](#qué-lleva-dentro)
- [Preguntas](#preguntas)
- [Si algo falla](#si-algo-falla)
- [Créditos](#créditos)
  - [La línea del pie](#la-línea-del-pie)
  - [Las skills sobre las que está hecho](#las-skills-sobre-las-que-está-hecho)

**Una conversación. Una landing — diseñada, publicada y legible para Google y para ChatGPT.**



Instálalo y dile a tu agente que quieres una web. Te pregunta por tu negocio unos minutos,
construye la página, te la enseña, la publica — y luego hace lo que se salta cualquier otra
herramienta de webs con IA: los datos estructurados, el `llms.txt` y la pasada de textos que
hace que una IA pueda citar tu página en vez de ignorarla.

Dieciséis skills hacen el trabajo. Sin cuenta de Vercel, sin claves de API, sin registrarte en
nada. Funciona en español y en inglés: escribe en el que quieras y te sigue.

---

## Qué te llevas

**Una página que no parece hecha por una IA.** Casi todas las herramientas con IA tienen el
mismo aspecto: degradado morado, todo centrado, una fila de tarjetas idénticas con íconos,
Inter. La skill de diseño de PageKit existe justo para rechazar eso, y está hecha para landings
y portafolios, no adaptada de una herramienta de dashboards.

**Textos que firmarías.** Titulares y botones escritos con las skills de copywriting de
conversión de Corey Haines, y luego pasados por una lista de palabras prohibidas: todas las que
suenan a modelo de lenguaje. Tampoco se inventa un testimonio: si todavía no tienes clientes, la
página no lleva sección de testimonios.

**Una web que las IA pueden citar.** `llms.txt`, datos estructurados JSON-LD, un `robots.txt`
que nombra a GPTBot y ClaudeBot de frente, y una pasada que reescribe las frases vagas para que
se puedan citar. «Masa madre en horno de leña desde las 6 de la mañana en Malasaña» se cita.
«Pan artesano de calidad» no. Esto no lo hace nadie más.

**Español que suena a español.** Tuteo, usted o voseo, elegido según el país y mantenido hasta
el último campo del formulario. Ni un `vosotros` en una web para México. Precios, fechas y
teléfonos en el formato que corresponde, y los enlaces legales que una web en España está
obligada a llevar.

**El código es tuyo.** Next.js, Tailwind, shadcn/ui, TypeScript — lo mismo que elegiría un
equipo profesional — en una carpeta `site/`. Edítalo, dáselo a un programador, alójalo donde
quieras. Sin ataduras, sin cuota mensual, sin plataforma.

→ **[Instálalo](#instalación-30-segundos)** — unos treinta segundos.

---

## Instalación (30 segundos)

Necesitas Claude Code y Node.js 18 o superior. Nada más: sin cuenta de Vercel, sin claves de
API, sin registrarte en nada. [Los requisitos completos, más abajo](#qué-necesitas), por si te
falta alguno.

Dos caminos. **El [plugin de Claude Code](https://code.claude.com/docs/en/plugins)** pone el kit
completo en tu agente y se actualiza cuando yo publico una versión nueva — tú no tocas los
archivos. **[skills.sh](https://skills.sh/kraayenjon/claude-pagekit)** copia los archivos a tu
proyecto para que puedas cambiarlos si quieres. Elige uno. Si haces los dos, tendrás cada skill
dos veces.

### 1. Consigue las skills

<details>
<summary><strong>Claude Code</strong></summary>

Desde una terminal:

```bash
claude plugin marketplace add kraayenjon/claude-pagekit
claude plugin install pagekit
```

O, desde dentro de una sesión:

```
/plugin marketplace add kraayenjon/claude-pagekit
/plugin install pagekit
```

PageKit no está en el marketplace oficial de Claude Code, así que la primera línea es un paso
extra, solo la primera vez. Después, las actualizaciones llegan con
`claude plugin marketplace update`.

¿Ya tienes esta carpeta en la computadora? Abre una terminal dentro y escribe `claude`. Con eso
basta: lee las instrucciones y empieza a preguntarte por tu negocio.

Mac: ⌘ + Espacio, escribe "Terminal", enter.
Windows: tecla Windows, escribe "PowerShell", enter.

</details>

<details>
<summary><strong>Codex, Cursor y otros agentes</strong></summary>

```bash
npx skills@latest add kraayenjon/claude-pagekit
```

Te pregunta cuáles skills quieres y en qué agentes ponerlas. **Elige `pagekit` como mínimo: es la
que ejecuta todo el proceso.**

¿Solo quieres una? Dilo:

```bash
npx skills@latest add kraayenjon/claude-pagekit -s landing
```

</details>

<details>
<summary><strong>Para los que quieren experimentar</strong></summary>

El mismo instalador, en cualquier agente, incluido Claude Code:

```bash
npx skills@latest add kraayenjon/claude-pagekit --copy
```

Te deja las skills en tu proyecto como archivos normales, tuyos y editables. No se te actualiza
nada por detrás. Trae las versiones nuevas cuando tú quieras:

```bash
npx skills update
```

O copia las carpetas que te interesen de [`skills/`](skills/). Todo es Markdown. Lo que te lleves
mantiene su licencia de origen: mira [`skills/ATTRIBUTION.md`](skills/ATTRIBUTION.md).

</details>

### 2. Pide una landing

Abre tu agente y dile que quieres una web. Empieza a preguntarte por tu negocio.

Escribe en inglés si lo prefieres — cambia de idioma para el resto de la sesión.

### 3. Ya está. Puedes empezar.

---

## Qué necesitas

| | Para qué | Dónde |
|---|---|---|
| **Claude Code** | Ejecuta todo esto | `npm install -g @anthropic-ai/claude-code` |
| **Node.js 18+** | Construye la página | [nodejs.org](https://nodejs.org) — toma la versión **LTS** |
| **Git** | Solo si copias los archivos tú | Suele venir instalado. [git-scm.com](https://git-scm.com) si no |

Sin cuenta de Vercel. Sin claves de API. Sin registrarte en nada. Si ya tienes Claude Code y
Node, puedes empezar.

---

## Qué pasa después

**Te pregunta cosas.** Cuatro rondas cortas: qué haces, para quién, qué aspecto quieres, qué
quieres que haga quien entre. De dos en dos o de tres en tres.

¿Te atascas en alguna? Di **"decide tú"** y decide, te cuenta qué eligió y sigue.

**Te enseña una dirección.** Colores, tipografías, estructura, explicado en palabras sencillas.
Dices que sí o pides otra cosa. Este es el momento en el que le das forma.

**Construye.** Tú miras. Aquí no hay nada que hacer.

**Lo ves.** Te levanta la página en tu computadora y te da un enlace para abrirla. Le dices qué
no te encaja — "la parte de arriba grita demasiado", "las fotos más grandes" — lo cambia y te lo
vuelve a enseñar.

**Lo publica.** Un comando, sin cuenta, y sale una URL que funciona para cualquiera desde
cualquier dispositivo. Si quieres quedarte la dirección para siempre, te da un enlace para
reclamarla con una cuenta gratis de Vercel.

**Y luego hace lo que no hace nadie.** Sigue abajo.

---

## La parte que los demás se saltan

Casi todas las herramientas de webs con IA se detienen en "aquí tienes tu página bonita". PageKit
sigue, solo, sin que te registres en nada:

- **Datos estructurados** para que Google entienda qué es tu negocio, dónde está y cuándo abre
  — usando solo datos que le has dado tú
- **`llms.txt`** — el archivo que le dice a ChatGPT, Claude y Perplexity qué es tu web, en un
  formato que leen limpio en lugar de adivinarlo de tu HTML
- **`robots.txt`** nombrando explícitamente a los rastreadores de IA, para que ninguno tenga que
  adivinar si es bienvenido
- **Una pasada de citabilidad** sobre tus textos: reescribe las frases vagas en frases concretas
  que una IA pueda citar. «Masa madre en horno de leña desde las 6 de la mañana en Malasaña» se
  cita. «Pan artesano de calidad» no
- **Metadatos completos** — el título, la descripción y la imagen que salen cuando alguien
  comparte tu enlace
- **Sitemap y favicon**

Al final te ofrece una vez, solo una, acompañarte a verificar la web en Google Search Console.
Dices que no y no vuelve a sacar el tema.

### Y si la página está en español

Lleva la skill [`landing`](skills/landing/), que no existe en ningún otro kit:

- Tuteo, usted o voseo, elegido según el país y mantenido en toda la página, incluidos los
  botones, los formularios y el aviso de cookies
- Nada de `vosotros` en una web para Latinoamérica
- Nada de "Aprende más", ni títulos en Mayúsculas De Cada Palabra, ni interrogaciones sin `¿`
- Precios, fechas y teléfonos en el formato del país que corresponda
- Los enlaces legales que una web en España está obligada a tener: aviso legal, política de
  privacidad y política de cookies, más la casilla de consentimiento sin premarcar en cada
  formulario
- Comprueba que la tipografía elegida tiene `ñ`, `¿`, `¡` y mayúsculas acentuadas

Y nunca se inventa un NIF, una dirección ni una reseña. Si no le has dado esos datos, te dice que
los pongas tú.

---

## Qué construye

Next.js 16, Tailwind CSS 4, shadcn/ui, TypeScript y Motion. El mismo conjunto de herramientas que
usan los equipos profesionales. El código queda en una carpeta `site/` y es tuyo: edítalo, dáselo
a un programador o alójalo donde quieras.

Seis estructuras, elegidas según tus respuestas: portafolio, negocio local, profesional de
servicios, producto único, evento y próximamente.

---

## Para trabajo de cliente

Si haces webs para otros, la parte útil es la entrevista. Lo que cuesta una landing pequeña no
es el código: es sacarle un briefing a un cliente que no sabe lo que quiere y luego escribir los
textos de un negocio que conociste hace una hora.

PageKit hace esa entrevista, se queda con las respuestas y no se inventa ni un dato que el
cliente no le haya dado. Te llevas un briefing de verdad, una página diseñada sobre un stack que
sabes mantener, y la capa de SEO y visibilidad en IA ya hecha, que es justo la que se suele
cobrar aparte o saltarse sin decirlo.

Siéntate con el cliente y hazlo en vivo, o hazlo tú con sus respuestas. En los dos casos sale
una carpeta `site/` de Next.js normal. Nada que explicarle, nada que migrar después, ninguna
factura de plataforma a tu nombre.

Licencia MIT. Haz webs de clientes con esto, cóbralas y quita la línea del crédito si el cliente
prefiere no llevarla. Para eso está la licencia.

---

## Qué lleva dentro

Dieciséis skills en [`skills/`](skills/). Se cargan solas una vez instaladas.

**Dieciséis suenan a muchas; no ocupan contexto.** Las skills se cargan cuando hacen falta: el
agente lee la descripción de una línea y abre el archivo completo solo si lo necesita. Una
construcción normal abre cinco o seis. La skill de diseño no está en contexto mientras corre la
pasada de SEO, ni al revés.

**Diseño**

| Skill | Qué hace |
|---|---|
| [`design-taste-frontend`](skills/design-taste-frontend/) | El criterio de diseño. Hecha para landings y portafolios, y hecha para que no parezca generada por IA |
| [`minimalist-ui`](skills/minimalist-ui/) | Limpio, editorial, monocromo cálido |
| [`high-end-visual-design`](skills/high-end-visual-design/) | Profundidad y movimiento de agencia cara |
| [`industrial-brutalist-ui`](skills/industrial-brutalist-ui/) | Crudo, técnico, imprenta suiza |
| [`full-output-enforcement`](skills/full-output-enforcement/) | Evita que Claude corte archivos o deje "…resto del código" |

**Textos**

| Skill | Qué hace |
|---|---|
| [`copywriting`](skills/copywriting/) | Titulares, propuesta de valor, botones que dicen algo |
| [`cro`](skills/cro/) | Revisa que la página realmente convenza |
| [`landing`](skills/landing/) | Español que suena a español, no a inglés traducido |

**Visibilidad**

| Skill | Qué hace |
|---|---|
| [`seo-geo`](skills/seo-geo/) | Que te citen las AI Overviews, ChatGPT y Perplexity |
| [`seo-schema`](skills/seo-schema/) | Datos estructurados — JSON-LD |
| [`seo-content`](skills/seo-content/) | Calidad de contenido y E-E-A-T |
| [`seo-local`](skills/seo-local/) | Búsqueda local, para cualquier negocio con dirección |
| [`seo-sitemap`](skills/seo-sitemap/) | Sitemaps y `robots.txt` |
| [`llms-txt`](skills/llms-txt/) | Escribe y valida el `llms.txt` |

**Construcción**

| Skill | Qué hace |
|---|---|
| [`pagekit`](skills/pagekit/) | Las siete fases, utilizables por separado en cualquier proyecto |
| [`vercel-deploy`](skills/vercel-deploy/) | Lo publica. Sin cuenta de Vercel |

Ocho vienen de otras personas, todas con licencia MIT. Las fuentes, los commits fijados y cada
cambio hecho sobre ellas están en [`skills/ATTRIBUTION.md`](skills/ATTRIBUTION.md).

---

## Preguntas

**¿En qué se diferencia de v0, Lovable o Bolt?**
Esos son productos alojados, con su propio editor y su propia factura. Tú escribes un prompt,
ellos generan, y el código vive en su plataforma hasta que lo exportas. PageKit corre dentro del
agente que ya pagas, y lo que sale es una carpeta de Next.js normal en tu disco desde el primer
segundo: no hay nada que exportar ni nada que seguir pagando. La diferencia grande está en la
última fase: esas herramientas te dan una página, PageKit además hace los datos estructurados,
el `llms.txt`, las reglas de rastreo y la pasada de citabilidad para que la página se pueda
encontrar y citar. Y te entrevista antes, en vez de adivinar a partir de un prompt.

**¿Esto no es solo un CLAUDE.md?**
Es justo lo que hay que preguntar, y no. `CLAUDE.md` coordina: lleva las siete fases, las pausas
y la recuperación de errores. El conocimiento está en dieciséis skills separadas que se cargan
cuando hacen falta: un sistema de diseño anti-genérico, copywriting de conversión, datos
estructurados, GEO, convenciones del español. Alrededor del 90% de lo que hace bueno el
resultado está en esos archivos, no en las instrucciones. Y como son skills de verdad, puedes
instalar cualquiera por separado y usarla para otra cosa.

**¿Necesito saber programar?**
No. Respondes preguntas y reaccionas a lo que ves.

**¿Es gratis?**
El kit es MIT y gratis. Necesitas una suscripción a Claude Code de Anthropic. Node, Git y la
publicación son gratis, y no hace falta cuenta de Vercel.

**¿Puedo editar la web después?**
Sí. Es Next.js estándar, en la carpeta `site/`. Es tuya. Cualquier programador puede continuarla.

**¿Y si el diseño no me gusta?**
Dilo concreto: "los colores son fríos", "el titular es pequeño". Lo cambia y te lo enseña. Si
quieres algo completamente distinto, dilo y rehace el diseño desde el principio.

**¿Puedo usar mi dominio?**
Sí. Reclama la publicación con una cuenta gratis de Vercel y agrega tu dominio desde el panel. Te
guía con los ajustes de DNS.

**¿Funciona en el celular?**
Todas las páginas se hacen mobile-first y se comprueban a 375, 768, 1024 y 1440px.

**¿Me va a inventar testimonios o reseñas?**
No. Solo escribe cosas que le hayas dicho tú. Si no tienes testimonios, la página no lleva
sección de testimonios.

---

## Si algo falla

**`command not found: claude`** — `npm install -g @anthropic-ai/claude-code`

**`command not found: node`** — instala desde [nodejs.org](https://nodejs.org), versión LTS

**El enlace de vista previa no carga** — comprueba que la terminal sigue funcionando. Prueba
`npm run dev -- --port 3001` y abre el puerto 3001.

**Un comando parece colgado y no sale nada** — dile a Claude "ese comando se quedó colgado".
Conoce las causas habituales y cómo salir.

**Claude parece perdido** — di "vamos a empezar el cuestionario otra vez desde el principio".

---

## Créditos

### La línea del pie

Cada página que hace PageKit lleva una línea al final del pie:

> Hecho con PageKit por **Skills Agentes**

"Skills Agentes" enlaza a [skillsagentes.com](https://skillsagentes.com). Texto pequeño, gris,
la última línea, igual que hacen WordPress, Webflow o Carrd. Ese enlace es lo que mantiene el
kit gratis.

¿No lo quieres? Dile a Claude *"quita el crédito"* y desaparece, sin recortar nada.

### Las skills sobre las que está hecho

Ocho de las dieciséis skills incluidas son trabajo de otras personas, usado con licencia MIT.
PageKit sería mucho menos sin ellas.

| Skills | De | Por |
|---|---|---|
| `design-taste-frontend`, `minimalist-ui`, `high-end-visual-design`, `industrial-brutalist-ui`, `full-output-enforcement` | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | [@Leonxlnx](https://github.com/Leonxlnx) |
| `seo-geo`, `seo-schema`, `seo-content`, `seo-local`, `seo-sitemap` | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | [@AgriciDaniel](https://github.com/AgriciDaniel) |
| `copywriting`, `cro` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | [@coreyhaines31](https://github.com/coreyhaines31) |
| `vercel-deploy` | [Vercel](https://vercel.com) | Vercel |

Vienen incluidas sin modificar, fijadas a un commit concreto, para que el kit funcione en cuanto
lo descargas y no tengas que instalar nada. Los commits fijados y todos los cambios hechos —
renombrar carpetas para que coincidan con el nombre de cada skill y quitar las suites de tests
de origen — están en [`skills/ATTRIBUTION.md`](skills/ATTRIBUTION.md).

Si quieres cualquiera de ellas por separado, instálala desde los repos de arriba. Valen la pena
por sí solas.

---

MIT. Hecho por [Jon Kraayenbrink](https://jonkraayen.com) · [X](https://x.com/kraayenjon) · [LinkedIn](https://www.linkedin.com/in/jonathan-kraayenbrink/) · [Skills Agentes](https://skillsagentes.com)
