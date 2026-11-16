# Proceso de trabajo

El repositorio conserva documentación de una landing inicial y propuestas posteriores para una experiencia editorial con páginas de programas. El código actual combina ambas superficies: presentación comercial y descubrimiento de contenido.

Las decisiones verificables en la implementación y sus documentos son:

- **Separar contenido de presentación:** los servicios, la información de la home y el registro de programas viven en módulos de dominio; las secciones se componen desde las páginas.
- **Compartir estructura sin perder identidad:** las páginas de programa usan una plantilla común y contenido específico de cada programa.
- **Mantener los proveedores del lado del servidor:** el navegador solicita un slug conocido; no decide qué identificador de playlist consultar.
- **Explicitar fallos y disponibilidad:** el contrato diferencia contenido disponible, contenido cacheado y errores, en lugar de ocultar problemas con episodios ajenos.
- **Conservar evidencia de trabajo:** propuestas, decisiones, tareas y reportes permiten reconstruir iteraciones. Los reportes históricos describen el candidato evaluado en su momento, no certifican el despliegue actual.

Para profundizar: diseño de la experiencia editorial (referencia de trabajo local: `openspec/changes/acrox-tv-editorial-release/design.md`) y alcance de esa evolución (referencia de trabajo local: `openspec/changes/acrox-tv-editorial-release/proposal.md`).

---

[Inicio](https://github.com/MaxiPerlo15/acrox-tv/wiki) · [Siguiente: Arquitectura y decisiones técnicas](https://github.com/MaxiPerlo15/acrox-tv/wiki/Arquitectura-y-decisiones-tecnicas)
