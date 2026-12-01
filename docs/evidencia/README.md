# Evidencia

Evidencia de cada evaluación, separada por carpeta. Ningún documento incluye tokens,
contraseñas ni secretos.

## [`ep5-ep6/`](./ep5-ep6/README.md) · Streaming con Kafka (actual)

Capturas y salidas del despliegue en AWS, con su descripción en [`ep5-ep6/README.md`](./ep5-ep6/README.md):

| Tema | Archivos |
|---|---|
| Monitoreo en vivo: lectura publicada (partición y offset), paso a crítico y aviso de ms-notificaciones | `01` a `03` |
| *Administrar Kafka* (rol `ADMIN`): brokers, crear topic, cambiar `retention.ms`, consumer groups, offsets y lag | `04` a `08` |
| Salidas de terminal: `docker compose ps`, `kafka-admin.sh topics/grupos/lag`, lectura inválida al DLT, 401 sin token | `09` a `12` |
| Estadísticas de sensores (consumer group propio) | `13` |
| usuario1 sin rol: 403 en *Administrar Kafka* y *Monitoreo*, 200 en una ruta de lectura | `14` a `16` |
| Kafka UI: brokers, topics con 3 particiones y RF 3, mensajes con key/partición/offset, consumer groups y DLT | `17` a `21` |

## [`ep3-ep4/`](./ep3-ep4/) · Mensajería con RabbitMQ (presentación anterior)

| Documento | Contenido |
|---|---|
| [`flujo-encargado.md`](./ep3-ep4/flujo-encargado.md) | Recorrido en producción con login real: crear reporte, pasar a revisión, ticket, resolver y estadísticas, con los logs de cada mensaje |
| [`administrador-rabbitmq.md`](./ep3-ep4/administrador-rabbitmq.md) | Página *Administrar RabbitMQ* (rol `ADMIN`): topología, validación 400, crear y eliminar recursos, auditoría y 403 por rol |
| [`cluster-rabbitmq-aws.md`](./ep3-ep4/cluster-rabbitmq-aws.md) | Clúster de 2 nodos en AWS, 3 colas con DLQ, exchanges direct y topic, mensaje en la DLQ |
| [`api-gateway.md`](./ep3-ep4/api-gateway.md) | Las 12 rutas del API Gateway hacia el backend y los microservicios, authorizer JWT y CORS |
| [`pruebas-locales.md`](./ep3-ep4/pruebas-locales.md) | Matriz de 38 pruebas (EP1/EP2 + EP3) y pruebas de mensajería en el stack local, repetibles con [`pruebas-locales/`](./ep3-ep4/pruebas-locales/) |

## [`ep2/`](./ep2/) · API Gateway e IDaaS

| Documento | Contenido |
|---|---|
| [`usuario-sin-rol.md`](./ep2/usuario-sin-rol.md) | Registro de autoservicio y vista de un usuario sin rol |
| [`usuario-encargado.md`](./ep2/usuario-encargado.md) | CRUD de puntos limpios con el rol `ENCARGADO` |
| [`api-gateway-y-entra.md`](./ep2/api-gateway-y-entra.md) | Consola de AWS API Gateway y de Microsoft Entra ID |
| [`matriz-seguridad.md`](./ep2/matriz-seguridad.md) | Matriz 200/401/403 en AWS con tokens reales, repetible con [`probar-matriz.js`](./ep2/probar-matriz.js) |
