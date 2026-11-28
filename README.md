# SOC Training Lab

Laboratorio personal en español para practicar fundamentos Blue Team, desarrollar criterio de analista SOC y prepararse progresivamente para HTB CDSA.

## Características

- Interfaz completamente en español, responsive y con alto contraste.
- Biblioteca de retos con búsqueda y filtros por área, dificultad y estado.
- Guías paso a paso con preparación, comandos, evidencia esperada y preguntas de investigación.
- Pistas progresivas para orientar sin regalar la conclusión.
- Registro de notas, checklist y estado de cada caso.
- Progreso guardado localmente en el navegador (`localStorage`).
- Ruta de aprendizaje orientativa hacia competencias SOC/CDSA.
- No necesita backend, base de datos ni instalación de dependencias.

## Ejecutar localmente

La forma más sencilla es abrir `index.html` en un navegador.

Opcionalmente, desde la carpeta del proyecto:

```bash
python3 -m http.server 8000
```

Luego abre http://localhost:8000

## Publicar con GitHub Pages

1. Crea un repositorio en GitHub, por ejemplo `soc-training-lab`.
2. Sube `index.html`, `styles.css`, `app.js` y este `README.md` a la raíz del repositorio.
3. En el repositorio, entra en **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
6. GitHub Pages publicará el sitio en unos minutos.

## Añadir un reto

En `app.js`, añade un objeto al arreglo `challenges`. Cada reto utiliza estos campos:

- `id`: identificador único, sin espacios.
- `week` y `number`: semana y número de caso.
- `title`, `category`, `level`, `time`, `description`.
- `skills`: lista de conceptos.
- `objective`, `setup`, `steps`, `commands`, `evidence`, `questions`, `hint`, `deliverable`.

Ejemplo mínimo:

```js
{
  id: "nuevo-caso",
  week: 3,
  number: "07",
  title: "Nombre del caso",
  category: "Detección",
  level: "Intermedio",
  time: "45–60 min",
  description: "Qué vas a investigar.",
  skills: ["SIEM", "Logs"],
  objective: "Objetivo medible.",
  setup: "Entorno autorizado que necesitas.",
  steps: ["Paso 1", "Paso 2"],
  commands: ["# comando de ejemplo"],
  evidence: ["Evidencia 1", "Evidencia 2"],
  questions: "Preguntas que debes responder.",
  hint: "Pista sin revelar la solución.",
  deliverable: "Qué debes documentar."
}
```

## Privacidad y límites

- Las notas y el progreso permanecen en el navegador donde se utiliza el sitio.
- No existe autenticación, sincronización entre dispositivos ni almacenamiento remoto.
- Los registros mostrados en el panel son ejemplos ilustrativos, no telemetría en vivo.
- Los retos deben ejecutarse únicamente en laboratorios propios o entornos con autorización explícita.
- La ruta es una guía de estudio orientativa, no una reproducción del temario oficial de HTB Academy.

## Personalización

- `styles.css`: colores, tipografía, espaciado y diseño.
- `app.js`: retos, filtros, estado y comportamiento.
- `index.html`: estructura y textos de las secciones.
