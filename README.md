# HTML5 Puro para Ingeniería en Ciencia de Datos Senior

Repositorio educativo y suite de aplicaciones web construidas **exclusivamente con HTML5 puro** (sin CSS ni JavaScript ejecutables), que combina:

1. **Una enciclopedia histórica, matemática y granular de HTML5**: desde las raíces Protoindoeuropeas (`*teks-`, `*deik-`, `*skreybh-`, `*dnghwa-`) y la era del Latín (*scriptio continua* y códices) hasta el estándar actual (WHATWG HTML Living Standard), explicando cada pieza atómica —incluidos bytes UTF-8, los 5 caracteres de espacio en blanco (`SPACE`, `\t`, `\n`, `\r`, `\f`), reglas de colapso, `<!DOCTYPE html>`, árbol DOM y diccionario por categorías— aplicado a la **Ingeniería en Ciencia de Datos**.
2. **Una suite navegable de aplicaciones web de un Ingeniero en Ciencia de Datos Senior**, diseñada alrededor de las áreas del plan de estudios de Ingeniería en Ciencia de Datos (Programación, Bases de Datos SQL/NoSQL/Big Data, Procesos Estadísticos y Matemáticas Avanzadas, Modelado Computacional y Optimización, Machine Learning / Deep Learning / NLP, Nube / IoT / MLOps y Toma de Decisiones por sector).

---

## Principios de Arquitectura de la Suite

- **HTML5 100 % puro:** No se utiliza `<style>`, atributos `style=""`, `<script>` ni manejadores de eventos `on*=`. Toda la estructura, formularios, validaciones, acordeones (`<details>`), modales (`<dialog>`), indicadores (`<meter>`, `<progress>`), buscadores (`<search>`) y fórmulas matemáticas (`<math>` MathML) son nativos de HTML5.
- **Convención de títulos didácticos:** Cada página usa el formato:
  ```html
  <title>Esto es un título y aquí se pone: (uso real del título)</title>
  ```
- **Puntos de integración documentados:** Cada archivo contiene comentarios explícitos con el patrón `<!-- #aquí ... -->` que indican dónde se conectarían en producción CSS, JavaScript, consultas SQL/NoSQL, algoritmos matemáticos/ML y APIs en Python, R, Julia o Scala.

---

## Mapa de Archivos

| Archivo | Descripción |
| :--- | :--- |
| `index.html` | **Portal Maestro:** Hub de navegación, matriz curricular por bloques y buscador rápido (`<search>` + `<datalist>`). |
| `01-diccionario-anatomia-html5.html` | **Enciclopedia y Diccionario HTML5:** Origen histórico (Protoindoeuropeo, Latín, Imprenta, SGML, CERN, HTML5), anatomía de espacios/tabulaciones/tokens y diccionario completo de etiquetas para Ciencia de Datos. |
| `02-ingesta-etl-y-conectores.html` | **Consola de Ingesta ETL/ELT e IoT:** Carga batch (`<input type="file">`), tópicos Kafka/MQTT/HL7, orquestación de DAGs y logs (`<pre><samp>`). |
| `03-catalogo-datos-y-gobernanza.html` | **Catálogo de Datos y Gobernanza:** Descubrimiento de tablas, clasificación PII, K-anonimidad, linaje (`<dl>`) y solicitudes de acceso RBAC. |
| `04-explorador-sql-y-nosql.html` | **Workbench SQL, NoSQL y Big Data:** Editor multi-motor (Trino, Spark SQL, PostgreSQL, MongoDB MQL, Neo4j Cypher), tabla de resultados y `EXPLAIN ANALYZE`. |
| `05-notebook-eda-y-estadistica.html` | **Notebook EDA y Matemáticas Avanzadas:** Selector de kernel (Python/R/Julia/Scala), fórmulas nativas en MathML (Bayes, gradiente descendente, procesos estocásticos, SVD), estadísticos y marcador `<canvas>`. |
| `06-laboratorio-ml-dl-nlp.html` | **Laboratorio ML, Deep Learning y NLP:** Configuración de hiperparámetros, comparativa de experimentos, matriz de confusión, SHAP y extracción de entidades NLP (NER). |
| `07-feature-store-y-model-registry.html` | **Feature Store y Model Registry:** Consistencia Training-Serving, métricas de Data Drift (PSI con `<meter>`), Model Cards, equidad (*Fairness*) y promoción a `@champion`. |
| `08-mlops-despliegue-y-monitoreo-nube.html` | **Consola MLOps, Cómputo Paralelo y Nube:** Telemetría de clústeres Kubernetes/Ray y GPUs, balanceo Canary/A-B y alerta nativa `<dialog open>` de rollback. |
| `09-optimizacion-investigacion-operaciones.html` | **Investigación de Operaciones y Sistemas Complejos:** Formulación MILP en MathML, parámetros de solver, dinámicas no lineales (SIR) y simulación Monte Carlo. |
| `10-bi-tableros-y-toma-decisiones.html` | **Tablero Ejecutivo BI:** Indicadores por sector (Privado/Producción, Mercadotecnia/Churn, Salud/Pacientes, Público/Demográfico). |
| `11-etiquetado-datos-y-human-in-the-loop.html` | **Plataforma de Anotación y RLHF:** Cola de Active Learning, evaluación humana de respuestas LLM y anotación multimodal (Computer Vision). |
| `12-portal-documentacion-api-y-requerimientos.html` | **Portal de APIs y Requerimientos:** Documentación de endpoints de inferencia (`POST /api/v1/predict/churn`), matriz de requerimientos, seguridad y sustentabilidad. |

---

## Cómo Usarlo

No requiere servidor, dependencias ni paso de compilación:

1. Clona o descarga este repositorio.
2. Abre `index.html` directamente con cualquier navegador web moderno (Chrome, Edge, Firefox, Safari).
3. Navega entre la enciclopedia y las 11 aplicaciones especializadas usando los enlaces relativos de cada cabecera y pie de página.
