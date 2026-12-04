# Evidencia EP5 / EP6 · Kafka en AWS

Capturas y salidas tomadas el 01-12-2026 sobre el despliegue en AWS (EC2 backend `t3.large` con docker compose, frontend en https://ecopunto.larraguibel.dev), con la sesión del administrador y, para los 403, la de usuario1.

Todo está a continuación, en orden; cada título enlaza al archivo original.

## Índice

1. [Monitoreo en vivo](#1-monitoreo-en-vivo) · `01` a `03`
2. [Administrar Kafka (rol ADMIN)](#2-administrar-kafka-rol-admin) · `04` a `08`
3. [Salidas de terminal en la EC2](#3-salidas-de-terminal-en-la-ec2) · `09` a `12`
4. [Estadísticas de sensores](#4-estadísticas-de-sensores) · `13`
5. [usuario1 sin rol: 403](#5-usuario1-sin-rol-403) · `14` a `16`
6. [Kafka UI](#6-kafka-ui) · `17` a `21`

## 1. Monitoreo en vivo

### [01-monitoreo-lectura-publicada.jpg](./01-monitoreo-lectura-publicada.jpg)

Lectura de 95 % publicada desde *Monitoreo*: Kafka confirma partición y offset.

![Lectura de 95 % publicada desde *Monitoreo*: Kafka confirma partición y offset](./01-monitoreo-lectura-publicada.jpg)

### [02-notificaciones-critico.log](./02-notificaciones-critico.log)

ms-notificaciones recibe el cambio a CRITICO y genera el aviso a los encargados.

```text
2026-12-01T04:37:36.595Z  INFO 1 --- [ms-notificaciones] [es-estado-0-C-1] c.d.j.e.n.m.s.EstadoContenedoresListener : [ESTADO] ecopunto.contenedores.estado-0@263 PL-3-VIDRIO CRITICO → NORMAL (8%)
2026-12-01T04:40:11.631Z  INFO 1 --- [ms-notificaciones] [es-estado-0-C-1] c.d.j.e.n.m.s.EstadoContenedoresListener : [ESTADO] ecopunto.contenedores.estado-0@279 PL-3-VIDRIO NORMAL → ALERTA (77%)
2026-12-01T04:40:41.676Z  INFO 1 --- [ms-notificaciones] [es-estado-0-C-1] c.d.j.e.n.m.s.EstadoContenedoresListener : [ESTADO] ecopunto.contenedores.estado-0@286 PL-3-VIDRIO ALERTA → CRITICO (90%)
2026-12-01T04:40:41.691Z  INFO 1 --- [ms-notificaciones] [es-estado-0-C-1] c.d.j.e.n.dominio.NotificacionService    : [NOTIFICACION] para=encargados@ecopunto.cl | asunto="Contenedor PL-3-VIDRIO en nivel crítico (90%)" | El contenedor de VIDRIO del punto limpio #3 está al 90% (promedio reciente 85%). Programar el retiro antes de que se desborde.
```

### [03-monitoreo-filtro-critico.jpg](./03-monitoreo-filtro-critico.jpg)

Contenedores en estado crítico, en rojo.

![Contenedores en estado crítico, en rojo](./03-monitoreo-filtro-critico.jpg)

## 2. Administrar Kafka (rol ADMIN)

### [04-admin-kafka-cluster.jpg](./04-admin-kafka-cluster.jpg)

*Administrar Kafka*: los 3 brokers (nodos 4–6) y los topics.

![*Administrar Kafka*: los 3 brokers (nodos 4–6) y los topics](./04-admin-kafka-cluster.jpg)

### [05-admin-kafka-topic-creado.jpg](./05-admin-kafka-topic-creado.jpg)

Topic `ecopunto.demo.ep6` creado con 3 particiones y RF 3; los topics del sistema no se pueden eliminar.

![Topic `ecopunto.demo.ep6` creado con 3 particiones y RF 3; los topics del sistema no se pueden eliminar](./05-admin-kafka-topic-creado.jpg)

### [06-admin-kafka-retention-modificada.jpg](./06-admin-kafka-retention-modificada.jpg)

Líder, réplicas e ISR por partición y `retention.ms` cambiado a 1 hora.

![Líder, réplicas e ISR por partición y `retention.ms` cambiado a 1 hora](./06-admin-kafka-retention-modificada.jpg)

### [07-admin-kafka-consumer-groups.jpg](./07-admin-kafka-consumer-groups.jpg)

Los 3 consumer groups en `STABLE`, 3 miembros cada uno y lag 0.

![Los 3 consumer groups en `STABLE`, 3 miembros cada uno y lag 0](./07-admin-kafka-consumer-groups.jpg)

### [08-admin-kafka-offsets-lag.jpg](./08-admin-kafka-offsets-lag.jpg)

Offsets confirmados, finales y lag por partición de `ecopunto-monitoreo`.

![Offsets confirmados, finales y lag por partición de `ecopunto-monitoreo`](./08-admin-kafka-offsets-lag.jpg)

## 3. Salidas de terminal en la EC2

### [09-docker-compose-ps.txt](./09-docker-compose-ps.txt)

Contenedores del stack en la EC2 (Kafka, RabbitMQ, microservicios).

```text
$ docker compose ps
NAME                          STATUS
ecopunto-backend              Up 42 minutes
ecopunto-db                   Up 48 minutes (healthy)
ecopunto-kafka-broker-1       Up 21 minutes (healthy)
ecopunto-kafka-broker-2       Up 14 minutes (healthy)
ecopunto-kafka-broker-3       Up 21 minutes (healthy)
ecopunto-kafka-controller-1   Up 21 minutes (healthy)
ecopunto-kafka-controller-2   Up 21 minutes (healthy)
ecopunto-kafka-controller-3   Up 21 minutes (healthy)
ecopunto-kafka-ui             Up 37 minutes
ecopunto-ms-estadisticas      Up 29 minutes
ecopunto-ms-kafka-admin       Up 37 minutes
ecopunto-ms-monitoreo         Up 29 minutes
ecopunto-ms-notificaciones    Up 29 minutes
ecopunto-ms-rabbit-admin      Up 42 minutes
ecopunto-ms-sensores          Up 36 minutes
ecopunto-ms-tickets           Up 42 minutes
ecopunto-rabbit1              Up 48 minutes (healthy)
ecopunto-rabbit2              Up 48 minutes (healthy)
```

### [10-kafka-topics-grupos-lag.txt](./10-kafka-topics-grupos-lag.txt)

`kafka-admin.sh topics`, `grupos` y `lag`: 3 topics con 3 particiones, RF 3 y min ISR 2.

```text
$ ./deploy/kafka-admin.sh topics
Topic: ecopunto.sensores.lecturas.DLT	TopicId: rd9lP_rrTrO3dalWDgqLvQ	PartitionCount: 3	ReplicationFactor: 3	Configs: min.insync.replicas=2,cleanup.policy=delete,retention.ms=1209600000,retention.bytes=52428800
	Topic: ecopunto.sensores.lecturas.DLT	Partition: 0	Leader: 5	Replicas: 5,6,4	Isr: 6,4,5	Elr: 	LastKnownElr: 
	Topic: ecopunto.sensores.lecturas.DLT	Partition: 1	Leader: 6	Replicas: 6,4,5	Isr: 6,4,5	Elr: 	LastKnownElr: 
	Topic: ecopunto.sensores.lecturas.DLT	Partition: 2	Leader: 4	Replicas: 4,5,6	Isr: 6,4,5	Elr: 	LastKnownElr: 
Topic: ecopunto.sensores.lecturas	TopicId: NnYMjU__RXuq_PH9B8LWYQ	PartitionCount: 3	ReplicationFactor: 3	Configs: min.insync.replicas=2,cleanup.policy=delete,retention.ms=604800000,retention.bytes=104857600
	Topic: ecopunto.sensores.lecturas	Partition: 0	Leader: 4	Replicas: 4,5,6	Isr: 6,4,5	Elr: 	LastKnownElr: 
	Topic: ecopunto.sensores.lecturas	Partition: 1	Leader: 5	Replicas: 5,6,4	Isr: 6,4,5	Elr: 	LastKnownElr: 
	Topic: ecopunto.sensores.lecturas	Partition: 2	Leader: 6	Replicas: 6,4,5	Isr: 6,4,5	Elr: 	LastKnownElr: 
Topic: ecopunto.contenedores.estado	TopicId: g-0aM_jWToWW8TlIrLxN5Q	PartitionCount: 3	ReplicationFactor: 3	Configs: min.insync.replicas=2,cleanup.policy=compact,min.cleanable.dirty.ratio=0.1,segment.ms=3600000
	Topic: ecopunto.contenedores.estado	Partition: 0	Leader: 4	Replicas: 4,5,6	Isr: 6,4,5	Elr: 	LastKnownElr: 
	Topic: ecopunto.contenedores.estado	Partition: 1	Leader: 5	Replicas: 5,6,4	Isr: 6,4,5	Elr: 	LastKnownElr: 
	Topic: ecopunto.contenedores.estado	Partition: 2	Leader: 6	Replicas: 6,4,5	Isr: 6,4,5	Elr: 	LastKnownElr: 

$ ./deploy/kafka-admin.sh grupos
GROUP                                      STATE               
ecopunto-monitoreo                         Stable              
ecopunto-estadisticas-sensores             Stable              
ecopunto-notificaciones-sensores           Stable              

$ ./deploy/kafka-admin.sh lag ecopunto-estadisticas-sensores

GROUP                          TOPIC                      PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG             CONSUMER-ID                                                                    HOST            CLIENT-ID
ecopunto-estadisticas-sensores ecopunto.sensores.lecturas 0          5358            5358            0               consumer-ecopunto-estadisticas-sensores-1-3562257e-f7fe-4e2c-8b6d-854face03936 /172.18.0.19    consumer-ecopunto-estadisticas-sensores-1
ecopunto-estadisticas-sensores ecopunto.sensores.lecturas 1          2472            2472            0               consumer-ecopunto-estadisticas-sensores-2-fbb0ef22-5371-45d7-af51-faa35e22f681 /172.18.0.19    consumer-ecopunto-estadisticas-sensores-2
ecopunto-estadisticas-sensores ecopunto.sensores.lecturas 2          3296            3296            0               consumer-ecopunto-estadisticas-sensores-3-1842b414-a6d3-4be5-bb1e-6b4d029a93d4 /172.18.0.19    consumer-ecopunto-estadisticas-sensores-3
```

### [11-dlt-lectura-invalida.txt](./11-dlt-lectura-invalida.txt)

Lectura con 140 %: ms-monitoreo la envía al DLT y ms-estadisticas la descarta con log.

```text
$ docker logs ecopunto-ms-monitoreo | grep DLT
2026-12-01T04:28:33.392Z ERROR 1 --- [ms-monitoreo] [-lecturas-0-C-1] c.d.j.e.m.mensajeria.KafkaConfig         : [DLT] ecopunto.sensores.lecturas-0@3029 key=PL-1-VIDRIO → ecopunto.sensores.lecturas.DLT | motivo: LecturaInvalidaException: nivelLlenado debe estar entre 0 y 100

$ docker logs ecopunto-ms-estadisticas | grep DESCARTADA
2026-12-01T04:28:33.401Z ERROR 1 --- [ms-estadisticas] [-lecturas-0-C-1] c.d.j.e.e.m.s.SensoresKafkaConfig        : [DESCARTADA] ecopunto.sensores.lecturas-0@3029 key=PL-1-VIDRIO | motivo: LecturaInvalidaException: nivelLlenado debe estar entre 0 y 100
```

### [12-gateway-401-sin-token.txt](./12-gateway-401-sin-token.txt)

El API Gateway responde 401 a las rutas nuevas sin token.

```text
$ curl -i https://mld2c6mojh.execute-api.us-east-1.amazonaws.com/api/kafka-admin/cluster   # sin token
HTTP/2 401 
$ ... /api/monitoreo/resumen  # sin token
HTTP/2 401 
```

## 4. Estadísticas de sensores

### [13-estadisticas-sensores.jpg](./13-estadisticas-sensores.jpg)

Sección *Sensores de llenado* en Estadísticas, alimentada por su propio consumer group.

![Sección *Sensores de llenado* en Estadísticas, alimentada por su propio consumer group](./13-estadisticas-sensores.jpg)

## 5. usuario1 sin rol: 403

### [14-usuario1-admin-kafka-403.jpg](./14-usuario1-admin-kafka-403.jpg)

usuario1 (sin rol) abre *Administrar Kafka* por URL: la API responde 403 y la página no muestra datos.

![usuario1 (sin rol) abre *Administrar Kafka* por URL: la API responde 403 y la página no muestra datos](./14-usuario1-admin-kafka-403.jpg)

### [15-usuario1-monitoreo-403.jpg](./15-usuario1-monitoreo-403.jpg)

usuario1 en *Monitoreo*: 403, requiere ENCARGADO o ADMIN.

![usuario1 en *Monitoreo*: 403, requiere ENCARGADO o ADMIN](./15-usuario1-monitoreo-403.jpg)

### [16-usuario1-codigos-http.txt](./16-usuario1-codigos-http.txt)

Códigos HTTP de usuario1: 200 en una ruta de lectura y 403 en las de Kafka (validación en dos capas junto al 401).

```text
Sesión real de usuario1@jolarraguibel.onmicrosoft.com (token válido emitido por Entra ID, sin App Role).
Códigos HTTP de las llamadas del frontend a la API (vía API Gateway), leídos desde el navegador:

/admin-kafka
  GET /api/kafka-admin/topics          403
  GET /api/kafka-admin/grupos          403

/monitoreo
  GET /api/puntos-limpios              200   ← el token es válido y pasa el Gateway
  GET /api/monitoreo/resumen           403   ← el microservicio exige ENCARGADO o ADMIN
  GET /api/monitoreo/contenedores      403

Sin token, las mismas rutas responden 401 en el Gateway (ver 12-gateway-401-sin-token.txt).
```

## 6. Kafka UI

### [17-kafka-ui-brokers.jpg](./17-kafka-ui-brokers.jpg)

Kafka UI (http://34.203.5.9:8089, con login): 3 brokers (4, 5, 6), controller KRaft activo, 59/59 particiones en línea y 0 réplicas fuera de sincronía.

![Kafka UI (http://34.203.5.9:8089, con login): 3 brokers (4, 5, 6), controller KRaft activo, 59/59 particiones en línea y 0 réplicas fuera de sincronía](./17-kafka-ui-brokers.jpg)

### [18-kafka-ui-topics.jpg](./18-kafka-ui-topics.jpg)

Los 3 topics `ecopunto.*` con 3 particiones y RF 3 (más `__consumer_offsets`, interno).

![Los 3 topics `ecopunto.*` con 3 particiones y RF 3 (más `__consumer_offsets`, interno)](./18-kafka-ui-topics.jpg)

### [19-kafka-ui-mensajes-key-particion-offset.jpg](./19-kafka-ui-mensajes-key-particion-offset.jpg)

Mensajes de `ecopunto.sensores.lecturas` con key = contenedor, partición y offset.

![Mensajes de `ecopunto.sensores.lecturas` con key = contenedor, partición y offset](./19-kafka-ui-mensajes-key-particion-offset.jpg)

### [20-kafka-ui-consumer-groups.jpg](./20-kafka-ui-consumer-groups.jpg)

Los 3 consumer groups con 3 miembros cada uno.

![Los 3 consumer groups con 3 miembros cada uno](./20-kafka-ui-consumer-groups.jpg)

### [21-kafka-ui-dlt.jpg](./21-kafka-ui-dlt.jpg)

La lectura inválida de `PL-1-VIDRIO` en `ecopunto.sensores.lecturas.DLT`.

![La lectura inválida de `PL-1-VIDRIO` en `ecopunto.sensores.lecturas.DLT`](./21-kafka-ui-dlt.jpg)

## Caída y recuperación de un broker

La caída del broker 2 (`kafka-admin.sh caida 2` / `levantar 2`) se probó en la misma EC2: el ISR bajó a 2 y los líderes se reasignaron en ~14 s, y al volver el clúster recuperó el ISR completo y los líderes preferidos en ~35 s.
