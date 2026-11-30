# Estimación del Perfil de Atletas Olímpicos mediante Muestreo Bietápico con PPS

*[Read in English](README.md)*

Diseño muestral complejo y evaluación de estimadores aplicado a $M = 10.956$ deportistas únicos distribuidos en $N = 203$ delegaciones nacionales de los Juegos Olímpicos de Río 2016 (depurado mediante Excel Power Query).

**Autores:** Esteban Matías Cancino, Lorenzo Alliot, Sergio Eduardo Álvarez, Federico Alejandro Acevedo Haedo, María Baigorria

## Diseño y Resultados Empíricos
* **Muestreo Bietápico Autoponderado (PPS):** Selección de $n = 10$ delegaciones con probabilidad proporcional al tamaño y $m = 10$ atletas por delegación ($100$ casos totales, peso de expansión constante $w = 109,56$), estimando una proporción femenina del $41,0\%$ ($\text{IC } 95\%: [30,3\%, 51,7\%]$ frente al parámetro real poblacional de $45,1\%$).
* **Efecto de Diseño ($deff$) y Tamaño Muestral:** Demostración empírica de la ineficiencia del muestreo de conglomerados con igual probabilidad ante asimetría extrema ($\pm 60,9\%$ de margen de error) frente a PPS ($deff = 1,24$, $n_{\text{efectivo}} = 81$), calculando los requerimientos para un margen de $\pm 5\%$ ($411$ atletas en $82$ sorteos).
* **Estimación por Regresión con Variable Auxiliar:** Uso de la estatura media poblacional ($\bar{Y} = 176,69\text{ cm}$) para estimar el peso corporal medio en $73,86\text{ kg}$ ($\text{IC } 95\%: [69,84; 77,88]\text{ kg}$, valor real: $71,92\text{ kg}$), logrando una reducción del **36,4%** en la varianza respecto de la media simple.

## Contenido del Repositorio
* `report/Muestreo_Bietapico_PPS_Olimpicos.pdf` — Informe Técnico Completo y Anexos (Español).
* `report/Olympic_PPS_Sampling_Report_EN.pdf` — Informe Técnico Completo (Inglés).
* `README.md` — Documentación del proyecto en inglés.
