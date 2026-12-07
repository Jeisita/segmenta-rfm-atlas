# Segmenta RFM Atlas

### Sistema de segmentación de clientes mediante Machine Learning

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Framework-000000?logo=flask)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![Render](https://img.shields.io/badge/Render-Deployment-46E3B7?logo=render)
[![Continuous Integration](https://github.com/Jeisita/segmenta-rfm-atlas/actions/workflows/ci.yml/badge.svg)](https://github.com/Jeisita/segmenta-rfm-atlas/actions/workflows/ci.yml)

## Descripción del proyecto

Segmenta RFM Atlas es una aplicación web académica que permite segmentar clientes según su comportamiento de compra mediante el análisis RFM y el algoritmo de aprendizaje no supervisado K-Means.

El sistema procesa información histórica de transacciones comerciales, prepara los datos, entrena un modelo de Machine Learning y permite asignar nuevos perfiles de clientes a los segmentos identificados.

Las predicciones válidas se almacenan en MongoDB Atlas.

## Demostración

[Acceder a la aplicación desplegada en Render](https://segmenta-rfm-atlas.onrender.com)

**Nota:** debido al plan gratuito de Render, la aplicación puede tardar un poco en iniciar después de un periodo de inactividad.

## Capturas de pantalla

### Interfaz principal

Formulario web para el ingreso de las variables RFM del cliente.

![Interfaz principal](docs/screenshots/interfaz-principal.png)

### Resultado de segmentación

Asignación de un cliente al segmento correspondiente mediante el algoritmo K-Means.

![Resultado de segmentación](docs/screenshots/resultado-segmentacion.png)

### Persistencia en MongoDB Atlas

Evidencia del almacenamiento de las predicciones generadas por la aplicación en la base de datos NoSQL.

![Persistencia en MongoDB Atlas](docs/screenshots/persistencia-mongodb.png)

## Funcionalidades principales

- Procesamiento y limpieza de datos comerciales.
- Construcción de perfiles de clientes mediante análisis RFM.
- Entrenamiento de un modelo de clustering con K-Means.
- Estandarización de variables mediante StandardScaler.
- Evaluación del modelo mediante Silhouette e Inertia.
- Segmentación de clientes mediante un formulario web.
- Validación de datos y rangos de entrenamiento.
- Almacenamiento de predicciones en MongoDB Atlas.
- Gestión de configuraciones mediante variables de entorno.
- Pruebas automatizadas y despliegue en la nube.

## ¿Qué es el análisis RFM?

RFM permite analizar el comportamiento de compra de los clientes a partir de tres variables:

| Variable | Descripción |
|---|---|
| Recency (R) | Días transcurridos desde la última compra. |
| Frequency (F) | Cantidad de compras realizadas por el cliente. |
| Monetary (M) | Valor monetario acumulado de las compras. |

Estas variables permiten agrupar clientes con características similares mediante K-Means.

## Resultados del modelo

El modelo fue entrenado utilizando el conjunto de datos Online Retail, disponible en el repositorio UCI Machine Learning.

| Indicador | Resultado |
|---|---:|
| Transacciones del dataset original | 541.909 |
| Perfiles de clientes procesados | 4.339 |
| Algoritmo | K-Means |
| Número de segmentos seleccionados | 2 |
| Coeficiente Silhouette | 0,8959 |

Se evaluaron diferentes cantidades de grupos, desde k = 2 hasta k = 10, seleccionando el modelo con el mayor coeficiente Silhouette.

Este coeficiente evalúa la cohesión y separación de los grupos; no representa un porcentaje de precisión.

## Tecnologías utilizadas

| Categoría | Tecnologías |
|---|---|
| Lenguaje | Python |
| Backend | Flask |
| Machine Learning | Scikit-learn, K-Means, StandardScaler |
| Procesamiento de datos | Pandas, NumPy, Openpyxl |
| Base de datos | MongoDB Atlas, PyMongo |
| Frontend | HTML, CSS |
| Entrenamiento | Google Colab, Jupyter Notebook |
| Serialización del modelo | Joblib |
| Despliegue | Render, Gunicorn, WSGI |
| Control de versiones | Git y GitHub |
| Arquitectura y diseño | POO, UML, modelo C4 |
| Gestión de especificaciones | OpenSpec |
| Pruebas | Unittest |

## Arquitectura del sistema

La aplicación utiliza programación orientada a objetos y separación de responsabilidades para organizar la preparación de datos, el entrenamiento, la validación y la persistencia de información.

```mermaid
flowchart TD
    A[Usuario] --> B[Formulario web - Flask]
    B --> C[Validación de datos RFM]
    C --> D{Datos aceptados}
    D -->|No| E[Mensaje de validación]
    D -->|Sí| F[StandardScaler + K-Means]
    F --> G[Segmento asignado]
    G --> H[MongoDB Atlas]
```

## Estructura del proyecto

```text
segmenta-rfm-atlas/
├── artifacts/       # Modelo entrenado
├── data/            # Datos de entrenamiento
├── docs/            # Documentación técnica
├── notebooks/       # Notebook de entrenamiento
├── openspec/        # Especificaciones del proyecto
├── src/             # Código fuente
├── tests/           # Pruebas automatizadas
├── .env.example     # Variables de entorno de ejemplo
├── .gitignore
├── Procfile
├── pyproject.toml   # Dependencias y configuración
├── README.md
└── wsgi.py          # Punto de entrada de la aplicación
```

## Requisitos

- Python 3.10 o posterior.
- Git.
- Una instancia de MongoDB Atlas con acceso de red configurado.
- Artefacto del modelo entrenado, incluido en el repositorio.
- Dataset Online Retail, únicamente si se desea entrenar nuevamente el modelo.

## Instalación local

Clonar el repositorio:

```bash
git clone https://github.com/Jeisita/segmenta-rfm-atlas.git
cd segmenta-rfm-atlas
```

Crear y activar el entorno virtual en Windows:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Instalar las dependencias:

```powershell
python -m pip install -e ".[notebook]"
```

## Configuración de variables de entorno

El archivo `.env.example` contiene una referencia de las variables utilizadas por la aplicación. Estas deben configurarse en el entorno de ejecución, ya que el archivo no se carga automáticamente.

| Variable | Descripción |
|---|---|
| MODEL_PATH | Ruta del modelo entrenado. |
| OUT_OF_RANGE_POLICY | Política de validación: reject o warn. |
| MONGO_URI | URI privada de conexión a MongoDB Atlas. |
| MONGO_DATABASE | Base de datos de destino. Por defecto, segmenta_rfm. |
| MONGO_COLLECTION | Colección de destino. Por defecto, predicciones. |
| FLASK_SECRET_KEY | Clave secreta de Flask. |
| ONLINE_RETAIL_PATH | Ruta del dataset para entrenamiento. |

Ejemplo de configuración en PowerShell:

```powershell
$env:MODEL_PATH="artifacts/rfm_kmeans.joblib"
$env:OUT_OF_RANGE_POLICY="reject"
$env:MONGO_URI="<configurar-en-el-entorno-privado>"
$env:FLASK_SECRET_KEY="<configurar-en-el-entorno-privado>"
```

Las credenciales deben configurarse de manera privada y nunca incluirse en el código fuente ni publicarse en GitHub.

## Ejecutar la aplicación

```powershell
flask --app wsgi:app run
```

Acceder desde el navegador a:

http://127.0.0.1:5000

La aplicación carga el modelo previamente entrenado al iniciar, por lo que no es necesario volver a entrenarlo para realizar predicciones.

## Entrenamiento del modelo

El conjunto de datos utilizado corresponde a Online Retail de UCI.

[Consultar y descargar el dataset original](https://archive.ics.uci.edu/dataset/352/online-retail)

El archivo no se distribuye en este repositorio.

Para realizar nuevamente el entrenamiento:

1. Descargar el dataset original.
2. Guardarlo en la carpeta `data/` como `Online_Retail.xlsx`.
3. Configurar su ubicación:

```powershell
$env:ONLINE_RETAIL_PATH="data/Online_Retail.xlsx"
```

4. Abrir el notebook:

   `notebooks/train_rfm_kmeans.ipynb`

5. Ejecutar las celdas en orden.

También puede ejecutarse mediante Google Colab, donde el notebook intenta descargar el dataset oficial y permite cargarlo manualmente si es necesario.

Para instalar JupyterLab:

```powershell
python -m pip install -e ".[notebook,notebook-ui]"
```

El sistema valida las columnas y las 541.909 filas del dataset original, registra su procedencia y su huella SHA-256.

El modelo generado se almacena en:

`artifacts/rfm_kmeans.joblib`

El artefacto contiene el escalador, el modelo K-Means, los rangos de entrenamiento y los metadatos correspondientes.

## Persistencia y seguridad

Cada predicción aceptada genera una inserción en MongoDB Atlas con los siguientes campos:

- Recencia.
- Frecuencia.
- Valor monetario.
- Segmento asignado.

El adaptador de MongoDB únicamente expone la operación de inserción. No ofrece operaciones de lectura, actualización o eliminación.

La aplicación utiliza variables de entorno para proteger las credenciales de conexión.

Los valores fuera de los rangos de entrenamiento se gestionan mediante dos políticas:

- `reject`: rechaza la predicción y evita su almacenamiento.
- `warn`: muestra una advertencia y permite continuar.

## Pruebas automatizadas

El proyecto incluye pruebas relacionadas con:

- Configuración.
- Validación del dataset.
- Preparación y entrenamiento del modelo.
- Notebook de entrenamiento.
- Validación de entradas y funcionamiento de la aplicación web.

Ejecutar las pruebas:

```powershell
python -m unittest discover -s tests -v
```

Las pruebas utilizan modelos y colecciones de prueba, por lo que no requieren credenciales reales de MongoDB Atlas.

## Despliegue

La aplicación se encuentra desplegada en Render utilizando Gunicorn como servidor WSGI.

El despliegue utiliza los archivos `Procfile` y `wsgi.py`, además del modelo previamente entrenado.

Las credenciales y claves secretas se configuran mediante variables de entorno privadas en la plataforma.

## Limitaciones del modelo

- El entrenamiento utiliza transacciones históricas de un comercio del Reino Unido.
- Los valores monetarios deben expresarse en libras esterlinas (GBP).
- Los identificadores de los segmentos son etiquetas arbitrarias.
- Los grupos presentan una distribución desigual de clientes.
- Los resultados no garantizan el mismo comportamiento para otros comercios o conjuntos de datos.
- El modelo identifica similitudes entre perfiles; no predice con certeza comportamientos futuros.

## Documentación técnica

- [Diseño técnico](docs/technical-design.md)
- [Diagramas de arquitectura](docs/architecture/)
- [Notebook de entrenamiento](notebooks/train_rfm_kmeans.ipynb)

## Autores

Proyecto académico desarrollado en equipo por:

- Ángela Jei Ramírez Loaiza.
- Sebastián Salcedo.
- Ivan Guerra.

---

Proyecto de Ingeniería de Software orientado a la integración de desarrollo web, Machine Learning y bases de datos en la nube.
