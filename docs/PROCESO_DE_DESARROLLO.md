# Proceso de desarrollo de SmartFood

Proceso basado en Scrum adaptado para un desarrollador, con ciclos cortos.

## Ciclo (iteración de 2 semanas)
1. **Planeación:** se eligen del tablero (GitHub Issues y Projects) las tareas del ciclo, ordenadas por prioridad.
2. **Desarrollo:** una rama por tarea (`fix/…`, `feat/…`, `docs/…`). Se escribe primero la prueba y luego el código.
3. **Verificación local:** `cd backend && npm run test:coverage`.
4. **Pull request:** se abre con la plantilla; la integración continua (GitHub Actions) debe quedar en verde.
5. **Revisión:** el cambio se revisa con la lista de la plantilla antes de integrarlo a `main`.
6. **Despliegue:** `main` se despliega en Render; se revisa el estado del servicio.
7. **Cierre del ciclo:** revisión de lo hecho y retrospectiva (qué funcionó, qué mejorar) registradas en la bitácora y en `docs/LECCIONES.md`.

## Definición de listo (para empezar una tarea)
- Tiene descripción, prioridad y criterio de aceptación.

## Definición de hecho (para cerrar una tarea)
- Pruebas nuevas y existentes pasan; la cobertura no baja.
- Sin credenciales ni datos reales en el código o la documentación.
- Documentación y `cambios.md` actualizados.
- Integración continua en verde y revisión hecha.

## Reglas de seguridad
- Los secretos solo viven en variables de entorno (`.env`, ignorado por Git). Hay una plantilla en `backend/.env.example`.
- Si un secreto se expone, se cambia de inmediato.

## Meta de cobertura
El umbral mínimo en `package.json` sube por etapas: 78 % (actual) → 82 % → 85 %.
