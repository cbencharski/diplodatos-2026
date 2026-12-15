# Notas de repaso: Introducción al Aprendizaje Automático

## Conceptos generales

- **Aprendizaje supervisado:** el modelo aprende a partir de ejemplos con la respuesta conocida (la *etiqueta* o *variable objetivo*). Si la respuesta es un número, es **regresión**; si es una categoría, es **clasificación**.
- **Train / test:** se entrena con una parte de los datos y se evalúa con otra que el modelo nunca vio. Así se mide si **generaliza** o si solo memorizó.
- **Subajuste (*underfitting*):** el modelo es demasiado simple. El error es alto tanto en entrenamiento como en evaluación.
- **Sobreajuste (*overfitting*):** el modelo es demasiado complejo y memoriza el entrenamiento. El error de entrenamiento sigue bajando, pero el de evaluación sube.
- **Curva de error vs. complejidad:** es la herramienta para encontrar el punto justo, donde el error de evaluación es mínimo.

## Lab 1: regresión

- **Regresión lineal:** ajusta una recta (o un hiperplano, con varias variables) $y = \beta_0 + \beta_1 x$ minimizando el error cuadrático.
- **Regresión polinomial:** agrega potencias de las variables ($x^2, x^3, \dots$) y después aplica una regresión lineal. Permite curvas, pero con grados altos sobreajusta.
- **Métricas de regresión:**
  - **MSE** (error cuadrático medio): penaliza mucho los errores grandes.
  - **RMSE:** la raíz del MSE, en las mismas unidades que la variable objetivo.
  - **MAPE:** error porcentual promedio, fácil de interpretar.
- **Estandarizar** (media 0, desvío 1) es importante cuando se combinan variables con escalas muy distintas, sobre todo con polinomios y regularización. El *scaler* se ajusta solo con el train (`fit_transform`) y se aplica al test (`transform`).
- **Regularización Ridge:** suma a la función de costo una penalización por pesos grandes, controlada por `alpha`. Con `alpha` muy chico no hace nada; con `alpha` muy grande el modelo queda demasiado simple y subajusta.

## Lab 2: clasificación

- **Clases desbalanceadas:** cuando una clase es mucho más frecuente (83 % pagadores), la **accuracy engaña**. Un modelo que siempre dice "paga" ya tiene 83 % de accuracy sin detectar a ningún moroso.
- **Matriz de confusión:** cuenta verdaderos positivos (VP), falsos positivos (FP), verdaderos negativos (VN) y falsos negativos (FN).
- **Precision** = VP / (VP + FP): de los que el modelo marcó como morosos, ¿cuántos lo eran?
- **Recall** = VP / (VP + FN): de todos los morosos reales, ¿cuántos detectó el modelo?
- **F1:** promedio armónico de precision y recall. Es útil cuando hay que equilibrar las dos.
- **¿Qué error es más caro?** En un banco, un falso negativo (prestarle a alguien que no va a pagar) suele costar más que un falso positivo (rechazar a un buen cliente). Por eso se priorizó el **recall**.
- **Curva ROC y AUC:** ver la sección "Curvas ROC" más abajo.
- **División estratificada** (`stratify=y`): mantiene la misma proporción de clases en train y test.

### Modelos

- **`SGDClassifier`:** modelo lineal (la frontera entre clases es un hiperplano) entrenado con **descenso de gradiente estocástico**. Hiperparámetros clave:
  - `loss`: función de pérdida (`hinge` = SVM lineal, `log_loss` = regresión logística, etc.).
  - `alpha` y `penalty`: fuerza y tipo de regularización (L1 o L2).
  - `learning_rate` y `eta0`: tamaño del paso. Si es muy grande, no converge; si es muy chico, es lento o se estanca.
