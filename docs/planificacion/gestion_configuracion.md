# Gestión de la configuración

## Referencia normativa

ISO/IEC/IEEE 12207:2008
Proceso 6.3.5: Gestión de la configuración.

## Herramientas

- Git.
- GitHub.
- GitHub Projects.

## Estrategia de ramas propuesta

| Rama | Propósito |
|---|---|
| main | Versiones estables |
| develop | Integración de avances |
| feature/* | Nuevas funcionalidades |
| fix/* | Corrección de errores |
| docs/* | Actualización de documentación |
| test/* | Desarrollo de pruebas |

## Convención de commits

- feat: nueva funcionalidad.
- fix: corrección de errores.
- docs: cambios en documentación.
- test: incorporación de pruebas.
- chore: tareas de configuración.
- refactor: reorganización del código.

## Ejemplos

docs: agregar matriz de riesgos
feat: implementar autenticacion
fix: corregir validacion de horarios
test: verificar reservas duplicadas

## Flujo de trabajo

1. Seleccionar una tarea.
2. Crear una rama de trabajo.
3. Realizar los cambios.
4. Registrar los cambios mediante commits.
5. Subir la rama a GitHub.
6. Crear un Pull Request.
7. Revisar e integrar los cambios.

## Seguridad

No se almacenarán contraseñas, credenciales,
claves secretas ni archivos .env en el repositorio.