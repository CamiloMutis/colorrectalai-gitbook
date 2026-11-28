# Matriz de pruebas unitarias

{% hint style="success" %}
**Estado: Terminado** · ID: **C-21** · Entregado: **22 nov 2026** · Responsable: Camilo Mutis
{% endhint %}

**Qué pide la actividad:** cargar la matriz de pruebas unitarias en el formato adjunto por el docente en Moodle.

## Alcance previsto

Pruebas unitarias de los módulos críticos del código, alineadas con los casos de prueba de sistema [CP-01 a CP-16](plan-pruebas.md):

| Módulo | Qué se prueba | Requisitos |
| --- | --- | --- |
| Pipeline de datos | Control de calidad, normalización, redimensionamiento, partición por paciente | RF-002.1, RF-002.2 |
| Modelo | Carga de pesos, formato de la salida (ROI, clase, confianza) | RF-003 |
| Evaluación | Cálculo de métricas (F1, mAP, Dice, IoU, ECE, Brier) | RF-007, RF-008.1, RF-008.2 |
| API | Validación de archivos, respuestas 200/4xx, health check, no persistencia | RF-004, RNF-015.1, RNF-015.2 |

La cobertura de las pruebas automáticas sobre la API y la capa de IA se medirá con **pytest**.

## Matriz

*Se publicará cuando esté diligenciada.*

## Estado al cierre (28/11/2026)

Matriz CPU-001 a CPU-044 en la carpeta [`pruebas/`](https://github.com/colorrectalai/ColorrectalAI-proyect/tree/qa/pruebas). Hoy hay 438 pruebas automatizadas en el CI y una cobertura del 93 % en `api/` e `ia/`.
