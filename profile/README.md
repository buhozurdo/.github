# Búho Zurdo

Herramientas Python para datos confiables: diffs de JSON Schema con sugerencia semver y masking/redacción de PII listo para producción.

- 🐍 Stack: Python
- 📍 Puerto Vallarta, MX
- 🐶 Mascota oficial: Chucho

## Proyectos

- [jsonschema-changelog](https://github.com/buhozurdo/jsonschema-changelog)
  - Genera changelogs legibles y sugiere bump semver (major/minor/patch) desde el diff entre dos JSON Schema. Salida en Markdown y JSON, ideal para CI/CD.

- [jsonmask](https://github.com/buhozurdo/jsonmask)
  - Enmascarado/redacción de datos sensibles en dicts/JSON/logs. Reglas por path/regex/entropía, integración con logging, CLI y presets para PII.

- [fhir-lite](https://github.com/buhozurdo/fhir-lite)
  - Biblioteca de Python ultraligera y sin dependencias, diseñada para analizar, modificar, validar y convertir recursos médicos bajo el estándar **HL7 FHIR (Fast Healthcare Interoperability Resources)**.

## Misión

Construir utilidades pequeñas, bien probadas y documentadas que faciliten:
- Gobernanza de contratos de datos (schemas) y versionado responsable.
- Observabilidad y seguridad de información (PII) en pipelines y aplicaciones.

## Roadmap breve

- jsonschema-changelog: soporte para `oneOf/anyOf/allOf`, `$ref`, y reglas de compatibilidad más ricas.
- jsonmask: presets ampliados, integración con `structlog/Loguru` y JSONPath completo.

## Cómo contribuir

- Issues y PRs bienvenidos. Favor de incluir casos de prueba y seguir estándares (black, isort, flake8, pytest).
- Seguridad: reporta vulnerabilidades por canales privados (ver SECURITY.md en cada repo).

## Contacto

- Maintainer: [Rael](https://github.com/raelcorrales)
- Organización: [@buhozurdo](https://github.com/buhozurdo)

> “Código sobrio, útil y confiable — como un buen café.”
