# Evidencia EP5 / EP6 · Kafka en AWS

Capturas y salidas tomadas el 01-12-2026 sobre el despliegue en AWS (EC2 backend `t3.large` con docker compose, frontend en https://ecopunto.larraguibel.dev), con la sesión del administrador y, para los 403, la de usuario1.

| Archivo | Qué muestra |
|---|---|
| `01-monitoreo-lectura-publicada.jpg` | Lectura de 95 % publicada desde *Monitoreo*: Kafka confirma partición y offset |
| `02-notificaciones-critico.log` | ms-notificaciones recibe el cambio a CRITICO y genera el aviso a los encargados |
| `03-monitoreo-filtro-critico.jpg` | Contenedores en estado crítico, en rojo |
| `04-admin-kafka-cluster.jpg` | *Administrar Kafka*: los 3 brokers (nodos 4–6) y los topics |
| `05-admin-kafka-topic-creado.jpg` | Topic `ecopunto.demo.ep6` creado con 3 particiones y RF 3; los topics del sistema no se pueden eliminar |
| `06-admin-kafka-retention-modificada.jpg` | Líder, réplicas e ISR por partición y `retention.ms` cambiado a 1 hora |
| `07-admin-kafka-consumer-groups.jpg` | Los 3 consumer groups en `STABLE`, 3 miembros cada uno y lag 0 |
| `08-admin-kafka-offsets-lag.jpg` | Offsets confirmados, finales y lag por partición de `ecopunto-monitoreo` |
| `09-docker-compose-ps.txt` | Contenedores del stack en la EC2 (Kafka, RabbitMQ, microservicios) |
| `10-kafka-topics-grupos-lag.txt` | `kafka-admin.sh topics`, `grupos` y `lag`: 3 topics con 3 particiones, RF 3 y min ISR 2 |
| `11-dlt-lectura-invalida.txt` | Lectura con 140 %: ms-monitoreo la envía al DLT y ms-estadisticas la descarta con log |
| `12-gateway-401-sin-token.txt` | El API Gateway responde 401 a las rutas nuevas sin token |
| `13-estadisticas-sensores.jpg` | Sección *Sensores de llenado* en Estadísticas, alimentada por su propio consumer group |
| `14-usuario1-admin-kafka-403.jpg` | usuario1 (sin rol) abre *Administrar Kafka* por URL: la API responde 403 y la página no muestra datos |
| `15-usuario1-monitoreo-403.jpg` | usuario1 en *Monitoreo*: 403, requiere ENCARGADO o ADMIN |
| `16-usuario1-codigos-http.txt` | Códigos HTTP de usuario1: 200 en una ruta de lectura y 403 en las de Kafka (validación en dos capas junto al 401) |
| `17-kafka-ui-brokers.jpg` | Kafka UI (http://34.203.5.9:8089, con login): 3 brokers (4, 5, 6), controller KRaft activo, 59/59 particiones en línea y 0 réplicas fuera de sincronía |
| `18-kafka-ui-topics.jpg` | Los 3 topics `ecopunto.*` con 3 particiones y RF 3 (más `__consumer_offsets`, interno) |
| `19-kafka-ui-mensajes-key-particion-offset.jpg` | Mensajes de `ecopunto.sensores.lecturas` con key = contenedor, partición y offset |
| `20-kafka-ui-consumer-groups.jpg` | Los 3 consumer groups con 3 miembros cada uno |
| `21-kafka-ui-dlt.jpg` | La lectura inválida de `PL-1-VIDRIO` en `ecopunto.sensores.lecturas.DLT` |

La caída del broker 2 (`kafka-admin.sh caida 2` / `levantar 2`) se probó en la misma EC2: el ISR bajó a 2 y los líderes se reasignaron en ~14 s, y al volver el clúster recuperó el ISR completo y los líderes preferidos en ~35 s.
