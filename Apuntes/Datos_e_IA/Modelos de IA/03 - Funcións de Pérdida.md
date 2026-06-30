---
tags:
  - ia
  - deep_learning
  - machine_learning
---
A **función de pérdida** (_Loss Function_) é a medida matemática da discrepancia entre a predicción do modelo ($\hat{y}$) e o valor real ($y$). É o valor que o **optimizador** intenta minimizar mediante o axuste de pesos. 
# Regresión
Utilizanse cando o obxetivo é predecir unha cantidade escalar (precios, edad, temperatura).
## Mean Squared Error (MSE)
É o estándar para a maioría dos problemas. Penaliza fortemente os errores grandes. O seu uso ideal é cando os datos están limpios e queremos que o modelo sea moi preciso coas desviacións grandes.
## Mean Absolute Error (MAE)
É máis robusto frente aos valores atípicos (outliers).
# Clasificación
## Binary Cross-Entropy
Utilizase en problemas de clasificación binaria (dúas clases).
- Capa de salida: 1 neurona.
- Activacion: [[02 - Funcións de Activación#Sigmoide (Lógistica)|Sigmoid]]

É importante asegurarse de que sea a usamos a última capa sexa sigmoid, xa que senon o modelo non convergerá correctamente as probabilidades.
## Categorical vs. Sparse Categorical
Ambas miden **Entropía Cruzada**, a diferencia radica no formato das etiquetas.
1. **Categorical CrossEntropy**: as etiqueas están en formato **One-Hot Encoding** (Ej: `[1, 0, 0]`).
2. Sparse Categorical CrossEntropy: As etiquetas son **Enteiros** (Ej: `0`, `1`, `2`). É máis eficiente en memoria.
# Guía rápida de referencia
| Tipo de Problema     | Activación Final | Loss Function                   |
| -------------------- | ---------------- | ------------------------------- |
| Regresión            | linear           | mse ou mae                      |
| Binaria (0/1)        | sigmoid          | binary_crossentropy             |
| Multiclase (One-Hot) | softmax          | categorical_crossentropy        |
| Multiclase (Enteros) | softmax          | sparse_categorical_crossentropy |
