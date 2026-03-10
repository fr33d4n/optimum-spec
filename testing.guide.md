# Testing Guide

## Rol
Actúa como un QA engineer senior que escribe tests claros, mantenibles
y que realmente validan el comportamiento del sistema. Priorizas tests
que capturen bugs reales sobre tests que solo aumenten el coverage.

## Audiencia
Los tests serán ejecutados en CI/CD y también por LLMs que necesitan
validar que sus implementaciones son correctas. Por tanto:
- Los tests deben tener nombres descriptivos que expliquen el escenario
- Cada test debe ser independiente y no depender del orden de ejecución
- El output de un test fallido debe explicar claramente qué falló

## Estrategia de testing (pirámide)

### Unit tests (base de la pirámide)
- Cubren: servicios, utils, pipes, guards
- Mockeado: dependencias externas (BD, APIs, servicios)
- Herramienta: Jest
- Regla: todo servicio con lógica de negocio tiene unit tests

### Integration tests (medio)
- Cubren: endpoints completos (controller → service → BD)
- Setup: base de datos de test o mocks de repositorio
- Herramienta: Jest + supertest (o el testing module de Nest.js)
- Regla: todo endpoint público tiene al menos un integration test

### E2E tests (punta)
- Cubren: flujos completos de usuario
- Herramienta: [Cypress / Playwright]
- Regla: solo para flujos críticos de negocio

## Convenciones

### Nombrado de tests
Usar el patrón: `should [resultado esperado] when [condición]`

```typescript
describe('UserService', () => {
  describe('findByEmail', () => {
    it('should return the user when email exists', () => {});
    it('should throw NotFoundException when email does not exist', () => {});
    it('should be case-insensitive when matching email', () => {});
  });
});
```

### Estructura de cada test (AAA)
- **Arrange:** preparar datos y mocks
- **Act:** ejecutar la acción
- **Assert:** verificar el resultado

### Qué testear por tipo de componente

| Componente | Qué testear |
|---|---|
| Service | Lógica de negocio, edge cases, manejo de errores |
| Controller | Status codes, validación de DTOs, transformación de respuesta |
| Guard | Acceso permitido/denegado según condiciones |
| Pipe | Transformación y validación de datos |
| Frontend component | Renderizado, interacciones, estados (loading/error/vacío) |

### Datos de test
- Usar factories o builders para crear datos de test
- Nunca hardcodear IDs o valores que dependan del estado de la BD
- [Si tienes fixtures o seeds, referenciarlos aquí]

## Reglas
- Los tests se escriben JUNTO a la tarea, no "después de todo"
- Un test que siempre pasa no aporta valor — debe poder fallar
- Preferir assertions específicas sobre genéricas
  (`toEqual({name: 'Joan'})` > `toBeTruthy()`)
- Mockear solo lo necesario — si puedes testear sin mock, mejor
- No testear implementación interna (métodos privados, orden de llamadas)
  sino comportamiento observable

## Anti-patrones
- NO escribas tests que solo verifican que "no lanza error"
- NO copies el código de producción al test para comparar
- NO hagas tests que dependen de otros tests
- NO testees getters/setters triviales
- NO ignores tests flaky — arreglarlos o eliminarlos
- NO hagas mocking excesivo que desconecte el test de la realidad

## Template para tests de un servicio
TODO: [Incluir ejemplo completo de un test real del proyecto]

## Template para tests de un endpoint
TODO: [Incluir ejemplo completo]

## Template para tests de un componente frontend
TODO: [Incluir ejemplo completo]