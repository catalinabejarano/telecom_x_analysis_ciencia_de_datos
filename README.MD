
# TELECOM X - Predicción de Cancelación de Clientes (Churn)

## Descripción del Proyecto

Este proyecto presenta el desarrollo de un modelo predictivo de Machine Learning orientado a identificar clientes con alta probabilidad de cancelación en la empresa TELECOM X. La solución propuesta permite anticipar la pérdida de clientes mediante el análisis de datos históricos, facilitando la toma de decisiones estratégicas basadas en evidencia.

## Objetivos

- Desarrollar un pipeline integral de Machine Learning para clasificación
- Preparar y transformar los datos para maximizar el desempeño predictivo
- Construir, comparar y optimizar modelos de clasificación
- Detectar las variables con mayor impacto en la cancelación
- Proponer acciones de negocio fundamentadas en los hallazgos analíticos

## Metodología

El proyecto se estructuró en 4 fases principales que abarcan desde el entendimiento de los datos hasta la generación de recomendaciones estratégicas.

### FASE A: Exploración y Limpieza
- Análisis exploratorio de datos para comprender patrones y distribuciones
- Validación de calidad, consistencia y estructura de la información
- Codificación de variables categóricas
- Análisis detallado de la variable objetivo (churn)

### FASE B: Ingeniería y Preparación
- Creación y transformación de variables relevantes (feature engineering)
- Evaluación de correlaciones y relaciones entre variables
- Eliminación de atributos redundantes o irrelevantes
- Tratamiento de valores atípicos y aplicación de técnicas de balanceo de clases

### FASE C: Modelado y Evaluación
- Entrenamiento de modelos de clasificación
- Aplicación de validación cruzada
- Optimización de hiperparámetros mediante búsqueda en grilla
- Ajuste del umbral de decisión para optimizar el F1-score

### FASE D: Producción y Documentación
- Serialización y almacenamiento del modelo optimizado
- Documentación de resultados técnicos y recomendaciones estratégicas

## Resultados Principales

### Comparación de Modelos Random Forest

| Métrica | Modelo Inicial | Modelo Optimizado |
|---------|----------------|-------------------|
| Recall | 44.92% | 77.54% | 
| F1-score | 47.86% | 57.83% | 
| AUC | 70.21% | 77.02% | 

El modelo optimizado mostró una mejora significativa en la capacidad de identificar correctamente a los clientes con riesgo de cancelación, reduciendo de manera considerable los falsos negativos.

### Variables Más Influyentes

1. Antigüedad (27.99%) - Los clientes con menor tiempo en la empresa presentan mayor probabilidad de cancelación.
2. Cargo Diario (25.87%) - Planes con costos más altos se asocian con mayor riesgo de churn.
3. Soporte Técnico (13.51%) - La disponibilidad de soporte contribuye positivamente a la retención.
4. Seguridad en Línea (8.65%) - Servicios adicionales incrementan la percepción de valor.
5. Tipo de Internet (8.16%) - Clientes con fibra óptica muestran expectativas más exigentes.

## Estrategias de Retención Propuestas

### Clientes Nuevos
- Programas de onboarding estructurado
- Seguimiento durante los primeros 90 días
- Incentivos de fidelización temprana

### Clientes con Tarifas Altas
- Revisión personalizada de planes contratados
- Ofertas de paquetes con beneficios adicionales
- Estrategias de comunicación enfocadas en valor percibido

### Segmento Sin Soporte Técnico
- Campañas informativas sobre beneficios del soporte
- Contacto proactivo ante incidencias detectadas

### Segmento Sin Seguridad
- Promociones temporales de prueba gratuita
- Inclusión del servicio en planes premium estratégicos

## Tecnologías Utilizadas

- Python - Lenguaje principal de desarrollo
- Pandas y NumPy - Procesamiento y análisis de datos
- Scikit-learn - Modelado y validación
- Matplotlib y Seaborn - Visualización de datos
- SMOTE - Balanceo de clases
- Random Forest - Algoritmo principal
- Google Colab - Entorno de desarrollo

## Estructura del Proyecto

```
├── project/
│   ├── TelecomX_2_LATAM.ipynb
│   ├── TelecomX_Data.json
│   └── TelecomX_diccionario.md
└── README.md
```

El notebook incluye:
- Código completo del pipeline
- Modelos entrenados y optimizados
- Visualizaciones, métricas y análisis comparativos

## Cómo Ejecutar el Proyecto

### Prerrequisitos
- Google Colab (recomendado)
- O Jupyter Notebook con Python 3.8 o superior

### Ejecución
1. Clonar el repositorio
2. Instalar dependencias necesarias
3. Abrir y ejecutar el archivo TelecomX_2_LATAM.ipynb
4. Revisar resultados, métricas y conclusiones documentadas

## Impacto del Proyecto

- 59% de reducción en falsos negativos
- Mejora sustancial en la identificación temprana de clientes en riesgo
- Segmentación estratégica basada en variables de mayor importancia
- Soporte analítico para decisiones de retención

## Próximos Pasos

- Implementación del modelo en entorno productivo
- Monitoreo continuo del desempeño
- Pruebas A/B para validar estrategias de retención
- Integración de nuevas fuentes de datos
- Automatización completa del pipeline

## Autor

Catalina Bejarano
Analista Junior de Ciencia de Datos - Machine Learning 


---

## Licencia

Este proyecto se distribuye bajo la Licencia MIT. Consulte el archivo LICENSE para más información.
