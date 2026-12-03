# Study

Mi sistema de estudio personal. No es una colección de resúmenes de cursos, sino una Knowledge Base de **lo que realmente entiendo**: conceptos explicados con mis palabras, correcciones, conexiones con lo que ya sé y prácticas.

## Cómo funciona

1. Estudio una clase o sección (curso, libro, documentación…).
2. Le explico a un agente de Claude Code lo que aprendí, aunque sea de forma desordenada.
3. El agente analiza qué entendí bien, qué falta y qué está mal. Me hace preguntas antes de darme la respuesta.
4. Solo lo que aporta va a la Knowledge Base, en archivos Markdown.

Prioridad: **aprender > practicar > comprender > consolidar > documentar**.

## Estructura

```
Study/
├── CLAUDE.md          # método común del agente (vale para todos los cursos)
├── Study-guide/
│   └── prompt.txt     # prompt original completo, para usarlo fuera de Claude Code
└── Courses/
    └── <Tema>/        # una carpeta por curso
        ├── CLAUDE.md             # lo específico del curso
        ├── README.md             # índice de la KB del curso
        ├── pending.md            # preguntas, prácticas y dudas pendientes
        ├── learning-strategy.md  # diagnóstico de cómo aprendo
        ├── knowledge/            # notas conceptuales
        ├── reference/            # material de consulta
        └── img/                  # diagramas SVG
```

Los diagramas son SVG o texto: se ven igual en GitHub y en VS Code sin instalar nada.

## Cursos

- [Cybersecurity](Courses/Cybersecurity/README.md): ciberseguridad defensiva, enfocada en cloud security en AWS.

## Empezar un curso nuevo

Crea `Courses/<Tema>/` con un `CLAUDE.md` corto (tema, alcance y conexiones típicas) y abre ahí una sesión de Claude Code. El agente sigue el resto del método desde [CLAUDE.md](CLAUDE.md). Añade el curso a la lista de arriba.
