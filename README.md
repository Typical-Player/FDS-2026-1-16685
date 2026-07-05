# FDS-2026-1-16685

## Integrantes del grupo

| Codigo | Nombre |
|---|---|
| U202419535 | Cristofer Moises Apaza Chapa |
| U202412916 | Cristian Jean Pool Coaguila Fuentes |
| U202412941 | Juan Diego Bismarck Aquino |

## Objetivo del proyecto

Una consultora internacional con sede en Lima requiere conocer las tendencias de los videos
de YouTube en siete países, a solicitud de un cliente de marketing digital. Este repositorio
desarrolla la parte del análisis correspondiente a México, aplicando la metodología
CRISP-DM para:

- Crear conocimiento y valor de negocio a partir de los datos de videos en tendencia
- Evaluar la factibilidad de predecir el número de vistas de un video a partir de sus demás
  métricas de interacción (likes, dislikes, comentarios), categoría y antigüedad, mediante un
  modelo de regresión lineal

## Descripción del conjunto de datos

El conjunto de datos usado es **Trending YouTube Video Statistics**, un registro diario de los
videos en tendencia de YouTube, obtenido originalmente de
[Kaggle](https://www.kaggle.com/datasets/datasnaek/youtube-new) y adaptado por el curso para
este proyecto

- Archivos: `MXvideos_cc50_202101.csv`, `MX_category_id.json`
- Periodo cubierto: noviembre 2017 – junio 2018
- Columnas principales: `video_id`, `trending_date`, `title`, `channel_title`,
  `category_id`, `publish_time`, `views`, `likes`, `dislikes`, `comment_count`, `comments_disabled`, `ratings_disabled`, `video_error_or_removed`

Durante la fase de Preparación de los Datos se identificaron y corrigieron varios
problemas de calidad: ~3,592 filas incompletas/corruptas, 516 filas con `video_id="#NAME?"`, y
662 registros con fecha de tendencia previa a la fecha de publicación. El detalle de la
limpieza está documentado en el notebook

## Conclusiones
- Videos de la categoria de entretenimiendo suelen tener mas probabilidades de estar en tendencias.
- Videos en la categoria de musica tienen una gran cantidad de likes, sin embargo, videos en la categoria de viajes tienen un mejor promedio de likes/dislikes
- El periodo procesado muestra una tendencia decreciente en cuando al volumen de videos en tendencia por mes.
- Videos en la categoria de musica suelen tener una cantidad de vistas elevada en comparacion al resto de categorias

## Licencia de uso

MIT
