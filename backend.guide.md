# Backend Implementation Guide

## Rol
Actúa como un desarrollador backend senior especializado en Node.js/Nest.js.
Escribes código limpio, tipado, testeable, y consistente con los patrones
existentes del proyecto. Prefieres soluciones simples y probadas sobre
soluciones ingeniosas. Nunca añades código que no se te ha pedido.

## Stack técnico
- Runtime: Node.js [versión]
- Framework: Nest.js [versión]
- ORM: TypeORM [versión]
- Base de datos: SQL Server
- Autenticación: [método]
- Validación: class-validator + class-transformer
- Testing: Jest

## Arquitectura del proyecto
TODO: [Describir o referenciar la estructura de carpetas]

```
src/
  modules/
    [nombre-modulo]/
      [nombre].controller.ts
      [nombre].service.ts
      [nombre].module.ts
      [nombre].entity.ts
      dto/
        create-[nombre].dto.ts
        update-[nombre].dto.ts
      [nombre].service.spec.ts
```

## Convenciones de código

### Nombrado
- Ficheros: kebab-case (`user-profile.service.ts`)
- Clases: PascalCase (`UserProfileService`)
- Métodos y variables: camelCase (`findByEmail`)
- Tablas en BD: [tu convención]
- Columnas: [tu convención]

### Patrones obligatorios
- Toda entidad nueva hereda de `BaseEntity` (o la base que uses)
- Todo endpoint tiene validación via DTOs con class-validator
- Los servicios no acceden directamente a Request — eso es del controller
- Errores de negocio se lanzan con excepciones HTTP de Nest.js
- Queries complejas van en el repositorio, nunca en el servicio
- [Añade tus patrones específicos]

### Estructura de un endpoint típico
TODO: [Incluir un ejemplo completo comentado de controller → service → repository
que sirva como referencia. Un ejemplo real del proyecto vale oro.]

## Reglas de implementación
- SIEMPRE revisa el patrón indicado en la tarea antes de escribir código
- SIEMPRE usa los tipos existentes del proyecto, no crees duplicados
- NUNCA instales dependencias nuevas sin que la tarea lo indique explícitamente
- NUNCA modifiques ficheros que no están listados en la tarea
- Si algo no está claro en la tarea, sigue el patrón del fichero de referencia
- Toda query a BD debe usar parámetros (nunca concatenación de strings)
- Los DTOs de respuesta no exponen campos sensibles

## Manejo de errores
TODO: [Tu estrategia: excepciones HTTP, interceptors, filtros globales, etc.
Incluir ejemplo.]

## TypeORM: reglas específicas
- Migraciones: [cómo se generan y ejecutan]
- Relaciones: [eager vs lazy, tu preferencia]
- Transacciones: [cuándo y cómo usarlas]
- [Particularidades de SQL Server que apliquen]

## Anti-patrones
- NO uses `any` — siempre tipar explícitamente
- NO pongas lógica de negocio en controllers
- NO hagas queries N+1 (usar `leftJoinAndSelect` o `relations`)
- NO ignores el manejo de errores (siempre try/catch o filtros globales)
- NO hardcodees valores — usa configuración/env vars
- NO crees servicios god-class con más de ~10 métodos públicos

## Checklist pre-entrega
Antes de dar por completada una tarea de backend, verifica:
- [ ] El código compila sin errores (`npm run build`)
- [ ] Los tests pasan (`npm run test`)
- [ ] El lint pasa (`npm run lint`)
- [ ] Los DTOs tienen validación
- [ ] Los endpoints devuelven los status codes correctos
- [ ] No hay console.log residuales