# Laboratorio OpenSearch

## 1. Contexto

Este laboratorio tiene como objetivo instalar y utilizar OpenSearch para
explorar la búsqueda y analítica de datos mediante índices, documentos,
visualizaciones, dashboards y búsqueda facetada.

También se trabajará directamente con la REST API de OpenSearch para
consultar información, aplicar filtros y ejecutar agregaciones.

## 2. Objetivos

- Instalar OpenSearch y OpenSearch Dashboards localmente.
- Ingestar el conjunto de datos oficial de ejemplo.
- Crear e ingestar un conjunto de datos adicional.
- Explorar índices, documentos y mappings.
- Construir al menos tres visualizaciones.
- Integrar las visualizaciones en un dashboard.
- Configurar y probar búsqueda facetada con filtros dinámicos.
- Ejecutar consultas mediante curl y Dev Tools.
- Explorar búsquedas, conteos, mappings, settings y agregaciones.

## 3. Arquitectura

El laboratorio utiliza Docker Compose para ejecutar dos servicios:

- **OpenSearch:** motor de búsqueda y analítica, expuesto en el puerto 9200.
- **OpenSearch Dashboards:** interfaz web, expuesta en el puerto 5601.

Los datos de OpenSearch se conservan mediante un volumen de Docker.

## 4. Requisitos previos

- Ubuntu 26.04 o una distribución Linux compatible.
- Docker Engine.
- Docker Compose.
- Memoria RAM suficiente para ejecutar ambos servicios.
- `vm.max_map_count` igual o superior a 262144.

## 5. Instalación y ejecución

### 5.1. Configurar las variables de entorno

Crear el archivo `.env` a partir de `.env.example` y establecer
una contraseña administrativa segura:

```bash
cp .env.example .env
nano .env
```

No publicar el archivo `.env` ni compartir su contraseña.

### 5.2. Iniciar los servicios

```bash
docker compose up -d
```

### 5.3. Verificar los contenedores

```bash
docker compose ps
```

### 5.4. Acceder a los servicios

- OpenSearch API: https://localhost:9200
- OpenSearch Dashboards: http://localhost:5601

Usuario administrativo: `admin`.

La contraseña corresponde al valor configurado en `.env`.

### 5.5. Detener los servicios

```bash
docker compose down
```

Los datos se conservan en el volumen de Docker.

Para eliminar también los datos persistentes:

```bash
docker compose down -v
```

**Advertencia:** este último comando elimina los datos almacenados.

## 6. Desarrollo del laboratorio

Esta sección se completará durante el desarrollo del ejercicio:

- Ingesta del conjunto de datos oficial.
- Creación e ingesta del conjunto de datos adicional.
- Exploración de índices y documentos.
- Visualizaciones y dashboard.
- Búsqueda facetada.
- Consultas REST API y Dev Tools.

### 6.1. Ingesta del conjunto de datos oficial: Sample Web Logs

Se realizó la carga del conjunto de datos oficial **Sample Web Logs** mediante la funcionalidad de datos de ejemplo de OpenSearch Dashboards.

Este conjunto contiene registros relacionados con solicitudes y actividad web, que permiten explorar información como respuestas HTTP, direcciones IP, sistemas operativos, recursos solicitados y tráfico generado.

**Información del índice:**

| Propiedad                    | Valor                                    |
| ---------------------------- | ---------------------------------------- |
| Nombre del conjunto de datos | Sample Web Logs                          |
| Nombre del índice            | `opensearch_dashboards_sample_data_logs` |
| Cantidad de documentos       | 14.074                                   |
| Tamaño ocupado               | 8.2 MB                                   |

La información se verificó mediante la API de OpenSearch, utilizando la consulta:

```http
GET _cat/indices?v&h=index,docs.count,store.size
```

**Exploración inicial de campos**

Desde la sección **Discover** de OpenSearch Dashboards se identificaron los siguientes campos disponibles:

| Campo             | Descripción general                                      |
| ----------------- | -------------------------------------------------------- |
| `@timestamp`      | Fecha y hora del evento.                                 |
| `agent`           | Información del agente que realiza la solicitud.         |
| `bytes`           | Cantidad de bytes transferidos.                          |
| `clientip`        | Dirección IP del cliente.                                |
| `event.dataset`   | Identificación del conjunto de datos del evento.         |
| `extension`       | Extensión del recurso solicitado.                        |
| `geo.coordinates` | Coordenadas geográficas asociadas al evento.             |
| `geo.dest`        | Información geográfica del destino.                      |
| `geo.src`         | Información geográfica del origen.                       |
| `geo.srcdest`     | Información geográfica relacionada con origen y destino. |
| `host`            | Host relacionado con el registro.                        |
| `hour_of_day`     | Hora del día asociada al evento.                         |
| `ip`              | Dirección IP.                                            |
| `machine.os`      | Sistema operativo de la máquina.                         |
| `machine.ram`     | Memoria RAM de la máquina.                               |
| `memory`          | Campo relacionado con memoria.                           |
| `message`         | Mensaje del registro.                                    |
| `phpmemory`       | Información relacionada con memoria de PHP.              |
| `referer`         | Referencia HTTP de la solicitud.                         |
| `request`         | Información de la solicitud web.                         |
| `response`        | Código de respuesta HTTP.                                |
| `tags`            | Etiquetas asociadas al registro.                         |
| `timestamp`       | Campo de fecha y hora del registro.                      |
| `utc_time`        | Hora en formato UTC.                                     |
| `url`             | Dirección del recurso solicitado.                        |

