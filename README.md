# Ignacio Andrés Osorio Guzmán


# Unit Testing para Ciencia de Datos — Tarea 3

Proyecto mínimo con dos clases de utilidades y sus esqueletos de pruebas.

## Estructura

- `src/metrics_utils.py` — `MetricsUtils`: `rmse`, `mae`, `accuracy`, `confusion_matrix` (NumPy).
- `src/feature_encoder.py` — `FeatureEncoder`: `one_hot`, `label_encode`, `bin_numeric` (pandas).
- `src/mutants/metrics_utils_m1.py` — copia de `MetricsUtils` con **un bug plantado** (no editar).
- `tests/test_metrics_utils.py` — 2 tests de ejemplo + 7 a completar.
- `tests/test_feature_encoder.py` — 2 tests de ejemplo + 7 a completar.

## Instalación

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## Ejecutar las pruebas (siempre desde la raíz del repositorio)

```bash
python -m unittest discover -v          # todos los tests
python -m unittest tests.test_metrics_utils -v   # un archivo
```

Los tests pendientes fallan con `TODO: implementar este test` hasta que los complete.

## Prueba de mutación

```bash
# Windows (PowerShell):  $env:MCD_MUTANT="1"; python -m unittest tests.test_metrics_utils
# macOS/Linux:
MCD_MUTANT=1 python -m unittest tests.test_metrics_utils
```

Con la variable `MCD_MUTANT=1` la suite corre contra la versión con bug.
Una suite correcta hace que **al menos un test falle** en este modo.


## Desarrollo A3 — Prueba de mutación
# La prueba de mutación se ejecutó en PowerShell mediante:

$env:MCD_MUTANT="1"
python -m unittest tests.test_metrics_utils -v

Resultado obtenido: 

- Tests ejecutados: 9. 
- Tests fallidos: 1. 
- Test que detectó el mutante: test_mae_basic_case. 
- Resultado retornado por el mutante: 0.33333333. 
- Resultado esperado: 1.0. 
- Resultado de la suite: FAILED (failures=1).

La suite detectó el bug plantado en src/mutants/metrics_utils_m1.py.

Después de la prueba se eliminó la variable de entorno MCD_MUTANT (Remove-Item Env:MCD_MUTANT), se probó la variable (Test-Path Env:MCD_MUTANT) y se ejecutó nuevamente la suite contra la implementación original (python -m unittest tests.test_metrics_utils -v), obteniendo Ran 9 tests y OK.