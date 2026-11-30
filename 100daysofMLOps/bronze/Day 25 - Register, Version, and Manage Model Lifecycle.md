```
The xFusionCorp Industries ML platform team requires the promotion of two trained candidates using the **MLflow Model Registry**. This will enable the operations team to monitor which model version is currently serving production traffic effectively. Both runs are already available in the `fraud-detection` experiment. Your task is to register both runs as versions of a new `fraud-detector` model, provide a model-level description, and assign the aliases `challenger` and `champion`, utilizing the MLflow UI.

  

1. The MLflow tracking server is already running on port `5000` and two runs are pre-populated in the `fraud-detection` experiment: a `baseline` run (`n_estimators=100`, `max_depth=5`, `f1_score=0.80`) and an `improved` run (`n_estimators=200`, `max_depth=10`, `f1_score=0.89`). Both runs can be opened via the **MLflow UI** button → `fraud-detection` experiment.
    
2. Using the MLflow UI, reach the end state below. The order (baseline first, improved second) matters because MLflow assigns version numbers sequentially within a registered model.
    
    - A registered model named **`fraud-detector`** exists in the Model Registry.
    - The registered model carries a non-empty description that references the word `fraud` (any phrasing; for example `Fraud detection model for xFusionCorp transactions`).
    - **Version 1** of `fraud-detector` is the baseline run and carries the alias **`challenger`**.
    - **Version 2** of `fraud-detector` is the improved run and carries the alias **`champion`**.

> The result can be confirmed by opening **Model registry** → **fraud-detector** in the MLflow UI. Two versions are listed, the description is shown at the top of the model page, and the alias column (or the Aliases field on each version) indicates `challenger` on v1 and `champion` on v2.
```
# Ingresar a MLflow UI
Lo que vamos hacer sera ingresar y ver que exista el experimento **fraud-detection**, para ello damos click en el boton en la parte superior derecha **MLflow UI**, seleccionamos **fraud-detection** en la parte inferior.
# Version 1
En la parte izquierda seleccionamos **Training runs** luego damos click en **baseline**, nos vamos hacia la parte inferior y damos click en la seccion de **Logged Models** en _model_, depues damos click en **Register model** se nos va abrir una ventana, abrimos el combo box y seleccionamos **Create New Model** y le damos el nombre de _**`fraud-detector`**_ finalmente damos clic en **Register**.
# Version 2
Vamos a volver a **Training runs** luego damos click en **improved**, nos vamos hacia la parte inferior y damos click en la seccion de **Logged Models** en _model_, depues damos clic en **Register model** y se nos va abrir una ventana, abrimos el combo box y seleccionamos _**`fraud-detector`**_, finalmente damos click en **Register**.
# Agregar descripcion
Nos cambiamos del modo **GenAi** a **Model training**, esto lo hacemos dirigiendonos en la parte superior izquierda y realizamos el cambio, luego seleccionamos **Model Registry** y seleccionamos _fraud-detector_ en **Description** damos click en **Edit** y colocamos: Fraud detection model for xFusionCorp transactions, para finalizar damos click en **Save**.
### Alias
En esta misma ventana vamos a ver las versiones y vamos a agregarles alias, en la fila de cada version en la columna **Aliases** damos click en **Add** en la version 2 le asignamos **champion** y en la version 1 le asignamos **challenger** y finalmente click en **Save aliases**.
# Verificacion
```python
python3 -c "
from mlflow import MlflowClient
c = MlflowClient('http://localhost:5000')
m = c.get_registered_model('fraud-detector')
print('description:', m.description)
for alias in ('challenger', 'champion'):
    v = c.get_model_version_by_alias('fraud-detector', alias)
    print(f'{alias} -> version {v.version}')
"
```

```text
description: Fraud detection model for xFusionCorp transactions
challenger -> version 1
champion -> version 2
```