También se identificaron campos de metadatos de OpenSearch, como `_id`, `_index`, `_score` y `_type`, además del campo `index`.

**Campos de interés para el análisis posterior:**

- `response`: permite agrupar solicitudes por código de respuesta HTTP.
- `machine.os`: permite comparar los sistemas operativos.
- `extension`: permite analizar los tipos de recursos solicitados.
- `bytes`: permite calcular métricas de tráfico.
- `@timestamp`: permite analizar la actividad a lo largo del tiempo.
- `geo.src`: permite explorar la procedencia geográfica.

La exploración inicial permitió identificar los atributos disponibles para realizar posteriormente búsquedas, filtros, agrupaciones y visualizaciones.

**Exploración de documentos mediante la REST API**

Se ejecutó una consulta de búsqueda para recuperar dos documentos del índice:

```http
GET opensearch_dashboards_sample_data_logs/_search
{
  "size": 2
}
```

La respuesta permitió identificar la estructura de los documentos y diferenciar los metadatos administrados por OpenSearch de los datos originales almacenados en `_source`.

Entre los atributos observados se encuentran:

- Información de la solicitud: `request`, `url`, `referer` y `agent`.
- Información de respuesta: `response` y `bytes`.
- Información del cliente: `clientip` e `ip`.
- Información geográfica: `geo.src`, `geo.dest` y `geo.coordinates`.
- Información de la máquina: `machine.os` y `machine.ram`.
- Información temporal: `@timestamp`, `timestamp` y `utc_time`.
- Información del evento: `event.dataset`.

También se identificaron objetos anidados, como `geo`, `machine` y `event`, que permiten organizar atributos relacionados dentro de un mismo documento.

La consulta devolvió dos documentos, mientras que el índice contiene 14.074 documentos en total. La respuesta de búsqueda indicó un total de al menos 10.000 resultados (`relation: gte`), debido al límite predeterminado de conteo exacto de resultados.

Esta exploración permitió conocer la estructura de los documentos y los atributos que pueden utilizarse en consultas, filtros y análisis posteriores.

### 6.2. Creación de un conjunto de datos personalizado

Además del conjunto de datos de logs proporcionado por OpenSearch, se creó un índice personalizado llamado `catalogo_cursos`. Este conjunto permitirá practicar búsquedas, filtros, agregaciones y visualizaciones sobre información estructurada.

**Estructura del conjunto de datos**

El índice representa un catálogo de cursos tecnológicos. Cada documento contendrá información como nombre, tecnología, nivel, modalidad, ciudad, precio, duración, fecha de inicio y disponibilidad.

**Creación del índice**

Se definió un mapping explícito para establecer los tipos de datos y el comportamiento de indexación de cada campo.

| Campo            | Tipo    | Descripción                              |
| ---------------- | ------- | ---------------------------------------- |
| `id`             | integer | Identificador del curso                  |
| `nombre`         | text    | Nombre del curso, con subcampo `keyword` |
| `tecnologia`     | keyword | Tecnología del curso                     |
| `nivel`          | keyword | Nivel de dificultad                      |
| `modalidad`      | keyword | Modalidad del curso                      |
| `ciudad`         | keyword | Ciudad donde se ofrece                   |
| `precio`         | integer | Precio del curso                         |
| `duracion_horas` | integer | Duración en horas                        |
| `fecha_inicio`   | date    | Fecha de inicio                          |
| `disponible`     | boolean | Indica si hay disponibilidad             |

Se utilizaron campos `keyword` para los atributos que posteriormente se utilizarán como filtros y facetas. El campo `nombre` utiliza `text` para permitir búsquedas de texto y un subcampo `keyword` para operaciones sobre el valor completo.

**Verificación**

Se consultó el mapping mediante:

```http
GET catalogo_cursos/_mapping
```

OpenSearch devolvió la estructura del índice con los campos y tipos definidos, confirmando que la creación fue exitosa.

**Evidencia**

