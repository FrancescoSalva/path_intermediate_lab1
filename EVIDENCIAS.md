# Evidencias de mi práctica

## Identificación

Nombre: [FRANCESCO MARCO SALVADORI MORENO]. Fecha: 26/11/2026. Python: 3.12 en entorno virtual `.venv` (Windows, PowerShell).

## Comprobaciones reales

| Comando o escenario | Resultado obtenido | Prueba o archivo |
|---|---|---|
| `pytest -q` antes de implementar | `11 failed, 1 passed` (fallos intencionados por los TODO) | `tests/test_lab.py` |
| Tests de la Tarea 1 | `2 passed` | `test_incident_rejects_negative_amount`, `test_prediction_rejects_invalid_confidence_and_priority` |
| Tests de la Tarea 2 | `2 passed` | `test_csv_repository_loads_synthetic_incidents`, `test_csv_repository_rejects_invalid_urgent` |
| Test de la Tarea 3 | `1 passed` | `test_classifier_tokenizes_and_predicts` |
| Test de la Tarea 4 | `4 passed` | `test_priority_policy` |
| Tests de la Tarea 5 | `2 passed` | `test_service_returns_explained_prediction`, `test_json_writer_exports_valid_json` |
| `python -m frc_incidents.cli --output output/predictions.json` | `Procesadas 3 incidencias sintéticas -> output/predictions.json` | `output/predictions.json` (excluido por `.gitignore`) |
| `pytest -q` con las tareas completadas | `12 passed` | `tests/test_lab.py` |
| `pytest -q` con mis tests añadidos | `20 passed` (12 originales + 8 nuevos) | `tests/test_lab.py` |

Resultado del CLI:

| incident_id | category | confidence | priority |
|---|---|---:|---|
| FRC-101 | card_fraud | 0.9792 | LOW |
| FRC-102 | transfer_risk | 0.9538 | HIGH |
| FRC-103 | kyc_review | 0.9748 | LOW |

## Casos positivos y negativos

- **Positivo:** `FRC-102, Transferencia urgente a beneficiario nuevo, 12500, true` → `transfer_risk`, confianza 0.9538, prioridad `HIGH`, con la explicación "prioridad HIGH porque la incidencia está marcada como urgente".
- **Negativo (importe):** `Incident('FRC-1', 'Descripción suficientemente larga', -1, False)` → `DomainValidationError: amount_eur no puede ser negativo`. El objeto no llega a crearse.
- **Negativo (ID y descripción):** un ID vacío o formado solo por espacios, y una descripción como `"Corta"`, se rechazan con un mensaje que nombra el campo que falla.
- **Negativo (salida):** una confianza de 1.1 o una prioridad `"URGENT"` se rechazan al crear la `Prediction`.
- **Negativo (CSV):** una fila con `urgent=yes` → `ValueError: urgent debe ser true o false`.
- **Límites:** 999,99 → LOW; 1.000 → MEDIUM; 9.999,99 → MEDIUM; 10.000 → HIGH. Los umbrales son inclusivos.

## Decisiones y limitaciones

**Decisión 1: la validación está en el dominio, no en el repositorio.** El repositorio solo convierte tipos (`float`, `_as_bool`) y crea cada `Incident`, que se valida en su `__post_init__`. Así la regla se aplica igual venga el dato del CSV, de un test o de otra fuente, y no hay que repetirla.

**Decisión 2: la política comprueba primero la condición más prioritaria.** `urgent or importe >= 10.000` va primero, con retorno inmediato, después `>= 1.000` y, por último, `LOW`. Esto garantiza que la urgencia prevalece sobre el importe y que cada caso cae en una sola rama.

**Limitación:** el clasificador se entrena con solo 6 ejemplos, y las incidencias de prueba son casi idénticas a ellos. Por eso la confianza sale alta (≈0,95–0,98), pero no indica fiabilidad real: con vocabulario nuevo podría equivocarse con una confianza engañosa. Además, la prioridad no tiene en cuenta la categoría.

## Ayuda consultada y comprensión

Seguí la guía del alumno y usé los tests como contrato. Usé un asistente de IA (Claude) como tutor: me explicó los conceptos (dataclass, `__post_init__`, `csv.DictReader`, inyección de dependencias). Comprobé cada paso ejecutando su test específico, la suite completa y el CLI, y revisé el JSON generado.

**Recorrido de una entrada:** la fila `FRC-102` del CSV la lee `IncidentCsvRepository.load` con `csv.DictReader`. `"12500"` se convierte en `12500.0` y `"true"` en `True`. Se crea un `Incident`, que valida sus reglas. El servicio pide al clasificador la categoría y la confianza (`transfer_risk`, 0.9538) y a `PriorityPolicy` la prioridad (`HIGH`, por urgencia). Con eso construye una `Prediction`, que valida la confianza y la prioridad, con su explicación. `JsonPredictionWriter` la guarda en JSON. Una persona revisa el resultado y decide: el sistema no ejecuta ninguna acción bancaria.

## Autoevaluación

| Criterio (RUBRICA.md) | Puntos | Evidencia |
|---|---:|---|
| Dominio e invariantes | 15 | `domain.py`, tests de rechazo de `Incident` y `Prediction` |
| Lectura CSV | 15 | `repositories.py`, tests del repositorio y del dataset real |
| Integración del clasificador | 10 | `fit`/`predict` usados desde `cli.py` y `service.py` sin modificar `classifier.py` |
| Política de prioridad | 15 | `test_priority_policy` y `test_priority_policy_boundaries` |
| Servicio y explicación | 15 | `test_service_returns_explained_prediction` y el JSON del CLI |
| Exportación y CLI | 10 | `test_json_writer_exports_valid_json`, `test_cli_processes_all_incidents` y la ejecución real |
| Pruebas y casos negativos | 10 | `20 passed`, 8 casos añadidos |
| Comprensión y entrega | 10 | Este documento |
| **Total** | **100** | |