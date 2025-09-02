# 🎥 YouTube Stats Pipeline 

Este proyecto implementa un pipeline de datos en AWS para automatizar la extracción, procesamiento, almacenamiento y análisis de estadísticas públicas de canales de YouTube.
## 🧠 Descripción General

Este pipeline recopila diariamente datos públicos de canales de YouTube a través de la API de YouTube Data v3, los procesa y almacena en formato estructurado en Amazon S3 con una función lambda. Luego, los datos son catalogados automáticamente mediante AWS Glue y consultados a través de Amazon Athena, permitiendo análisis exploratorios y visualización de métricas clave.

## 🏗️ Arquitectura del Proyecto

El flujo de trabajo está compuesto por servicios cloud totalmente gestionados que permiten una solución escalable, automatizada y de bajo mantenimiento.

Secuencia de procesamiento:

1. **Amazon EventBridge**
   - Dispara diariamente la ejecución automática de una función Lambda.
   
2. **AWS Lambda**
   - Lee un archivo CSV desde S3 (input) con los IDs de los canales.
   - Consulta la API de YouTube Data v3 (GCP).
   - Procesa y guarda las estadísticas en otro bucket S3 (output).
   
3. **Amazon Athena + AWS Glue**
	 - Glue cataloga automáticamente los datos procesados.
	 - Athena permite consultar los datos con SQL.
	 	 
## 🧰 Tecnologías y Herramientas

+ Lenguaje: Python 3.x
+ Cloud Provider: Amazon Web Services (AWS)
+ Servicios Usados:
	+ AWS Lambda
	+ Amazon S3
	+ Amazon EventBridge
	+ AWS Glue (Data Catalog)
	+ Amazon Athena
+ API externa: YouTube Data API v3 (GCP)

## 📁 Estructura del Repositorio

```text
youtube-stats-pipeline/
│
├── data/               
│   ├── input/
│   │   └── youtube_channels_to_analyze.csv        # Ejemplo de canales a analizar 
│   └── output/
│       └── youtube_stats_yyymmdd.csv              # Resultados procesados
│
├── diagrams/
│   └── architecture_diagram.png          # Diagrama del pipeline
│
├── notebooks/          
│   └── youtube-stats.ipynb               # Notebook Jupyter de prueba
│ 
├── src/
│   ├── lambda/
│   │   └── lambda_youtube_stats_updater.py       # Código principal de procesamiento
│   └── utils/
│       └── cred.py                               # Archivo con credencial de la API
│
├── .gitignore                                # para ignorar archivos innecesarios
├── README.md                                 # Documentación del proyecto
└── requirements-notebooks.txt                # Dependencias del proyecto     
```

## ⚙️ Instrucciones de Uso 

1. Accede a GCP para obtener las credenciales de `YouTube Data API v3`.
2. Crea el bucket de ingesta (input) y el bucket de almacenamiento (Output).
3. Carga el archivo `youtube_channels_to_analyze.csv` al bucket de ingesta.
4. Crea y configura la función lambda. Utiliza `lambda_youtube_stats_updater.py` para el code source. 
5. Configura EventBridge (Schedule) para disparar la función Lambda diariamente.
6. Revisa los resultados en el bucket de almacenamiento de S3.
7. Consulta los datos desde Amazon Athena usando las tablas catalogadas por AWS Glue.

## 🔄 Pipeline de Datos

| Etapa               | Servicio              | Descripción                                                         |
| ------------------- | --------------------- | ------------------------------------------------------------------- |
| Fuente de datos     | YouTube Data API v3   | Expone estadísticas públicas de canales de YouTube.                 |
| Ingesta             | Amazon S3 (entrada)   | Contiene archivo CSV con IDs de canales.                            |
| Orquestación        | Amazon EventBridge    | Dispara Lambda automáticamente una vez al día.                      |
| Procesamiento       | AWS Lambda            | Extrae, limpia y transforma datos desde la API.                     |
| Almacenamiento      | Amazon S3 (salida)    | Guarda los datos estructurados en formato CSV.                      |
| Catalogación        | AWS Glue Data Catalog | Registra automáticamente los datos como tablas.                     |
| Consulta y análisis | Amazon Athena         | Permite consultas SQL y conexión con herramientas de visualización. |

## 📊 Resultados Esperados
+ Archivo estructurado por canal con métricas como:
	+ Número de suscriptores
	+ Total de vistas
	+ Cantidad de videos
+ Datos listos para análisis exploratorio y generación de dashboards.

## 👤 Autor
Lemuel Azael Carrillo Barrera  
Proyecto para portafolio de ingeniería de datos.

🔗 [Sobre mí](https://www.notion.so/Perfil-profesional-Lemuel-Azael-Carrillo-Barrera-2619ec6ab8528025b300d6099cd92add?source=copy_link)

## 📚 Desarrollo completo del proyecto

Revisa todo el proceso paso a paso: desde la configuración inicial hasta la ejecución automatizada en AWS.

🔎 [Ver desarrollo completo en Notion](https://www.notion.so/Automated-Pipeline-for-YouTube-Stats-using-AWS-Lambda-Glue-and-Athena-2619ec6ab852800593bbde53b92a5f83?source=copy_link)

## 🌐 Portafolio completo

Explora más proyectos y recursos en mis portafolios personales:

🔗 [GitHub – Portafolio](https://github.com/LemuelAzael/LemuelAzael)
🔗 [Notion – Portafolio](https://www.notion.so/Portafolio-Lemuel-Carrillo-2179ec6ab8528029ba54f3bf3363f993?source=copy_link)
