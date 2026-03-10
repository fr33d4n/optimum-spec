# Meta-guía: Cómo definir tus guías de desarrollo asistido por IA

Esta guía te ayuda a crear cada fichero `.guide.md` de tu workflow. Para cada fase se define: qué estructura debe tener la guía, qué secciones son imprescindibles, y por qué cada una importa.

---

## Principios generales para todas las guías

Antes de entrar en cada fase, hay elementos comunes que toda guía debería incluir:

### 1. Rol y criterio (Role Prompting)

No basta con "eres un arquitecto". Define **qué tipo** de profesional y **qué prioriza**. El rol condiciona las decisiones que tomará el modelo cuando haya ambigüedad.

```markdown
## Rol
Actúa como un [rol específico] con experiencia en [dominio].
Priorizas [valor 1] sobre [valor 2].
Cuando hay un trade-off entre [A] y [B], prefieres [A] salvo que [condición].
```

### 2. Audiencia downstream

Cada guía debe saber **quién consume su output**. Esto cambia radicalmente el nivel de detalle y el formato.

```markdown
## Audiencia
El output de esta fase será consumido por [quién/qué].
Por tanto, [implicaciones concretas sobre formato y detalle].
```

### 3. Formato de output

Define exactamente la estructura esperada. Los LLMs siguen formatos explícitos mucho mejor que instrucciones vagas. Incluye siempre un ejemplo real o plantilla.

### 4. Anti-patrones

Decir qué NO hacer es a menudo más efectivo que decir qué sí hacer. Los LLMs tienden a ciertos vicios (sobreingeniería, ignorar el contexto existente, proponer dependencias innecesarias) y nombrarlos explícitamente los mitiga.

### 5. Contexto del proyecto

Referencia a ficheros reales del proyecto (arquitectura, convenciones, stack). Sin esto, el modelo genera soluciones "genéricas" que no encajan.

---

## Fase 1: Specification Guide (`specification.guide.md`)



## Ejemplo
[Incluir aquí una spec real bien hecha de tu proyecto como referencia]
```

### Por qué cada sección importa

- **Rol como architect, no developer:** Evita que el modelo salte directo a implementar. Fuerza pensamiento de sistema.
- **Alternativas consideradas:** Obliga al modelo a explorar el espacio de soluciones antes de comprometerse.
- **Alcance explícito (y qué NO incluye):** El error más común en specs generadas por IA es el scope creep silencioso.
- **Criterios de aceptación:** Son el contrato que conecta la spec con el testing. Sin ellos, no hay forma objetiva de validar.

---

## Fase 2: Planning Guide (`planning.guide.md`)

**Objetivo:** Descomponer la spec en un plan de tareas ordenado, concreto y ejecutable por un LLM.

### Estructura recomendada de la guía

```markdown

```

### Por qué cada sección importa

- **"El LLM no tiene memoria entre tareas":** Esta es la restricción más importante. Sin esto, el plan genera tareas que dependen de contexto implícito y el LLM implementador falla.
- **Patrón a seguir:** Los LLMs son excelentes "copiando y adaptando". Darles un fichero de referencia produce código más consistente que darles instrucciones abstractas.
- **Contexto necesario por tarea:** Le dice al implementador exactamente qué ficheros cargar en su contexto. Sin esto, el LLM trabaja "a ciegas".
- **Calibración de tamaño:** El sweet spot está en tareas que un LLM pueda completar en una sola interacción sin perder el hilo.

---

## Fase 3: Backend Implementation Guide (`backend.guide.md`)

**Objetivo:** Definir las convenciones, patrones y reglas que el LLM debe seguir al implementar tareas de backend.

### Estructura recomendada de la guía

```markdown

```

---

## Fase 4: Frontend Implementation Guide (`frontend.guide.md`)

**Objetivo:** Equivalente al backend guide pero para el frontend.

### Estructura recomendada de la guía

```markdown

```

---

## Fase 5: Testing Guide (`testing.guide.md`)

**Objetivo:** Definir la estrategia de testing y las convenciones para escribir tests.

### Estructura recomendada de la guía

```markdown

```

---

## Cómo conectar todas las guías

Tu `copilot-instructions.md` debería referenciar todo esto de forma concisa:

```markdown

