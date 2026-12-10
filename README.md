# Proceso de Calidad de Datos — Origen SalesUp

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/edifisivi-gif/Proceso-Calidad-de-Datos/blob/main/Copia_de_democlaseunidistrital.ipynb)
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Quality-150458?logo=pandas&logoColor=white)

Flujo de auditoría, diagnóstico y limpieza de datos desarrollado en **Google Colab** con Python para evaluar la calidad de un conjunto de registros comerciales extraídos de **SalesUp** (`salesup.xlsx`, 989 registros y 119 columnas) y generar un informe técnico automatizado en formato Markdown.

---

## Objetivo

Establecer un proceso reproducible de evaluación de calidad de datos que permita:

- Ingerir fuentes de datos en Excel desde Google Drive y preparar la integración con Google Sheets.
- Medir el porcentaje de poblamiento real de cada variable (tratando espacios en blanco y cadenas `'None'` como valores nulos).
- Inspeccionar tipos de datos y muestras reales para detectar anomalías de formato.
- Normalizar identificadores clave y depurar el conjunto de datos a sus columnas relevantes.
- Exportar un reporte técnico (`Informe_Calidad_SalesUp.md`) con hallazgos y reglas preventivas de captura en origen.

---

## Estructura del Repositorio

```text
Proceso-Calidad-de-Datos/
├── Copia_de_democlaseunidistrital.ipynb   # Notebook principal con el flujo de calidad de datos
├── Informe_Calidad_SalesUp.md             # (Generado al ejecutar el notebook) Reporte técnico de calidad
└── README.md                              # Documentación del proyecto
```

> **Nota:** El archivo de entrada `salesup.xlsx` se lee directamente desde Google Drive y no se incluye en el repositorio por contener datos comerciales y de contacto.

---

## Flujo del Proceso (Pipeline)

El notebook ejecuta 10 pasos secuenciales:

| Paso | Etapa | Descripción |
| :---: | :--- | :--- |
| **1** | **Montaje de Google Drive** | Conexión al entorno de Drive (`/content/drive`) para acceder al archivo fuente. |
| **2** | **Autenticación en Google Sheets** | Configuración de credenciales con `gspread` (opcional, para futuras exportaciones a la nube). |
| **3** | **Ingesta de datos** | Lectura de `salesup.xlsx` con `pandas.read_excel` y validación de dimensiones. |
| **4** | **Resumen estadístico inicial** | Diagnóstico general con `df.describe(include='all')` para variables numéricas y categóricas. |
| **5** | **Inventario de columnas** | Listado indexado de las 119 columnas disponibles, incluidos los campos personalizados (`cp`). |
| **6** | **Diagnóstico de poblamiento** | Normalización de cadenas vacías/`'None'` a `NaN` y cálculo de completitud por variable. |
| **7** | **Inspección por muestreo** | Revisión de tipo de dato, cardinalidad y hasta 5 valores únicos reales por columna. |
| **8** | **Limpieza de
