# Estudio comparativo de modelos de clasificación para riesgo de crédito

Práctica de la asignatura **Aprendizaje Automático I** (Grado en Ciencia de Datos e Inteligencia Artificial, UPM): comparamos cuatro algoritmos de clasificación supervisada para decidir si conceder crédito a un cliente. Más allá del código, este proyecto documenta **por qué el modelo con la métrica más alta no fue el que elegimos**, y qué criterio usamos para decidirlo.

## 📂 Contenido del repositorio

```
├── notebook/
│   └── credit_risk_classification.ipynb   # Código completo, con explicaciones paso a paso
├── docs/
│   ├── memoria.pdf                        # Informe técnico (introducción, metodología, resultados, conclusiones)
│   └── presentacion.pdf                   # Slides de la presentación del trabajo
├── requirements.txt
└── README.md
```

## 📊 Dataset

[South German Credit](https://archive.ics.uci.edu/dataset/522/south+german+credit) (UCI Machine Learning Repository): 1000 clientes de una entidad financiera alemana, 20 variables predictoras (estado de cuenta, duración e importe del crédito, historial crediticio, ahorros, antigüedad laboral, edad, etc.) y variable objetivo binaria `credit_risk` (≈70% good / 30% bad). Sin valores nulos ni duplicados.

> El CSV no se incluye en el repo; puede descargarse directamente desde el enlace de UCI y colocarse en la misma carpeta que el notebook con el nombre `SouthGermanCredit.csv`.

## 🎯 El objetivo de negocio (antes de tocar ningún modelo)

Antes de entrenar nada, definimos qué tipo de error nos preocupaba más:

- **Falso negativo (FN):** rechazar a un cliente bueno → se pierde una oportunidad de negocio.
- **Falso positivo (FP):** aprobar a un cliente malo → se asume riesgo de impago.

Elegimos seguir una **estrategia de crecimiento**: preferimos aprobar más crédito a buenos clientes, aceptando un nivel de riesgo controlado, en lugar de una estrategia ultra-conservadora que rechace cualquier solicitud dudosa. Esta decisión de negocio, tomada **antes de ver ningún resultado**, es la que marcó todo el criterio de evaluación y selección de modelos que viene después: no buscábamos el modelo con más accuracy en abstracto, sino el que mejor encajara con ese objetivo.

## 🧪 Metodología

- Partición train/test 70/30 estratificada.
- Escalado estándar de variables para los modelos sensibles a la escala (Regresión Logística, KNN, SVM).
- Cuatro familias de modelos, cada una entrenada **con y sin SMOTE**: Regresión Logística, Árbol de Decisión, K-Nearest Neighbors y SVM.
- Ajuste de hiperparámetros con `GridSearchCV` (validación cruzada 10-fold).
- Evaluación sobre el conjunto de test original (nunca sobreescrito por SMOTE) con accuracy, precisión, recall y F1 sobre la clase `good`, además de la matriz de confusión (FP/FN).

## 🏆 Resultados

| Modelo | Balanceo | Accuracy | Precisión (good) | Recall (good) | F1 (good) | FP | FN |
|---|---|---|---|---|---|---|---|
| Regresión Logística | Sin SMOTE | 0.783 | 0.803 | 0.914 | 0.855 | 47 | 18 |
| Regresión Logística | Con SMOTE | 0.730 | 0.856 | 0.738 | 0.793 | 26 | 55 |
| Árbol de Decisión | Sin SMOTE | 0.727 | 0.762 | 0.886 | 0.819 | 58 | 24 |
| Árbol de Decisión | Con SMOTE | 0.690 | 0.800 | 0.743 | 0.770 | 39 | 54 |
| KNN | Sin SMOTE | 0.767 | 0.776 | 0.938 | 0.849 | 57 | 13 |
| KNN | Con SMOTE | 0.713 | 0.798 | 0.790 | 0.794 | 42 | 44 |
| SVM | Sin SMOTE | 0.773 | 0.798 | 0.905 | 0.848 | 48 | 20 |
| **SVM** | **Con SMOTE** | **0.733** | **0.796** | **0.833** | **0.814** | **45** | **35** |

La interpretación del árbol de decisión (sin SMOTE) muestra que las variables más determinantes son `status` (estado de la cuenta corriente), `duration`, `amount`, `credit_history` y `savings`: peor estado de cuenta junto con créditos largos o de importe alto tienden a nodos `bad`, mientras que ahorros altos y estabilidad laboral tienden a nodos `good`.

## 🧠 Por qué no elegimos el modelo con más accuracy

Si miras la tabla de arriba, hay algo que a primera vista parece contradictorio: la **Regresión Logística sin SMOTE tiene la accuracy más alta de las ocho configuraciones (0.783)** — y aun así no es el modelo que elegimos.

La razón es que consigue esa accuracy aprobando casi cualquier solicitud dudosa (47 falsos positivos, el segundo peor dato de toda la tabla), lo cual no encaja con nuestro objetivo real: crecer aprobando buenos clientes sí, pero manteniendo el riesgo bajo control, no aprobando crédito a cualquier precio. Por eso, **antes de comparar ningún resultado**, restringimos la selección final a los modelos entrenados con SMOTE (los únicos que tratan la clase `bad` con el peso que le corresponde) y, dentro de ese grupo, priorizamos el F1 sobre la clase `good` y el número de FP/FN — no la accuracy bruta.

Con ese criterio, el modelo final es la **SVM con SMOTE**: accuracy más baja que la Regresión Logística sin SMOTE, pero mejor equilibrio real entre aprobar buenos clientes (recall 0.833) y controlar el riesgo (45 FP, frente a los 47-58 de las versiones sin balancear).

En resumen: usamos las métricas como herramienta para decidir, pero el criterio de negocio manda sobre el número más alto de la tabla.

## 💡 Qué nos llevamos de este proyecto

- Definir el criterio de éxito de negocio **antes** de mirar resultados evita elegir un modelo porque "queda bien" en la tabla, en vez de porque es el adecuado para el problema.
- La accuracy global puede esconder decisiones de negocio muy distintas: dos modelos con accuracy parecida pueden estar cometiendo errores muy diferentes, y no todos cuestan lo mismo.
- SMOTE no es gratis: mejora el trato a la clase minoritaria, pero cambia el comportamiento del modelo, y ese cambio hay que medirlo con la métrica que de verdad importa (aquí, F1 sobre `good` + FP/FN), no solo con accuracy.
- Un modelo interpretable, como el árbol, aporta valor aunque no sea el más preciso: explica el "por qué" con reglas legibles (estado de cuenta, duración, importe...), algo que en un entorno real de banca puede ser tan importante como la propia predicción.

## 🔧 Próximas mejoras técnicas (tras la corrección del profesor)

Este repositorio recoge la versión **entregada para evaluación continua**. Tras recibir el feedback del profesor, está previsto revisar el trabajo incorporando (entre otras) las mejoras que ya identificamos nosotros mismos como limitaciones en la memoria:

- Optimizar los hiperparámetros en la validación cruzada usando **F1 o balanced accuracy** en lugar de accuracy, ya que el criterio de selección final sí es F1 sobre la clase `good`.
- Integrar SMOTE dentro de un **Pipeline** de `imbalanced-learn`, para que el sobremuestreo se aplique dentro de cada fold de la validación cruzada y no antes (evitando así un optimismo artificial en las métricas de CV).
- Trabajar con **curvas ROC/PR y umbrales de decisión calibrados** en función del coste real de FP frente a FN, en lugar de usar el umbral por defecto de 0.5.

Cuando se incorporen estos cambios, se actualizará este README y se añadirá una segunda versión del notebook.

## ⚙️ Cómo reproducirlo

```bash
pip install -r requirements.txt
jupyter notebook notebook/credit_risk_classification.ipynb
```

## 👥 Autores

- Manuel Arce Losada
- Pedro Álvaro Martínez Gutiérrez

Grado en Ciencia de Datos e Inteligencia Artificial — Universidad Politécnica de Madrid (UPM), curso 2025/2026.
