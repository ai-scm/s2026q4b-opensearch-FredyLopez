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

El índice se creó con el siguiente `PUT`, que define el mapping explícito:

```json
PUT catalogo_cursos
{
  "mappings": {
    "properties": {
      "id":             { "type": "integer" },
      "nombre":         { "type": "text", "fields": { "keyword": { "type": "keyword", "ignore_above": 256 } } },
      "tecnologia":     { "type": "keyword" },
      "nivel":          { "type": "keyword" },
      "modalidad":      { "type": "keyword" },
      "ciudad":         { "type": "keyword" },
      "precio":         { "type": "integer" },
      "duracion_horas": { "type": "integer" },
      "fecha_inicio":   { "type": "date" },
      "disponible":     { "type": "boolean" }
    }
  }
}
```

### 6.3. Carga de datos del catálogo personalizado

Se insertaron 20 documentos en el índice `catalogo_cursos`, utilizando la API `_bulk` de OpenSearch. Este mecanismo permite realizar múltiples operaciones de indexación en una sola petición.

**En 6.3, después del primer párrafo:**

````markdown
Fragmento del `_bulk` utilizado (los 20 documentos siguen el mismo formato):

````json
POST _bulk
{"index":{"_index":"catalogo_cursos","_id":"1"}}
{"id":1,"nombre":"Introducción a Python","tecnologia":"Python","nivel":"Principiante","modalidad":"Virtual","ciudad":"Bogotá","precio":150000,"duracion_horas":40,"fecha_inicio":"2026-12-01","disponible":true}
{"index":{"_index":"catalogo_cursos","_id":"2"}}
{"id":2,"nombre":"Python para análisis de datos","tecnologia":"Python","nivel":"Intermedio","modalidad":"Virtual","ciudad":"Medellín","precio":280000,"duracion_horas":60,"fecha_inicio":"2026-12-05","disponible":true}
``

**Verificación de la carga**

Se utilizó la consulta:

```http
GET catalogo_cursos/_count
````
````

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

### 6.9. Búsqueda facetada en el dashboard

Para permitir la exploración dinámica del catálogo, se agregó una visualización de tipo **Controls** al dashboard. Esta permite filtrar los datos sin modificar las visualizaciones base.

**Controles configurados:**

| Faceta     | Tipo de control | Campo        |
| :--------- | :-------------- | :----------- |
| Tecnología | Options list    | `tecnologia` |
| Nivel      | Options list    | `nivel`      |
| Modalidad  | Options list    | `modalidad`  |
| Ciudad     | Options list    | `ciudad`     |

**Pruebas realizadas:**

1. **Filtro individual:** Se seleccionó `Ciudad = Bogotá`. Las visualizaciones se actualizaron mostrando únicamente los cursos ofertados en esa ciudad.
2. **Combinación de facetas:** Se mantuvo `Ciudad = Bogotá` y se agregó `Nivel = Intermedio`. El dashboard mostró el subconjunto resultante de la intersección (lógica AND).

**Evidencia:**

![Dashboard con filtro por ciudad](./evidencias/10-filtro-ciudad.png)
![Dashboard con filtro combinado ciudad y nivel](./evidencias/11-filtro-combinado.png)

### 6.10. Exploración del API REST

Además de la interfaz de Dashboards, se exploró directamente el API REST de OpenSearch para comprender cómo se ejecutan las consultas subyacentes. Se utilizaron dos vías: **Dev Tools** (consola integrada en Dashboards) y **curl** (línea de comandos).

#### Consultas básicas de exploración

| Consulta          | Endpoint                                    | Propósito                                       |
| :---------------- | :------------------------------------------ | :---------------------------------------------- |
| Ver un documento  | `GET catalogo_cursos/_search { "size": 1 }` | Inspeccionar la estructura JSON de un documento |
| Contar documentos | `GET catalogo_cursos/_count`                | Obtener el total de documentos del índice       |
| Ver mapping       | `GET catalogo_cursos/_mapping`              | Confirmar los tipos de datos de cada campo      |

La consulta `_count` devolvió **20 documentos**, confirmando la carga exitosa del catálogo. El `_mapping` mostró los campos `tecnologia`, `nivel`, `modalidad` y `ciudad` como tipo `keyword`, adecuados para filtros exactos y facetas.

#### Filtros específicos

Se aplicaron filtros por término exacto (`term`) sobre los campos `keyword`:

- Filtro por tecnología: `term: { "tecnologia": "OpenSearch" }`
- Filtro combinado: `bool` con `filter` para `ciudad: Bogotá` AND `nivel: Intermedio`

Los resultados se redujeron al subconjunto correspondiente, verificando que la lógica AND funciona correctamente.

#### Faceted search mediante agregaciones

Se ejecutaron agregaciones de tipo `terms` para obtener los conteos por categoría, que es el mecanismo subyacente de los controles del dashboard:

```json
GET catalogo_cursos/_search
{
  "size": 0,
  "aggs": {
    "por_tecnologia": { "terms": { "field": "tecnologia" } },
    "por_nivel": { "terms": { "field": "nivel" } },
    "por_ciudad": { "terms": { "field": "ciudad" } }
  }
}
```

La respuesta incluyó un objeto `aggregations` con los buckets y sus `doc_count`, mostrando la distribución del catálogo por cada faceta.

Posteriormente, se combinó un filtro con agregaciones para recalcular las facetas sobre un subconjunto (ej. solo Bogotá), demostrando que el dashboard realiza esta misma operación al seleccionar un control.

#### Equivalencia con curl

Se verificó que las mismas consultas pueden ejecutarse desde terminal. Debido a que la instalación tiene el plugin de seguridad activo, se utilizó `https://` con el flag `-k` y autenticación básica (`-u admin:contraseña`).

