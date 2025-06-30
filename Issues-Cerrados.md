# Issues Cerrados - Servicio Core

## #14: build(release): release 0.1.0 and update dependencies
**Creado:** 2025-06-30T18:37:56+00:00
**Cerrado:** 2025-06-30T18:38:53+00:00

**Milestone:** Mejoras Stock

**Labels:** documentation, dependencies

## Descripción
Este PR actualiza la versión del proyecto a 0.1.0, incorpora las últimas actualizaciones de dependencias y actualiza la documentación del proyecto. Resuelve la issue #13.

## Cambios Realizados
- [x] Actualización de la versión del proyecto a `0.1.0` en `pom.xml`.
- [x] Actualización de las versiones de Spring Boot, Spring Cloud y SpringDoc OpenAPI.
- [x] Adición de la dependencia `feign-hc5`.
- [x] Actualización de `CHANGELOG.md` con las nuevas entradas de funcionalidades.
- [x] Actualización de `README.md` con las nuevas versiones de dependencias y un badge de versión.

## Impacto Potencial
- [ ] Los cambios en las versiones de las dependencias podrían tener un impacto en la compatibilidad con versiones anteriores. Se recomienda una revisión exhaustiva.

## Verificación
1. `git checkout 13-actualización-de-versión-y-dependencias`
2. `mvn clean install`
3. `mvn spring-boot:run`
4. Verificar que la aplicación se inicia correctamente y que las dependencias se han actualizado.
5. Revisar `CHANGELOG.md` y `README.md` para confirmar las actualizaciones.

## Notas Adicionales
Este PR es parte del proceso de release de la versión 0.1.0.

---

## #13: Actualización de versión y dependencias
**Creado:** 2025-06-30T18:22:20+00:00
**Cerrado:** 2025-06-30T18:38:55+00:00

**Milestone:** Mejoras Stock

**Labels:** dependencies

Se han realizado las siguientes actualizaciones en el repositorio:

### `CHANGELOG.md`
- Se ha actualizado con la nueva versión `0.1.0` y se han añadido las entradas de las nuevas funcionalidades.

### `README.md`
- Se han actualizado las versiones de Spring Boot, Spring Cloud y SpringDoc OpenAPI.
- Se ha añadido un badge de versión para la `0.1.0`.

### `pom.xml`
- Se ha actualizado la versión de `spring-boot-starter-parent` a `3.5.3`.
- Se ha actualizado la versión del servicio `stock-service` a `0.1.0`.
- Se ha actualizado la versión de `spring-cloud.version` a `2025.0.0`.
- Se ha añadido la dependencia `feign-hc5`.
- Se ha actualizado la versión de `springdoc-openapi-starter-webmvc-ui` a `2.8.9`.

### Commits Relevantes:
- `10d83ff`: Merge pull request #12 from ETEREA-services/11-issue-actualización-de-dependencias-y-mejoras-en-documentación
- `55382f5`: feat(deps): actualización de dependencias y mejoras en documentación

---

## #12: feat(deps): actualización de dependencias y mejoras en documentación
**Creado:** 2025-05-28T09:25:12+00:00
**Cerrado:** 2025-05-28T09:25:45+00:00

**Milestone:** Mejoras Stock

**Labels:** documentation, enhancement

- Actualización de Spring Boot a 3.4.5

- Actualización de Spring Cloud a 2024.0.1

- Actualización de SpringDoc OpenAPI a 2.8.8

- Actualización de Apache POI a 5.4.1

- Agregado de Spring Validation y Caffeine

- Implementación de workflow para documentación

- Creación de scripts para generación automática de docs

- Mejoras en logging y manejo de errores

- Actualización de README y CHANGELOG

Closes #11

---

## #11: Issue: Actualización de Dependencias y Mejoras en Documentación
**Creado:** 2025-05-28T09:15:27+00:00
**Cerrado:** 2025-05-28T09:25:47+00:00

**Milestone:** Mejoras Stock

**Labels:** documentation, enhancement

# Issue: Actualización de Dependencias y Mejoras en Documentación

## Descripción
Se han realizado varias actualizaciones y mejoras significativas en el proyecto, incluyendo actualizaciones de dependencias, mejoras en la documentación y optimizaciones en el código.

## Cambios Realizados

### Actualizaciones de Dependencias
- Spring Boot actualizado a versión 3.4.5
- Spring Cloud actualizado a versión 2024.0.1
- SpringDoc OpenAPI actualizado a versión 2.8.8
- Apache POI actualizado a versión 5.4.1
- Agregadas nuevas dependencias:
  - Spring Validation para validación de datos
  - Caffeine para caché de alto rendimiento