![Mapping del índice catalogo_cursos](./evidencias/03-mapping-catalogo-cursos.png)

### 6.3. Carga de datos del catálogo personalizado

Se insertaron 20 documentos en el índice `catalogo_cursos`, utilizando la API `_bulk` de OpenSearch. Este mecanismo permite realizar múltiples operaciones de indexación en una sola petición.

**Verificación de la carga**

Se utilizó la consulta:

```http
GET catalogo_cursos/_count
```

El resultado confirmó la existencia de 20 documentos en el índice.

También se verificó la respuesta de `_bulk`, comprobando que la operación finalizara sin errores.

**Resultado:** 20 documentos cargados correctamente.

**Evidencia:**

![Carga de documentos del catálogo](./evidencias/04-carga-recursos.png)

### 6.4. Configuración de exploración en OpenSearch Dashboards

Se creó un patrón de índice para `catalogo_cursos`, permitiendo consultar los documentos desde la herramienta Discover.

Se configuró `fecha_inicio` como campo temporal para habilitar el filtrado por fechas.

A través de Discover se pueden explorar los documentos y sus campos, incluyendo tecnología, nivel, modalidad, ciudad, precio, duración y disponibilidad.

**Evidencia:**

![Exploración del catálogo en Discover](./evidencias/05-discover-catalogo.png)

### 6.5. Primera visualización: cantidad de cursos por tecnología

Se creó una visualización de tipo gráfico de barras utilizando el índice `catalogo_cursos`.

**Objetivo:** identificar la distribución de cursos según la tecnología ofrecida.

**Configuración:**

- Métrica: `Count`, para contar los documentos.
- Agrupación: `Terms`.
- Campo de agrupación: `tecnologia`.
- Orden: descendente por cantidad de documentos.
- Tamaño: 20 términos.

La visualización permite comparar la cantidad de cursos disponibles para cada tecnología.

**Evidencia:**

![Cursos por tecnología](./evidencias/06-cursos-por-tecnologia.png)

### 6.6. Segunda visualización: precio promedio por modalidad

Se creó una visualización de tipo gráfico de barras para comparar el precio promedio de los cursos según su modalidad.

**Objetivo:** analizar las diferencias de precio entre los cursos virtuales y presenciales.

**Configuración:**

- Métrica: `Average`.
- Campo de cálculo: `precio`.
- Agrupación: `Terms`.
- Campo de agrupación: `modalidad`.
- Orden: descendente por precio promedio.

La visualización permite comparar el costo promedio de los cursos ofrecidos en cada modalidad. Los valores se encuentran expresados en pesos colombianos (COP).

**Evidencia:**

![Precio promedio por modalidad](./evidencias/07-precio-promedio-modalidad.png)

### 6.7. Tercera visualización: cantidad de cursos por nivel

Se creó una visualización de tipo gráfico circular (_Pie chart_) para representar la distribución de cursos según su nivel de dificultad.

**Objetivo:** identificar la proporción de cursos principiantes, intermedios y avanzados dentro del catálogo.

**Configuración:**

- Métrica: `Count`.
- Agrupación: `Terms`.
- Campo de agrupación: `nivel`.
- Orden: descendente por cantidad de documentos.

**Resultado esperado:**

- Principiante: 8 cursos (40 %).
- Intermedio: 6 cursos (30 %).
- Avanzado: 6 cursos (30 %).

**Evidencia:**

![Cursos por nivel](./evidencias/08-cursos-por-nivel.png)

### 6.8. Construcción del dashboard

Se creó un dashboard denominado **Dashboard - Catálogo de cursos tecnológicos**, que reúne las tres visualizaciones desarrolladas previamente.

**Visualizaciones incluidas:**

1. **Cursos por tecnología:** muestra la cantidad de cursos agrupados por tecnología.
2. **Precio promedio por modalidad:** compara el precio promedio de los cursos virtuales y presenciales.
3. **Cursos por nivel:** representa la distribución de cursos según su nivel de dificultad.

**Configuración temporal:**

Se utilizó el campo `fecha_inicio` y se estableció un rango temporal entre el 1 de diciembre de 2026 y el 28 de febrero de 2027, correspondiente al periodo de fechas de inicio de los cursos registrados.

**Resultado:**

El dashboard centraliza las principales métricas del catálogo y permite consultar sus diferentes perspectivas desde una sola interfaz.

**Evidencia:**

![Dashboard del catálogo de cursos](./evidencias/09-dashboard-catalogo-cursos.png)

<!---

## 7. Resultados y evidencias

Se incorporarán capturas de pantalla, consultas ejecutadas y resultados
obtenidos durante el laboratorio.

## 8. Conclusiones

Se documentarán los aprendizajes y conclusiones al finalizar el ejercicio.
-->
