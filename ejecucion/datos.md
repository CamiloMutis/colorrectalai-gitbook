# Datos

{% hint style="warning" %}
**Estado: Entregado con observación** · Entregable **E01** · Hito 012 · Falta la ficha del dataset (CP-01) y los totales por partición (CP-03) · Responsable: Alejandro Guzmán
{% endhint %}

## Dataset seleccionado

| Campo | Valor |
| --- | --- |
| Dataset | **PolypGen** |
| Fuente | Synapse |
| Licencia | CC BY 4.0 |
| Cita obligatoria | Ali et al. (2023) |
| Tipo de datos | Imágenes de colonoscopia públicas y desidentificadas |

## Reglas de gestión de datos

* Solo imágenes públicas, anonimizadas y desidentificadas; sin historias clínicas ni datos identificables (RNF-015.1).
* Partición **por paciente** cuando la estructura de los datos lo permita: ningún paciente en entrenamiento y prueba a la vez (RF-002.2).
* La ficha del dataset documenta procedencia, licencia, población, modalidad, etiquetas, versión, criterios de inclusión/exclusión y posibles sesgos (RF-001.2).

## Verificación del hito 012

* [ ] Ficha del dataset en el repositorio, revisada por el DP.
* [ ] Conteo de imágenes por partición registrado.
* [ ] QA confirma la citación de Ali et al. (2023).

## Ficha del dataset

*Se publicará cuando esté terminada.*

## Estado al cierre (28/11/2026)

* Dataset en uso: PolypGen (CC BY 4.0), partición por centro: entrenamiento C1–C4, validación C5, prueba C6 (520 imágenes).
* Pendiente para v1.0.0: ficha del dataset y totales de entrenamiento y validación (Alejandro Guzmán).
