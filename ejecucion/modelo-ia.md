# Modelo IA

{% hint style="warning" %}
**Estado: Entregado con observación** · **E02** pipeline (DEF-07) y **E03** modelo (entregado) · Responsable: Alejandro Guzmán
{% endhint %}

## Pipeline de inteligencia artificial

```mermaid
flowchart TB
    subgraph P1 [1. Preparación de datos]
        direction LR
        A[Control de calidad<br/>de imágenes] --> B[Desidentificación<br/>si corresponde]
        B --> C[Normalización]
        C --> D[Redimensionamiento]
    end
    subgraph P2 [2. Preparación para el entrenamiento]
        direction LR
        E[Delimitación<br/>de ROI] --> F[Aumento<br/>de datos]
        F --> G[Partición<br/>por paciente]
    end
    subgraph P3 [3. Modelo y evaluación]
        direction LR
        H[Entrenamiento] --> I[Validación]
        I --> J[Prueba]
        J --> K[Explicabilidad y<br/>registro de métricas]
    end
    P1 --> P2 --> P3
```

## Modelo baseline

Modelo de detección/segmentación basado en **YOLO** que produce la región de interés, la clasificación experimental y la confianza. Incluye mapa de explicabilidad (RF-006) y calibración con Brier Score y/o ECE (RF-007).

## Umbrales de evaluación (hito 015)

Se aprueban **antes** del primer entrenamiento evaluado (RNF-021.1). Metas del [Plan de calidad](../planeacion/plan-calidad.md): sensibilidad ≥ 0,80, F1 ≥ 0,75, mAP@0.5 ≥ 0,60, ECE ≤ 0,10, entre otras.

## Reproducibilidad

* Semillas fijas, versiones de dependencias y datos registradas (RNF-018.1).
* Configuración, scripts o notebooks y registro de experimentos versionados.
* Otro integrante debe reproducir el pipeline desde un clonado limpio (hito 016) con una diferencia de mAP@0.5 ≤ 0,02.

## Resultados del entrenamiento

*Se publicarán cuando el modelo esté entrenado.*

## Estado al cierre (28/11/2026)

| Modelo | Release | Resultado |
| --- | --- | --- |
| Baseline YOLO26n de detección | v0.1.0 | Prueba C6 (520 imágenes): mAP@0.5 0,728 · sensibilidad 0,838 · especificidad 0,788 · F1 0,883 · ROC-AUC 0,901 · ECE 0,256 |
| YOLO de segmentación `seg-0.1` (desplegado) | v0.2.0 | SHA-256 verificado en `/api/v1/salud`; p95 0,87 s. Faltan Dice, IoU y ECE (DEF-08) |

Pendientes para v1.0.0: métricas de `seg-0.1` (DEF-08), motivo de cada imagen descartada (DEF-07), cuaderno de `seg-0.1` en el repositorio y reproducción por otro integrante (DEF-12).
