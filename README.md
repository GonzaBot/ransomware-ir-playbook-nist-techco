# Plan de Respuesta a Incidente de Ransomware — Caso TechCo

Plan de respuesta a incidente de ransomware desarrollado sobre el marco de ciberseguridad del NIST (Identificación, Protección, Detección, Respuesta y Recuperación), como entregable de la especialización Blue Team / Cybersecurity de 4Geeks Academy.

## Contenido del repositorio

- `Plan_Respuesta_Ransomware_TechCo.docx` — documento completo, listo para entrega e impresión.

## Contexto del ejercicio

El ejercicio parte de un caso de estudio provisto por la consigna: TechCo, una empresa de servicios en la nube, sufre un ataque de ransomware iniciado por un correo de phishing con un adjunto malicioso disfrazado de factura. El malware se propaga al servidor de archivos, a la base de datos de clientes y a los backups internos —no segmentados de la red de producción—, y los atacantes exigen 50 BTC (más de USD 1.000.000) con un plazo de 72 horas.

La consigna exige estructurar el análisis según las cinco funciones del NIST Cybersecurity Framework. El desarrollo de cada función toma como referencia metodológica los playbooks de respuesta a incidentes del [Scottish Government Cyber Incident Response Toolkit](https://www.gov.scot/publications/cyber-resilience-incident-management/), adaptando sus criterios de roles, contención y comunicación al formato exigido por el marco NIST.

## Estructura del documento

1. Introducción y objetivo
2. Descripción del incidente
3. Identificación (activos críticos, activos afectados, vulnerabilidades)
4. Protección (segmentación, backups, correo/concientización, parches, control de acceso, endpoints, políticas)
5. Detección (SIEM, EDR/XDR, IDS de red, IOCs, protocolo de alerta temprana)
6. Respuesta (activación y severidad, roles, contención, erradicación, evidencia, comunicación interna/externa, marco legal, decisión sobre el rescate)
7. Recuperación (validación de backups, priorización, reconstrucción vs. restauración, continuidad de negocio, monitoreo posterior, rotación de credenciales)
8. Mejora continua (revisión posterior, métricas, actualización del plan, simulacros)
9. Anexos (contactos de emergencia, checklist de contención, árbol de decisión sobre el rescate, plantilla de bitácora)

## Referencias técnicas y normativas

- **NIST Cybersecurity Framework** — estructura general del documento.
- **Scottish Government Cyber Incident Response Toolkit** — referencia de profundidad y organización de playbooks por tipo de amenaza.
- **Ley N.º 18.331** (Uruguay) y **Decreto N.º 64/020** — marco de notificación de vulneraciones de seguridad ante la URCDP (plazo de 72 horas), citado en la sección 6.8 como ejemplo de obligación regulatoria aplicable a una empresa que administra datos personales.
- **Wazuh** y **Suricata** — mencionados en la sección de Detección como ejemplos de stack de monitoreo (SIEM / IDS de red).

## Autor

**Gonzalo** — Tecnólogo en Análisis y Desarrollo de Sistemas (UTEC) · Blue Team / SOC Specialization (4Geeks Academy)

- GitHub: [github.com/GonzaBot](https://github.com/GonzaBot)
- LinkedIn: [linkedin.com/in/gonzardem](https://linkedin.com/in/gonzardem)
