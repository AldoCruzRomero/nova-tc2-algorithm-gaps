# Gap Analysis: Tareas de Algoritmo · tc2 vs. Nova (tc4)

> **Artefactos interactivos desplegados en GitHub Pages:**  
> 🌐 **1. Gap Analysis General:** [https://aldocruzromero.github.io/nova-tc2-algorithm-gaps/](https://aldocruzromero.github.io/nova-tc2-algorithm-gaps/)  
> 🔍 **2. Auditoría de los 9 Pull Requests (ARQ-DIS-003):** [https://aldocruzromero.github.io/nova-tc2-algorithm-gaps/prs.html](https://aldocruzromero.github.io/nova-tc2-algorithm-gaps/prs.html)

---

## 📌 Resumen Ejecutivo

Este repositorio contiene el artefacto web interactivo de **Gap Analysis** que contrasta la realidad operativa y los mecanismos defensivos de **TeamCore 2.0 (tc2)** contra la arquitectura de microservicios propuesta en **Nova (tc4 · ARQ-DIS-003, épica Jira `TCORE-5156`)** para el flujo de tareas de algoritmo.

El objetivo es identificar qué falta construir en Nova para lograr paridad absoluta de punta a punta (desde la ingesta en Datalake hasta la subida en la Capa Semántica y BI, pasando por la app móvil y la sincronización en terreno) antes de apagar tc2.

---

## 🎯 Contenido del Artefacto Web (`index.html`)

El panel interactivo se organiza en 6 secciones principales:

1. **Matriz de Disparidad e Impacto (11 Gaps):**
   * **La Diferencia Técnica:** Qué hace tc2 hoy vs. qué hace Nova As-Is.
   * **El Problema Real en Producción:** Consecuencias en sala (pérdida de respuestas, ausentismo falso en salas blindadas, saturación de tareas en tiendas pequeñas, ruptura de escaladas).
   * **Cómo se Resuelve:** Solución técnica y microservicio responsable.
2. **Disparidad de Nombres (Mobile & Capa Semántica):**
   * Mapeo de las 10 tareas entre Datalake, constantes de tc2 y TaskTypeID de Nova.
   * Análisis de las **5 tareas con cambio de nombre**:
     * `venta0` → `VENTA_0` → `VENTA_CERO`
     * `quiebre` → `INSTOCK` → `QUIEBRE`
     * `inv_des` → `AJUSTE_INVENTARIO` → `DESABASTO`
     * `presencia2` → `PRESENCIA2` → `PRESENCIA_2`
     * `sell_in_presencia` → `SELL_IN` → `SELL_IN_PRESENCIA`
   * Impacto en **Mobile** (ícono cayendo al genérico `Theme.Icons.DefaultV1` y telemetría).
   * Impacto en la **Capa Semántica** (bifurcación de dimensiones, colapso a $0 de medidas filtradas de OSA y venta perdida) y su solución mediante dimensiones canónicas duales.
3. **Traza de Flujo (Transversal vs. Exclusiva de Algoritmo):**
   * Identificación precisa de qué capacidades son del pipeline matemático de ML y cuáles aplican transversalmente a todas las tareas.
4. **Mapeo a Tickets Jira (`TCORE-5156`):**
   * **4 Tickets Existentes a Modificar:** `TCORE-9394`, `TCORE-9395`, `TCORE-9398` y `TCORE-9385`.
   * **6 Nuevos Tickets a Crear:** `TCORE-NEW-01` a `TCORE-NEW-06`.
5. **Los 10 Borradores Técnicos de Ingeniería:**
   * Especificaciones técnicas completas con microservicios, contratos gRPC/NATS y criterios de aceptación en formato **Gherkin (Given-When-Then)**.
6. **Checklist Go/No-Go:**
   * Criterios no negociables de certificación antes de pasar cualquier cliente a modo `ACTIVE`.

---

## 🛠️ Stack y Microservicios de Nova Involucrados

* **`tc4-execution-algorithm-service`** (Go 1.24): Ingesta GCS, evaluación de `ApplyPolicy`, chunking gRPC de catálogo, exclusión de tiendas visitadas.
* **`tc4-execution-task-service`** (Python / FastAPI): Agrupación por local × categoría × tipo con `items[]`, lotes sellados atómicos (`OpenBatch` → `SealBatch`).
* **`tc4-execution-configuration-service`** (Go): Formulario de sistema por producto (`TCORE-9397`), alias de alertas en plantillas (`TCORE-9396`).
* **`tc4-runtime`** (Go / Temporal SDK): `DailyDeliveryWorkflow` programado a las 03:00 en timezone IANA local.
* **`tc4-actions`** (Go 1.24): Reconciliación de check-in offline (`checkInOutData`), auto-reparación de coordenadas (`fix_georeferencia`).
* **`tc4-mobile-adapter`** (Node.js 22): Empaquetado Avro y orden por recorrido físico de muebles de tienda.
* **`tc-mobile`** (React Native / Realm): Ejecución offline en sala y saneamiento de formularios (`validateTasksAnswers.ts`).
* **Capa Semántica & BigQuery:** Normalización con dimensión canónica dual (`canonical_task_type`).

---

## 🚀 Despliegue

```bash
# Ver localmente en navegador:
open index.html
```
