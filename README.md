# ARS/USD: volatilidad con cambios de régimen

Notebook exploratorio para estudiar volatilidad del tipo de cambio mediante Regime-Switching GARCH, estacionalidad intradiaria y una componente de saltos.

**Archivo principal:** [RS_GARCH_Ars.ipynb](RS_GARCH_Ars.ipynb).

## Ejecución

1. Abrir el notebook en Colab y guardar una copia.
2. Preparar `arsusd2025.parquet` y ajustar la ruta de lectura, actualmente `/content/drive/MyDrive/arsusd2025.parquet`.
3. Revisar el esquema de columnas, la frecuencia, las transformaciones y el número de regímenes antes de ajustar.
4. Ejecutar las celdas en orden y comprobar convergencia, parámetros, residuos y estabilidad del resultado ante inicializaciones alternativas.

El código usa NumPy, pandas, SciPy, statsmodels, arch y visualización con Matplotlib/Seaborn. [requirements.txt](requirements.txt) enumera las dependencias del notebook principal.

## Organización del repositorio

También existen dos notebooks históricos de otras líneas: `ENFR_2018_v1.ipynb` y `r_v2.ipynb`. Se conservan para no romper referencias anteriores. Las versiones organizadas y sus instrucciones están en [MedX-HTA-ENFR_2018](https://github.com/Miguithub/MedX-HTA-ENFR_2018) y [lstm-classifier](https://github.com/Miguithub/lstm-classifier), respectivamente.

## Estado

Implementación de investigación; requiere datos externos y revisión del ajuste. Esta actualización documenta el código existente y no vuelve a estimar el modelo ni establece capacidad predictiva fuera de muestra. Las salidas históricas del notebook corresponden a ejecuciones anteriores.

## Verificación de esta publicación

[Informe estático por archivo](docs/validation.json). Valida estructura y sintaxis; no sustituye la ejecución con datos ni la evaluación de los modelos.