```bash
curl -sk -u admin:TU_CONTRASENA "https://localhost:9200/catalogo_cursos/_count?pretty"
```

**Evidencias:**

![Consulta _search con size 1 en Dev Tools](./evidencias/12-devtools-search-size1.png)
![Consulta _count en Dev Tools](./evidencias/13-devtools-count.png)
![Mapping del índice en Dev Tools](./evidencias/14-devtools-mapping.png)
![Filtro combinado con bool en Dev Tools](./evidencias/15-devtools-filtro-bool.png)
![Consulta _count desde terminal con curl](./evidencias/17-curl-count.png)

## 7. Resultados y evidencias

### 7.1. Entregables del laboratorio

| Entregable                                                    |   Estado   | Evidencia                              |
| :------------------------------------------------------------ | :--------: | :------------------------------------- |
| Entorno OpenSearch + Dashboards en Docker Compose             | Completado | `docker-compose.yml` en el repositorio |
| Dataset oficial Sample Web Logs cargado (14.074 docs)         | Completado | Sección 6.1                            |
| Dataset propio `catalogo_cursos` creado con mapping explícito | Completado | `03-mapping-catalogo-cursos.png`       |
| 20 documentos cargados con `_bulk`                            | Completado | `04-carga-recursos.png`                |
| Index pattern configurado en Discover                         | Completado | `05-discover-catalogo.png`             |
| Tres visualizaciones (barras, barras, pie)                    | Completado | `06`, `07`, `08`                       |
| Dashboard integrado con las tres visualizaciones              | Completado | `09-dashboard-catalogo-cursos.png`     |
| Búsqueda facetada con Controls y pruebas combinadas           | Completado | `10`, `11`                             |
| Exploración del API REST en Dev Tools                         | Completado | `12` a `16`                            |
| Consultas equivalentes con `curl`                             | Completado | `17-curl-count.png`                    |

### 7.2. Hallazgos técnicos relevantes

