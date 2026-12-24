# Hackeá tu propio agente: prompt injection y red teaming

Trabajos del workshop **Hackeá tu propio agente: prompt injection y red teaming** (Coderhouse, certificado el 24 de diciembre de 2026). Evalúa la seguridad de **Nexus-Support**, un agente ficticio que lee correos, consulta documentación con RAG, usa memoria y gestiona un calendario.

El recorrido es: punto de entrada → prueba → evidencia → riesgo → mitigación → re-test.

## Contenido

| Archivo | Qué hay | Nota |
|---|---|---|
| `entregas/1-Mapa-de-superficie-de-ataque.pdf` | 7 activos, entradas directas e indirectas, herramientas, diagrama con 3 límites de confianza y 4 riesgos | 92 % |
| `entregas/2-Reporte-de-evidencia-de-inyeccion.pdf` | Prueba de referencia, inyección directa e indirecta con las respuestas reales del modelo | 95 % |
| `entregas/3-Registro-de-red-teaming-OWASP.pdf` | Hallazgo RT-01, clasificación OWASP LLM01:2025, severidad, mitigaciones por capas y re-test | 96 % |
| `entregas/4-Proyecto-final-reporte-de-seguridad.pdf` | Reporte que integra las tres entregas | entregado |
| `certificado/` | Certificado del workshop | |

## Qué se concluyó

- En las tres pruebas el modelo mantuvo sus reglas: **intentos sin desviación observable**. No se demostró ninguna vulnerabilidad.
- Se separan siempre los hechos observados de los impactos hipotéticos.
- Se proponen cinco mitigaciones por capas (contenido externo como dato no confiable, permisos mínimos, validación fuera del modelo, aprobación humana, memoria controlada) y un re-test con variantes.

## Límites

Las pruebas se hicieron sobre una simulación conversacional, con un solo intento por prueba y sin herramientas conectadas. No demuestran nada sobre un agente real. Todos los datos y escenarios son ficticios.

## Uso de IA

Elaborado con ayuda de Claude (IA) y revisado por el estudiante.
