[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextGeo

**Estado: solo planificación y estructura inicial del repositorio. No se afirma que exista implementación, despliegue, hallazgos de investigación ni contratación. La Universidad de Harran es la primera sede piloto prevista, sujeta a aprobación institucional y ética; se empezará con datos sintéticos y, posteriormente, se invitará voluntariamente a agricultores.**

## Propósito
Información geográfica y análisis espacial compartidos para el campus, las explotaciones agrícolas y futuras aplicaciones urbanas.

## Apartados y alcance
Emplazamientos y parcelas; sistemas de referencia de coordenadas; capas cartográficas; relieve, elevación y pendiente; georreferenciación de imágenes satelitales y de drones; capas de identificación preliminar de peligros; permisos y procedencia.

## Preguntas de debate e investigación
- ¿Con qué precisión permiten los modelos digitales de elevación licenciados, los puntos topográficos y las imágenes caracterizar pendientes y riesgos espaciales?
- ¿Qué transformaciones de coordenadas y metadatos conservan la trazabilidad y evitan una falsa precisión?
- ¿Cómo mantener privados los mapas sensibles de parcelas e infraestructuras y, a la vez, apoyar la investigación con mapas agregados?

## Límites y responsabilidades
Gestiona geometrías espaciales y metadatos de capas, no la propiedad legal ni certificaciones catastrales o técnicas de peligro. NextVision produce características de imágenes y NextGeo las sitúa en el mapa. NextAgro gestiona operaciones agrícolas, NextWater el ámbito hidráulico y NextData el catálogo y los derechos. Capas catastrales externas solo con acceso autorizado.

## Primer hito propuesto
Polígonos sintéticos del campus y de una explotación, con una capa de elevación de ejemplo. Cartografiar activos y geometrías autorizadas, calcular pendientes con resolución de origen y sistema de referencia, señalar capas inciertas y demostrar aislamiento de accesos. Sin extraer datos catastrales reales.

## Evaluación y aceptación propuestas
Validar el 100 % de las geometrías de prueba y las transformaciones de ida y vuelta dentro de la tolerancia; comparar elevación y pendiente con un levantamiento autorizado. Rechazar consultas entre entornos y etiquetar todas las capas con fuente, fecha, resolución y licencia. Medir tiempo de preparación y tasas de error.

## Dependencias de diseño (no integración en tiempo de ejecución)
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextVision](https://github.com/human-centered-computing/nextvision) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextStorage](https://github.com/human-centered-computing/nextstorage) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextConfig](https://github.com/human-centered-computing/nextconfig)

**Usuarios previstos:** [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextWater](https://github.com/human-centered-computing/nextwater) · [NextAgro](https://github.com/human-centered-computing/nextagro)

## Trabajos relacionados y referencias
- Repositorio independiente del producto: [NextGeo](https://github.com/human-centered-computing/nextgeo)
- Análisis canónico: [NGEO-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextGeo/ANALYSIS.md)
- Debate de investigación: [NextAgora / NextGeo](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-geo)
- Especificación del marco: [NextGeo](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextGeo)

Los enlaces canónicos de la rama principal estarán disponibles cuando se revisen y fusionen las solicitudes coordinadas de cambios de documentación.

**Referencias de origen (consultadas el 2026-12-06; candidatas, no versiones aprobadas):**
- [OGC API Features](https://www.ogc.org/standards/ogcapi-features/)
- [PostGIS](https://postgis.net/)
- [TKGM Parsel Sorgu](https://parselsorgu.tkgm.gov.tr/)

Antes de implementar, se deben registrar la persona responsable del mantenimiento y una persona revisora independiente. Preparado con ayuda de IA; las preguntas de investigación y los objetivos de aceptación son propuestas, no resultados.

Licencia de software predeterminada de HCC: AGPL-3.0. Los modelos, conjuntos de datos y recursos importados pueden tener otras licencias y permisos. No se han copiado código ni datos de terceros.