- **Seguridad activa desde el inicio:** desde OpenSearch 2.12 el plugin de seguridad exige una contraseña fuerte para `admin`; `admin/admin` ya no funciona. Por eso el repositorio usa `.env` (excluido de Git) y `.env.example` como plantilla.
- **HTTPS obligatorio:** con el plugin de seguridad activo, el puerto `9200` solo responde por HTTPS. Las consultas con `curl` requieren `-k` (certificado autofirmado) y `-u admin:<contraseña>`.
- **Mapping explícito vs. dinámico:** definir los campos como `keyword` para `tecnologia`, `nivel`, `modalidad` y `ciudad` fue clave para que los filtros `term` y las agregaciones `terms` funcionaran correctamente. En el dataset oficial, campos como `tags` son `text` y requieren el sufijo `.keyword` para filtros exactos.
- **`size: 0` en agregaciones:** al hacer faceted search por API, `size: 0` evita devolver documentos y deja solo los `aggregations.buckets`, que es lo que realmente se necesita.
- **`hits.total.relation`:** en el dataset oficial el total aparece como `gte` (al menos 10.000) por el límite de `track_total_hits`. Para el catálogo propio (20 docs) el conteo es exacto (`eq`).

---

## 8. Conclusiones

1. **OpenSearch es más que un motor de búsqueda.** Es una plataforma completa que combina indexación, búsqueda full-text, agregaciones y visualización en un mismo ecosistema. La separación entre el motor (`opensearch`) y la interfaz (`opensearch-dashboards`) permite escalar cada componente de forma independiente.

2. **El mapping define las capacidades del índice.** Elegir `keyword` para campos que se usarán como filtros o facetas, y `text` para campos de búsqueda libre, es una decisión de diseño que impacta directamente en el rendimiento y en la corrección de las consultas. Un mapping mal definido obliga a reindexar.

3. **Dashboards es una capa visual sobre el API REST.** Cada visualización, cada control de faceta y cada filtro del dashboard se traduce internamente en una consulta `_search` con agregaciones. Comprobarlo ejecutando las mismas consultas en Dev Tools y en `curl` fue uno de los aprendizajes más valiosos del laboratorio: la interfaz no hace magia, hace HTTP.

4. **La búsqueda facetada es filtro + agregación.** El patrón es siempre el mismo: primero se filtra el subconjunto con `bool/filter` o `term`, y luego se calculan los conteos por categoría con `aggs/terms`. Esto es exactamente lo que ocurre cuando el usuario selecciona una opción en un control del dashboard.

5. **La persistencia en contenedores no es opcional.** El volumen `opensearch-data` garantiza que índices, documentos, visualizaciones y dashboards sobrevivan a `docker compose down` y `up`. Sin él, todo el trabajo se perdería al recrear los contenedores.

6. **Documentar el proceso es parte del ejercicio.** El README no solo evidencia el resultado: sirve como guía replicable para otra persona del semillero. Incluir el `docker-compose.yml`, el `_bulk` de carga, las capturas y las consultas exactas convierte el laboratorio en un artefacto reutilizable.

7. **Los errores también enseñan.** Los ajustes por seguridad (contraseña fuerte, HTTPS), por tipo de campo (`tags.keyword` vs `tags`) y por límites de conteo (`gte` en `hits.total`) son lecciones que no aparecen en la documentación básica y que solo se descubren al ejecutar.

---

## 9. Referencias

- [OpenSearch – Documentación oficial](https://docs.opensearch.org/latest/)
- [OpenSearch – Quickstart con Docker](https://docs.opensearch.org/latest/install-and-configure/install-opensearch/docker/)
- [OpenSearch Dashboards – Quickstart](https://docs.opensearch.org/latest/dashboards/quickstart/)
- [Search API reference](https://docs.opensearch.org/latest/api-reference/search-apis/search/)
- [Aggregations reference](https://docs.opensearch.org/latest/aggregations/)
- [Bulk API](https://docs.opensearch.org/latest/api-reference/document-apis/bulk/)
- [Index mappings](https://docs.opensearch.org/latest/mappings/)
