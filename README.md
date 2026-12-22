# Radiografía del cine en 2023: análisis estadístico con datos de IMDb

Análisis estadístico en **R** sobre una muestra aleatoria de 500 títulos estrenados en 2023, tomada de la base pública de IMDb. Sigue el ciclo de investigación **PPDAC** (problema, plan, datos, análisis y conclusión) y combina estadística descriptiva con estimación por intervalos de confianza.

> Trabajo práctico de **Probabilidad y Estadística**, Tecnicatura Universitaria en Inteligencia Artificial (FCEIA, UNR), 2026.
> Trabajo grupal: Juan Manuel Ayala, Guadalupe De Lorenzi, Manuel Ibarbia y Federico Winter.

## Hallazgos principales

- La duración de los títulos es muy asimétrica: media de 49,4 minutos, mediana de 31,5 y coeficiente de variación del 138 %. Casi la mitad de la muestra son cortometrajes.
- Drama es el género principal más frecuente (21 % de los títulos).
- Los intervalos de confianza del 95 % para la cantidad media de géneros por título **no se superponen** entre cortometrajes y largometrajes: los cortometrajes se etiquetan con más géneros en promedio.

![Intervalos de confianza por categoría de duración](docs/ic_generos.png)

![Distribución de la duración](docs/histograma_duracion.png)

## Variables analizadas

| Variable | Tipo |
|---|---|
| Género principal | Cualitativa nominal |
| Categoría de duración (corto, medio, largo) | Cualitativa ordinal |
| Duración en minutos | Cuantitativa continua |
| Cantidad de géneros | Cuantitativa discreta |

## Tecnologías

R · tidyverse (dplyr, ggplot2, readr)

## Cómo reproducirlo

1. Descargá `title.basics.tsv.gz` de [IMDb Non-Commercial Datasets](https://developer.imdb.com/non-commercial-datasets/), descomprimilo y dejá `title.basics.tsv` junto a `script_TP.R`. No se incluye en el repositorio porque pesa alrededor de 1 GB.
2. Instalá las dependencias: `install.packages("tidyverse")`.
3. Ejecutá `script_TP.R`. La semilla está fijada (`set.seed(2026)`), así que la muestra siempre es la misma.

El informe completo está en `Informe Trabajo Estadística.pdf`.

## Mi aporte

✏️ **[COMPLETAR: qué partes hiciste vos.]**
