# Evidencia EP5 / EP6 · Kafka en AWS

Capturas y salidas tomadas el 01-12-2026 sobre el despliegue en AWS (EC2 backend `t3.large` con docker compose, frontend en https://ecopunto.larraguibel.dev), con la sesión del administrador.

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

La caída del broker 2 (`kafka-admin.sh caida 2` / `levantar 2`) se probó en la misma EC2: el ISR bajó a 2 y los líderes se reasignaron en ~14 s, y al volver el clúster recuperó el ISR completo y los líderes preferidos en ~35 s.