### Mejoras en Documentación
- Creación de nuevo workflow `pages.yml` para despliegue automático de documentación
- Implementación de scripts para generación automática de documentación:
  - `fetch_github_data.py`: Obtención de datos de GitHub
  - `generate_docs.py`: Generación de documentación
  - `generate_wiki.py`: Generación de wiki técnica
- Actualización de la documentación principal:
  - Nuevo archivo `CHANGELOG.md` siguiendo el formato Keep a Changelog
  - Mejoras en `README.md` con badges y descripción detallada
  - Actualización de `docs/_config.yml` y `docs/index.md`

### Optimizaciones de Código
- Mejoras en el logging de movimientos de stock
- Corrección en el manejo de cuentas nulas en ajustes de stock
- Optimización del comando Maven en CI/CD
- Implementación de mejor manejo de errores en scripts de documentación

## Impacto
- Mejora en la estabilidad y rendimiento del servicio
- Documentación más completa y mantenible
- Mejor trazabilidad de cambios
- Optimización del proceso de CI/CD

## Tareas Relacionadas
- [ ] Verificar compatibilidad de las nuevas versiones en entorno de desarrollo
- [ ] Actualizar la documentación de despliegue si es necesario
- [ ] Revisar y actualizar tests si es necesario
- [ ] Monitorear el rendimiento después de las actualizaciones

## Etiquetas
- `enhancement`
- `documentation`
- `dependencies`
- `ci-cd`

## Milestone
v1.1.0

## Prioridad
Media

## Estimación
3 días

---

## #10: chore(dependencies): update Spring Boot Starter Parent version to 3.4.1
**Creado:** 2024-12-21T16:44:13+00:00
**Cerrado:** 2024-12-21T16:44:34+00:00

Updated the pom.xml file to change the Spring Boot Starter Parent version from 3.4.0 to 3.4.1.

Closes #9

---

## #9: Update Spring Boot Starter Parent Version from 3.4.0 to 3.4.1
**Creado:** 2024-12-21T16:39:31+00:00
**Cerrado:** 2024-12-21T16:44:35+00:00

**Labels:** enhancement

### Issue Title
Update Spring Boot Starter Parent Version from 3.4.0 to 3.4.1

### Issue Description
The `pom.xml` file of the `ETEREA.stock-service` repository has been updated to change the Spring Boot Starter Parent version from `3.4.0` to `3.4.1`.

#### Details:
- **File:** [`pom.xml`](https://github.com/ETEREA-services/ETEREA.stock-service/blob/808721a7968a3c629a6229edbfb5cf8d40b0e909/pom.xml)
- **Commit:** [e49b004](https://github.com/ETEREA-services/ETEREA.stock-service/commit/e49b00470ddcc0ad18479a312a1d2d8586362e1f)
- **Author:** dqmdz
- **Date:** 2024-12-05

### Steps to Reproduce
1. Open the `pom.xml` file in the `ETEREA.stock-service` repository.
2. Observe the version change in the parent tag from `3.4.0` to `3.4.1`.

### Expected Behavior
The `pom.xml` should now use the updated version `3.4.1` of Spring Boot Starter Parent.

### Actual Behavior
The version was successfully updated.

### Additional Context
This update is part of a series of version upgrades to maintain the project dependencies up to date.

Please review the changes and ensure everything works as expected with the new version.

---

## #8: Upgrading versions
**Creado:** 2024-12-05T21:00:51+00:00
**Cerrado:** 2024-12-05T21:00:58+00:00

Sin descripción

---

## #7: Upgrading versions
**Creado:** 2024-11-15T08:46:04+00:00
**Cerrado:** 2024-11-15T08:46:11+00:00

Sin descripción

---

## #6: Agregado de importación de ajuste de stock
**Creado:** 2024-10-22T15:32:06+00:00
**Cerrado:** 2024-10-22T15:32:13+00:00

Sin descripción

---

## #5: Fecha added to get articulo
**Creado:** 2024-10-13T20:16:27+00:00
**Cerrado:** 2024-10-13T20:16:38+00:00

Sin descripción

---

## #4: Adding Stock Service
**Creado:** 2024-10-07T11:03:13+00:00
**Cerrado:** 2024-10-07T11:03:27+00:00

Sin descripción

---

## #3: Carga Inventario Added
**Creado:** 2024-10-01T18:39:57+00:00
**Cerrado:** 2024-10-01T18:40:05+00:00

Sin descripción

---

## #2: Inventario Turno Added
**Creado:** 2024-09-29T21:32:43+00:00
**Cerrado:** 2024-09-29T21:33:03+00:00

Sin descripción

---

## #1: Update README.md
**Creado:** 2024-09-29T09:43:51+00:00
**Cerrado:** 2024-09-29T09:43:58+00:00

Sin descripción

---

