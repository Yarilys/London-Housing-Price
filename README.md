# Precios de viviendas en Londres

Modelo para predecir el precio promedio de las viviendas en los municipios de Londres, con datos de 1999 a 2019.

Lo empecé como proyecto de un curso de Machine Learning y después lo reorganicé.

## Qué hice
- Uní los datos anuales y mensuales y me quedé solo con los municipios de Londres
- Exploré los datos con gráficas y un mapa
- Comparé regresión lineal, árbol de decisión y Random Forest con validación cruzada
- Ajusté el Random Forest con GridSearchCV

## Resultado (set de prueba)
| MAE | RMSE | R2 |
|---|---|---|
| £31,104 | £43,247 | 0.95 |

Ojo: la separación fue al azar, así que estos números son optimistas para predecir años futuros.

## Cómo correrlo
```
pip install -r requirements.txt
jupyter notebook london_housing_prices.ipynb
```
Necesitas tener git instalado (el notebook clona el repo con el mapa).

## Datos
[Housing in London (Kaggle)](https://www.kaggle.com/justinas/housing-in-london), tomados del [repo del curso](https://github.com/a2Proyectos/MachineLearning_Data).
