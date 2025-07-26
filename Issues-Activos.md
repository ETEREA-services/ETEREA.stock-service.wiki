# Issues Activos - Servicio Core

## #15: Refactor: migración a Consul, actualización de dependencias y limpieza de scripts
**Creado:** 2025-07-26T14:29:20+00:00

**Milestone:** Mejoras Stock

**Labels:** documentation, dependencies

# Cambios recientes en el repositorio

## Resumen de cambios (`git diff origin/main`)

- Eliminación de scripts de automatización y generación de documentación (`scripts/fetch_github_data.py`, `scripts/generate_docs.py`, `scripts/generate_wiki.py`).
- Eliminación de archivos de soporte para Maven Wrapper (`mvnw.cmd`).
- Actualización significativa de `pom.xml`:
  - Versión incrementada a 0.2.0.
  - Migración de Eureka a Consul para service discovery.
  - Actualización de Java a la versión 24.
  - Incorporación de configuración para SonarCloud y Jacoco.
  - Mejoras en la gestión de dependencias y plugins.
- Refactor de configuración Spring (`StockConfiguration.java`, `bootstrap.yml`):
  - Eliminación de anotación `@EnableDiscoveryClient`.
  - Configuración de Consul en lugar de Eureka.
  - Ajustes en propiedades de logging y management.
- Ajuste en los tests para deshabilitar Consul en contexto de pruebas (`StockServiceApplicationTests.java`).

## Commits recientes

- e5093d8 - Daniel Quinteros, 4 weeks ago : Merge pull request #14 from ETEREA-services/13-actualización-de-versión-y-dependencias
- b3bb110 - dqmdz, 4 weeks ago : build(release): release 0.1.0 and update dependencies
- 10d83ff - Daniel Quinteros, 8 weeks ago : Merge pull request #12 from ETEREA-services/11-issue-actualización-de-dependencias-y-mejoras-en-documentación
- 55382f5 - dqmdz, 8 weeks ago : feat(deps): actualización de dependencias y mejoras en documentación
- 7101881 - Daniel Quinteros, 7 months ago : Merge pull request #10 from ETEREA-services/9-update-spring-boot-starter-parent-version-from-340-to-341

## Referencias

- Cambios detectados en comparación con `origin/main`.
- Impacto: migración de service discovery, actualización de dependencias, limpieza de scripts legacy.
- No se detecta milestone explícito en los commits recientes.

---

> Impacto no documentado en los commits. Si se requiere mayor detalle, revisar los mensajes de commit y el historial de cambios.


---

