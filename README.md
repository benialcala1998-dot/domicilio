# La Consulta a domicilio

## Descripción

Proyecto de análisis de datos de los pedidos a domicilio del bar La Consulta entre el 1 de septiembre y el 15 de noviembre de 2026.

El objetivo es analizar el rendimiento de las plataformas de reparto, la demanda por barrios y los tiempos de entrega para facilitar la toma de decisiones comerciales y operativas.

## Tecnologías

- Python
- Pandas
- Streamlit
- MySQL
- TiDB Cloud
- Jupyter Notebook
- Git y GitHub

## Preparación y limpieza de datos

- Conversión de variables numéricas.
- Unificación de formatos de fecha y hora.
- Normalización de estados y barrios.
- Eliminación de pedidos duplicados.
- Tratamiento de valores ausentes.
- Incorporación de variables temporales y meteorológicas.
- Separación de pedidos entregados y cancelados.

## Principales resultados

- 1.303 pedidos analizados.
- 20.789,18 € de importe neto acumulado.
- Rayo concentra el mayor volumen, con 607 pedidos.
- Mordisco registra 400 pedidos.
- Teléfono registra 296 pedidos y obtiene el mayor neto medio: 17,73 €.
- Chamberí es el barrio con mayor demanda: 548 pedidos.

## Aplicación interactiva

La aplicación desarrollada con Streamlit permite:

- Filtrar pedidos por plataforma y barrio.
- Consultar indicadores de rendimiento.
- Visualizar la evolución semanal de los pedidos.
- Comparar el importe neto medio por plataforma.
- Identificar los 10 platos más vendidos, excluyendo bebidas.
- Consultar tiempos medios históricos de entrega según barrio y lluvia.

![Captura de la aplicación](app_captura.png)

## Recomendaciones de negocio

- Mantener Rayo como principal canal por su volumen de pedidos.
- Potenciar el canal telefónico por su mayor importe neto medio.
- Evaluar el refuerzo de las operaciones de reparto en Chamberí.

## Estructura del proyecto

- `app.py`: aplicación interactiva.
- `domicilio.ipynb`: notebook de análisis.
- `pedidos_limpios.csv`: conjunto de pedidos procesados.
- `platos.csv`: datos de productos.
- `requirements.txt`: dependencias.
- `app_captura.png`: captura de la aplicación.
- `README.md`: documentación.

## Instalación y ejecución

```bash
git clone https://github.com/benialcala1998-dot/domicilio.git
cd domicilio
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

## Autor

Benito Peña Alcalá

Analista de Datos e Inteligencia Artificial en formación.

- [LinkedIn](https://www.linkedin.com/in/beni-peña-0271ab438/)
- [GitHub](https://github.com/benialcala1998-dot)
- [CV online](https://benialcala1998-dot.github.io/CV-online/)