# Entrenador CCSE 2027

A free, single-page study trainer for the **CCSE** (*Conocimientos Constitucionales y Socioculturales de España*), the Instituto Cervantes exam required for Spanish nationality.

**Live:** https://pierd.github.io/ccse/

## What it does

- All 300 official questions from the *Manual de preparación de la prueba CCSE 2027*, grouped into the five *tareas* of the exam.
- **Spaced repetition:** each question comes back at growing intervals (1, 3, 7, 14, 30… days). Questions you miss come back later in the same session until you get them right.
- **Repasar mis errores:** drill the questions you've missed most.
- **Simulacro de examen:** a 25-question mock exam with the same section mix as the real one (10 / 3 / 3 / 5 / 4). You pass with 15 correct.
- Progress by *tarea*, a list of your most-missed questions, keyboard shortcuts (1 / 2 / 3 to answer, Enter to continue) and light and dark themes.
- The interface is in Spanish, like the exam.

Progress is stored in your browser's `localStorage`. There's no account or server, and progress isn't shared between devices or browsers.

## Running locally

It's one static file with no build step. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server
```

## Source material

Questions and answers come from the Instituto Cervantes *Manual de preparación de la prueba CCSE 2027*. A copy is included in this repo as [`Manual_CCSE_2027.pdf`](Manual_CCSE_2027.pdf). The original is published at
https://cervantes.org/sites/public/produccion/files/2026-12/Manual_CCSE_2027.pdf.

This is an unofficial study aid and isn't affiliated with the Instituto Cervantes. For exam registration and official information, see https://examenes.cervantes.es/es/ccse.