- **Árbol de decisión:** divide el espacio con reglas del tipo "si `DEBTINC` > 40 entonces…". Captura relaciones no lineales y es fácil de interpretar, pero **sin límites crece hasta memorizar** los datos (por eso dio métricas perfectas en train). Hiperparámetros clave:
  - `max_depth`: profundidad máxima.
  - `min_samples_leaf` y `min_samples_split`: mínimo de muestras por hoja y para dividir un nodo.
  - `criterion`: cómo se mide la calidad de una división (`gini`, `entropy`, `log_loss`).
  - `class_weight='balanced'`: da más peso a la clase minoritaria.

### Búsqueda de hiperparámetros

- **Validación cruzada (k-fold):** divide el train en k partes, entrena con k−1 y valida con la restante, rotando. El promedio es una estimación más confiable que un único split.
- **`GridSearchCV`:** prueba todas las combinaciones de una grilla de hiperparámetros con validación cruzada y se queda con la mejor según la métrica elegida (`scoring`).
- **Estabilidad:** además del puntaje promedio, mirar el **desvío entre folds**. Una configuración con buen promedio pero mucha variación es menos confiable.
- El **test set se usa una sola vez al final**, para evaluar el modelo elegido. No se usa para elegir hiperparámetros.

## Curvas ROC

### El problema que resuelven

Los clasificadores no dicen directamente "moroso" o "pagador": calculan un **puntaje** (por ejemplo, 70 % de probabilidad de no pagar) y lo comparan con un **umbral**, que por defecto es 0,5.

- **Umbral bajo:** marca a muchos como morosos. Detecta a casi todos los que no van a pagar, pero también rechaza a muchos buenos clientes.
- **Umbral alto:** marca a pocos. Casi no rechaza a buenos clientes, pero se le escapan muchos morosos.

La matriz de confusión, la precision y el recall describen el modelo **para un solo umbral**. La curva ROC lo muestra **para todos los umbrales a la vez**.

### Cómo se arma

Para cada umbral posible se calcula un punto con dos tasas:

- **Eje Y, tasa de verdaderos positivos (TPR):** es el **recall**. De todos los morosos reales, ¿qué fracción detectó?
- **Eje X, tasa de falsos positivos (FPR):** de todos los pagadores reales, ¿qué fracción marcó como morosos por error?

La curva va de (0, 0) (umbral altísimo: no marca a nadie) a (1, 1) (umbral bajísimo: marca a todos).

En el Lab 2, con el umbral por defecto:

| Modelo | TPR (recall) | FPR |
|---|---:|---:|
| Árbol ajustado | 46/62 = 0,74 | 78/309 = 0,25 |
| SGD ajustado | 23/62 = 0,37 | 12/309 = 0,04 |

Cada fila es **un punto** sobre la curva de ese modelo.

### Cómo se interpreta

- **La diagonal** de (0, 0) a (1, 1) corresponde a un clasificador **al azar**.
- **Cuanto más se acerca la curva a la esquina superior izquierda, mejor es el modelo**: muchos aciertos con pocos falsos positivos. La esquina (0, 1) sería el clasificador perfecto.
- **AUC (área bajo la curva):** resume la curva en un número. 0,5 es azar y 1 es perfecto. Equivale a la probabilidad de que, si se toma un moroso y un pagador al azar, el modelo le dé un puntaje más alto al moroso.
- En el Lab 2, el árbol tuvo **AUC = 0,80** y el SGD **0,63**: el árbol ordena mucho mejor a los clientes según su riesgo, cualquiera sea el umbral que se elija.

### Para qué se usa

1. **Comparar modelos** sin depender de un umbral.
2. **Elegir el umbral** según el costo de cada error. Por ejemplo: "quiero detectar al menos al 80 % de los morosos" → se busca el punto con TPR = 0,8 y se ve cuántos buenos clientes se rechazarían a cambio (FPR).

**Advertencia:** con clases muy desbalanceadas, la ROC puede verse optimista, porque la FPR se calcula sobre la clase mayoritaria, que es muy grande. En esos casos conviene mirar también la **curva precision-recall**, que se concentra en la clase minoritaria.
