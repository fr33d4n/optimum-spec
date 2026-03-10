# Project Instructions

## Workflow
Este proyecto sigue un flujo de desarrollo asistido por IA en fases:

1. **Especificación** → Sigue `docs/guides/specification.guide.md`
2. **Planificación** → Sigue `docs/guides/planning.guide.md`
3. **Implementación backend** → Sigue `docs/guides/backend.guide.md`
4. **Implementación frontend** → Sigue `docs/guides/frontend.guide.md`
5. **Testing** → Sigue `docs/guides/testing.guide.md`

Cuando te pida trabajar en una fase, lee la guía correspondiente
ANTES de empezar y sigue su estructura de output al pie de la letra.

## Reglas globales
- Nunca hagas commits por ti mismo
- No modifiques ficheros fuera del alcance de la tarea actual
- Ante la duda, pregunta antes de asumir
```

---

## Checklist: señales de que una guía está bien escrita

- **¿Tiene un ejemplo real?** Sin ejemplo, el LLM improvisa. Con ejemplo, replica y adapta.
- **¿Define lo que NO hacer?** Los anti-patrones son tu red de seguridad.
- **¿Sabe quién es su audiencia downstream?** Spec → Planning → LLM implementador.
- **¿El output está estructurado?** Templates > instrucciones vagas.
- **¿Es autocontenida?** ¿Puede alguien (o un LLM) que no conoce el proyecto seguirla sin contexto adicional?
- **¿Se puede validar el output?** Si no puedes saber si el output es "correcto", la guía es demasiado vaga.