# Integración

{% hint style="success" %}
**Estado: Terminado** · **E04** API en producción · Sistema integrado en Railway (v0.2.2) · Responsable: Alejandro Guzmán
{% endhint %}

## Arquitectura de alto nivel

| Componente | Responsabilidad |
| --- | --- |
| **Modelo baseline YOLO** | Detecta/segmenta la región de interés y produce clase y confianza. |
| **API de inferencia** | Recibe una imagen (JPEG/PNG ≤ 10 MB), ejecuta la inferencia y devuelve en JSON la ROI, la clasificación experimental, la confianza y la versión del modelo. No guarda imágenes. |
| **Interfaz web** | Carga la imagen y muestra ROI, clasificación y confianza, con el aviso de uso experimental en todas las vistas. |

```mermaid
flowchart LR
    U[Usuario] --> W[Interfaz web]
    W -- imagen --> A[API de inferencia]
    A --> M[Modelo YOLO]
    M --> A
    A -- JSON: ROI, clase, confianza --> W
```

## Verificación

**API (hito 018):**

* [ ] Latencia p95 ≤ 5 s (RNF-013.1)
* [ ] Al menos 5 usuarios concurrentes sin superar ese umbral (RNF-013.2)
* [ ] Archivos inválidos rechazados con 4xx (RNF-015.2)
* [ ] Sin almacenamiento persistente de imágenes (RNF-015.1)
* [ ] Health check en OK

**Sistema integrado (hito 020):**

* [ ] Prueba de extremo a extremo exitosa ejecutada por QA
* [ ] Levantamiento con Docker siguiendo solo el README

## Estado al cierre (28/11/2026)

* API (FastAPI + ONNX Runtime) y frontend (Vue 3) en producción: [https://colorrectalai-production.up.railway.app](https://colorrectalai-production.up.railway.app).
* CP-05, CP-06, CP-10, CP-12 y CP-13 aprobadas; p95 0,87 s; disponibilidad 100 %; no se guardan imágenes.
* Abierto: DEF-16, p95 de 3,07 s con 5 usuarios simultáneos (tolerancia 3 s).
