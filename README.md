# Análisis ConnectaTel

Análisis exploratorio del comportamiento de los clientes de **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica, con información registrada hasta el año 2024.

## Objetivo del proyecto

Explorar, limpiar y analizar los datos de clientes y su uso real de los servicios para:

- Construir un **perfil estadístico** de los clientes.
- Detectar **comportamientos atípicos** (outliers).
- Crear **segmentos de clientes** por nivel de uso y por edad.
- Proponer **estrategias de retención** y **mejoras en los planes** ofrecidos.

## Datasets utilizados

| Archivo | Descripción | Filas |
|---|---|---|
| `plans.csv` | Planes actuales: precio mensual, minutos, mensajes y GB incluidos, y costo por extra | 2 |
| `users_latam.csv` | Clientes: `user_id`, nombre, `age`, `city`, `reg_date`, `plan`, `churn_date` | 4,000 |
| `usage.csv` | Detalle de uso: `id`, `user_id`, `type` (llamada o mensaje), `date`, `duration`, `length` | 40,000 |

## Etapas del análisis

1. **Carga y exploración:** lectura de los tres datasets, revisión de forma, columnas y tipos de datos.
2. **Calidad de datos:** detección de nulos, valores inválidos (sentinels) y fechas fuera de rango.
3. **Limpieza:**
   - `age`: el valor -999 se reemplazó por la mediana.
   - `city`: el valor "?" se convirtió en nulo.
   - `reg_date`: las fechas de 2026 (imposibles) se marcaron como nulas.
   - `usage`: se detectó que los nulos en `duration` y `length` dependen del tipo de registro (MAR) y se dejaron como nulos. Los valores centinela ocultos (mensajes con `duration = 120` y llamadas con `length = 1490`) se convirtieron en nulos.
4. **Resumen de uso por usuario:** agregación de mensajes, llamadas y minutos por cliente y unión con la tabla de usuarios.
5. **Visualización y outliers:** histogramas por plan, boxplots y método IQR.
6. **Segmentación:** grupos por nivel de uso (Bajo, Medio, Alto) y por edad (Joven, Adulto, Adulto Mayor).
7. **Insights ejecutivos:** conclusiones y recomendaciones para el negocio.

## Principales hallazgos

- El **uso real es muy bajo** frente a lo que incluyen los planes: ningún usuario se acerca a los límites de mensajes o minutos.
- Los planes **Básico (65%)** y **Premium (35%)** tienen un comportamiento de uso casi idéntico.
- Segmentos por uso: **74% Uso medio**, **19.5% Bajo uso** y **7% Alto uso**.
- La **edad no cambia** el patrón de uso entre grupos.
- El segmento de **Alto uso** muestra un churn algo mayor (14.0% frente a ~11.5%), aunque es un grupo pequeño y conviene vigilarlo.
- Los outliers son uso intenso pero legítimo, por lo que se conservaron.

## Cómo ejecutar el notebook

### Opción A: Google Colab (recomendada)

1. Abre [Google Colab](https://colab.research.google.com).
2. Ve a **Archivo → Subir cuaderno** y selecciona `S7 Version-Estudiante-Project-ConnectaTel.ipynb` (o abre el notebook directamente desde este repositorio con **Archivo → Abrir cuaderno → GitHub**).
3. Sube los tres archivos CSV al panel de archivos de la izquierda.
4. En la celda de carga de datos, cambia las rutas para que apunten a los archivos subidos:

```python
plans = pd.read_csv('plans.csv')
users = pd.read_csv('users_latam.csv')
usage = pd.read_csv('usage.csv')
```

5. Ejecuta todas las celdas con **Entorno de ejecución → Ejecutar todo**.

### Opción B: entorno local (Jupyter)

1. Clona el repositorio y coloca los CSV en la carpeta indicada en el notebook (por defecto `/datasets/`).
2. Instala las dependencias: `pip install pandas numpy seaborn matplotlib jupyter`
3. Abre el notebook con `jupyter notebook` y ejecuta todas las celdas.

## Guía rápida de reproducción

1. Cargar los tres datasets.
2. Revisar nulos, sentinels y fechas imposibles.
3. Aplicar las reglas de limpieza (sección 3 del notebook).
4. Construir `user_profile` con las métricas de uso por usuario.
5. Generar las gráficas y calcular los límites IQR.
6. Crear los segmentos `grupo_uso` y `grupo_edad`.

## Tecnologías

Python · pandas · NumPy · seaborn · matplotlib · Google Colab
