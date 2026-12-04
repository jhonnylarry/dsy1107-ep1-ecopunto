# Guion de la presentación EP6 (5–10 min)

EcoPunto · DSY1107 · Jonathan Larraguibel · enfoque: justificar cada decisión · duración objetivo: entre 9 y 10 min

Las notas del orador del `.pptx` traen la versión larga de cada diapositiva. Este guion es la versión que cabe en el tiempo.

## Antes de empezar (10 min antes)

- Inicia el laboratorio de AWS Academy y confirma que las dos EC2 están *running* (las Elastic IP no cambian).
- En una terminal, conéctate a la EC2 del backend y deja todo listo:

```bash
ssh -i ~/Downloads/labsuser.pem ec2-user@ecopunto-api.larraguibel.dev
cd ~/dsy1107-ep1-ecopunto
docker compose ps                 # 18 contenedores arriba y kafka-init en "Exited (0)"
./deploy/kafka-admin.sh estado    # 3 controllers y 3 brokers healthy
```

- Abre una segunda terminal en la misma EC2 con el log de notificaciones:

```bash
docker logs -f --since 1m ecopunto-ms-notificaciones | grep -E "ESTADO|NOTIFICACION"
```

- Pestañas del navegador, en este orden:
  1. https://ecopunto.larraguibel.dev con la sesión del **administrador** iniciada, en *Monitoreo*.
  2. https://ecopunto.larraguibel.dev/admin-kafka (misma sesión).
  3. http://34.203.5.9:8089 (Kafka UI, ya con login). Va por IP y no por el dominio: los dominios `.dev` están en la lista HSTS de los navegadores y obligan a usar HTTPS, que Kafka UI no tiene.
  4. Consola de AWS en API Gateway → `mld2c6mojh`.
  5. Entra ID → *Usuarios* y *App Roles*.
  6. Management UI de RabbitMQ en http://34.203.5.9:15672, ya con login (también por IP).
- Ventana privada con la sesión de **usuario1**, para el 403.
- Elige un contenedor que esté en NORMAL (por ejemplo `PL-3-VIDRIO`) para forzar el crítico.

## Parte 1: diapositivas (unos 5 min)

**Diapositiva 1 · Portada (10 s)**

> "Soy Jonathan Larraguibel. En esta etapa agregué streaming de eventos con Kafka a EcoPunto: sensores que informan cuánto se llena cada contenedor. Igual que la vez anterior, voy a explicar por qué tomé cada decisión."

**Diapositiva 2 · Qué agregamos (25 s)**

*Decisión: qué va por Kafka y qué se queda en RabbitMQ.*

> "Hasta ahora EcoPunto solo sabía que un contenedor estaba lleno cuando un vecino lo reportaba. Ahora cada contenedor tiene un sensor que mide cada cinco segundos. Eso es un flujo continuo de datos, y ahí Kafka calza mejor. No migré nada: reportes y tickets siguen en RabbitMQ."

**Diapositiva 3 · Por qué Kafka para las lecturas (30 s)**

*Decisión: Kafka para telemetría, RabbitMQ para tareas.*

> "La diferencia clave es que en RabbitMQ un mensaje confirmado desaparece; en Kafka queda en un log, y cada grupo de consumidores avanza a su propio ritmo. Con las mismas lecturas resuelvo el monitoreo en vivo, las estadísticas y las alertas, y un servicio nuevo puede releer la historia sin tocar el productor. Descarté que el sensor llamara por HTTP a cada servicio: lo acoplaría a todos y, si uno estuviera caído, la lectura se perdería."

**Diapositiva 4 · Arquitectura (35 s)**

*Decisiones: sumar sin reemplazar, misma máquina y Kafka sin puertos públicos.*

> "Kafka se suma a la arquitectura anterior: Gateway, Entra ID, frontend y RabbitMQ siguen igual. En la EC2 del backend agregué el clúster y tres microservicios: ms-sensores produce, ms-monitoreo consume y publica el estado, y ms-kafka-admin lo administra. Subí la máquina a t3.large porque Kafka suma cerca de 1,7 GB. Los brokers no publican puertos: solo los ven los microservicios dentro de la red de docker, y se administran con login, por ms-kafka-admin o por Kafka UI."

**Diapositiva 5 · Clúster Kafka (40 s)**, una de las más importantes

*Decisiones: KRaft en vez de ZooKeeper y separar coordinación de datos.*

> "La pauta pedía tres ZooKeeper y tres brokers. Kafka 4 ya no trae ZooKeeper: su reemplazo es KRaft, que hace lo mismo dentro de Kafka. Lo conversé con el profesor y mantuve la misma forma: tres nodos que coordinan y tres que guardan datos.
>
> Los controllers votan por mayoría, así que con tres toleran la caída de uno. En los brokers, cada partición tiene un líder y dos réplicas; los productores escriben con `acks=all` y el topic exige dos réplicas al día. Si se cae un broker, se sigue escribiendo y no se pierde nada confirmado. Lo voy a mostrar en la demo."

**Diapositiva 6 · Topics (35 s)**

*Decisiones: 3 particiones, 3 réplicas y una limpieza por topic.*

> "Tres particiones porque, dentro de un grupo, cada partición la lee un solo consumidor: con tres tengo hasta tres en paralelo. Tres réplicas porque hay tres brokers: una copia en cada uno. Y la limpieza depende del uso: las lecturas son historia y se borran a los siete días; el estado se compacta, porque solo importa el último de cada contenedor; el DLT guarda catorce días para revisar errores. Los topics los crea `kafka-init` y la creación automática está apagada, así un nombre mal escrito no crea un topic por accidente."

**Diapositiva 7 · Diseño de los eventos (25 s)**

*Decisiones: key, contrato y solo cambios.*

> "La key es el id del contenedor: sus lecturas caen siempre en la misma partición y se procesan en orden. Los eventos son DTOs validados que viajan como JSON sin el nombre de la clase Java, así los servicios no comparten código. El estado se publica solo cuando cambia. Y como Kafka entrega al menos una vez, cada consumidor ignora una lectura repetida o atrasada."

**Diapositiva 8 · Flujo de una lectura (30 s)**

*Decisiones: confirmación del productor y publicar antes de guardar.*

> "El sensor publica con `acks=all` e idempotencia, y recibe la partición y el offset. Monitoreo clasifica el nivel: alerta desde 75 y crítico desde 90. Si el estado cambió, primero lo publica y después lo guarda: si se cae entre medio, el evento puede salir dos veces pero nunca se pierde, y notificaciones ya ignora repetidos. En paralelo, estadísticas lee las mismas lecturas por su cuenta."

**Diapositiva 9 · Consumer groups, offsets y lag (35 s)**, la otra muy importante

*Decisiones: un grupo por responsabilidad y un punto de partida por grupo.*

> "Los grupos me sirven para dos cosas. Para **repartir carga**: monitoreo usa tres hilos, uno por partición, y si levanto otra instancia Kafka rebalancea. Y para **separar responsabilidades**: monitoreo y estadísticas leen el mismo topic con grupos distintos y ninguno le quita mensajes al otro. El lag es lo que el grupo aún no procesa: si sube, el consumidor no da abasto o está caído. Notificaciones parte desde el final, porque un aviso de la semana pasada no le sirve al encargado."

**Diapositiva 10 · Administración de Kafka (25 s)**

*Decisiones: el mismo modelo que el administrador de RabbitMQ, con lista blanca.*

> "Igual que en la entrega anterior, la administración está en un microservicio aparte, solo para ADMIN. Crea topics, cambia su configuración, aumenta particiones, elimina y muestra los consumer groups con su lag. Solo acepta ocho configuraciones conocidas, no deja borrar los topics del sistema y las particiones solo pueden aumentar, porque reducirlas cambiaría a qué partición va cada key."

## Parte 2: demo en vivo (unos 4 min 30 s)

Pasa a la **diapositiva 11** y di: *"Ahora muestro que funciona en la nube."*

**1. Repaso de lo anterior (40 s)**

- API Gateway: rutas (ahora 19, con `/api/sensores`, `/api/monitoreo` y `/api/kafka-admin`) y el authorizer `entra-jwt`.
- Abre `https://mld2c6mojh.execute-api.us-east-1.amazonaws.com/api/monitoreo/resumen` sin sesión: **401**.
- En la ventana de **usuario1**, abre `/admin-kafka` por URL: en el inicio no tiene el enlace y, en la pestaña **Red**, las llamadas a `/api/kafka-admin` responden **403**.
- Entra ID: usuarios y App Roles. Management UI de RabbitMQ: 2 nodos y las colas quorum con su DLQ.

> "Lo de la entrega anterior sigue en pie: el Gateway rechaza sin token con 401, el microservicio rechaza sin rol con 403, y el clúster RabbitMQ sigue con sus dos nodos."

**2. Kafka UI (40 s)**

- *Brokers*: los 3 brokers (IDs 4, 5 y 6) y el controller activo.
- *Topics* → `ecopunto.sensores.lecturas`: 3 particiones, RF 3, y la pestaña *Settings* con `retention.ms` y `min.insync.replicas`.
- *Messages*: muestra la key `PL-…`, la partición y el offset.

> "Aquí están los tres brokers, y los topics con tres particiones y tres réplicas. Cada mensaje tiene como key el contenedor, y se ve en qué partición y offset quedó."

**3. Monitoreo en vivo (50 s)**

- En *Monitoreo*, muestra que las lecturas se actualizan cada 5 s.
- Publica **95 %** en `PL-3-VIDRIO`: aparece la partición y el offset, y la fila pasa a **CRÍTICO** (rojo).
- En la segunda terminal aparecen `[ESTADO] … ALERTA → CRITICO` (o `NORMAL → CRITICO`) y `[NOTIFICACION] para=encargados@ecopunto.cl`.

> "Publiqué la lectura, Kafka confirmó en qué partición quedó, monitoreo la clasificó como crítica y notificaciones avisó al encargado. Todo en un par de segundos."

- Presiona **Vaciar** para dejarlo en 0.

**4. Consumer groups y lag (35 s)**

- En *Administrar Kafka* → *Consumer groups*: los tres grupos, `Stable`, con su lag por partición.
- Abre `ecopunto-monitoreo`: offset confirmado, final y lag por partición, con el consumidor asignado a cada una.

> "Son tres grupos independientes: cada uno lleva sus propios offsets. El lag está en cero o cerca, o sea, procesan al ritmo en que llegan las lecturas."

**5. Falla controlada (1 min 10 s)**

- En la terminal:

```bash
./deploy/kafka-admin.sh invalida rango
docker logs --tail 5 ecopunto-ms-monitoreo | grep DLT
```

> "Publiqué una lectura con 140 %. Monitoreo la rechaza por validación, y como reintentar no la va a arreglar, la manda al DLT con el motivo. El consumidor sigue con la siguiente."

- Muestra el mensaje en Kafka UI, en `ecopunto.sensores.lecturas.DLT`, con los headers `kafka_dlt-*`.

- Ahora el broker:

```bash
./deploy/kafka-admin.sh caida 2
```

> "Bajé el broker 2. En unos segundos el controller eligió nuevos líderes y el ISR bajó a dos réplicas, que es el mínimo exigido. Las lecturas siguen entrando: mira Monitoreo."

```bash
./deploy/kafka-admin.sh levantar 2
```

> "Al volver, el broker se pone al día y recupera su rol de líder."

**6. Administrar (35 s)**

- En *Administrar Kafka*, crea el topic `ecopunto.demo.ep6` con 3 particiones y RF 3.
- Cambia su `retention.ms` a `3600000` (1 hora) y muestra el cambio en Kafka UI.
- Muestra que en `ecopunto.sensores.lecturas` el botón *Eliminar* está deshabilitado, porque es un topic del sistema. Elimina `ecopunto.demo.ep6`.
- Plan de reinicio de offsets (sin aplicarlo):

```bash
./deploy/kafka-admin.sh reset ecopunto-estadisticas-sensores ecopunto.sensores.lecturas -10
```

> "El reinicio de offsets solo se aplica con el grupo detenido, así que el script muestra primero el plan. Esto sirve para reprocesar después de corregir un error."

**Diapositiva 12 · Cierre (15 s)**

> "En resumen: usé Kafka para el flujo continuo y dejé RabbitMQ para las tareas; armé un clúster de tres controllers y tres brokers que tolera la caída de uno sin perder datos; separé responsabilidades con consumer groups; y los errores van al DLT sin frenar a nadie. Gracias, quedo atento a sus preguntas."

## Si algo falla durante la demo

| Síntoma | Qué hacer |
|---|---|
| Kafka UI no carga | `docker compose up -d kafka-ui`; mientras, mostrar `./deploy/kafka-admin.sh topics` |
| La página de Monitoreo no actualiza | `docker logs --tail 20 ecopunto-ms-monitoreo`; si el Gateway responde 401, volver a iniciar sesión |
| `caida` deja la terminal esperando | `Ctrl+C` y `./deploy/kafka-admin.sh estado`; luego `levantar 2` |
| Lag que no baja | `./deploy/kafka-admin.sh lag <grupo>`: mostrar qué partición está atrasada y explicarlo |

## Cobertura de la pauta EP5/EP6

| Requisito | Dónde se muestra |
|---|---|
| Docker compose con el clúster de coordinación (KRaft en vez de ZooKeeper, acordado con el profesor) y 3 brokers | Diapositiva 5 · Demo 2 (*Brokers*) · `docker compose ps` |
| Kafka UI desplegado | Demo 2 |
| Topics con 3 particiones y 3 réplicas | Diapositiva 6 · Demo 2 |
| Parámetros de los topics (retention, cleanup, particiones, RF) | Diapositiva 6 · Demo 2 (*Settings*) y Demo 6 (cambio de retention) |
| Microservicio administrador de Kafka (crear, modificar, eliminar, listar, consumer groups) | Diapositiva 10 · Demo 4 y 6 |
| Productor con DTO y serializador (key, partición, offset) | Diapositivas 7 y 8 · Demo 3 |
| Consumidores con `@KafkaListener` | Diapositivas 8 y 9 · Demo 3 (log de notificaciones) |
| Consumer groups: balanceo y grupos independientes | Diapositiva 9 · Demo 4 |
| Manejo de errores: validación, log, reintentos y DLT | Diapositivas 7 y 8 · Demo 5 |
| Alta disponibilidad | Diapositiva 5 · Demo 5 (caída del broker 2) |
| Todo lo anterior sigue funcionando (API Manager, IDaaS, nube, RabbitMQ) | Demo 1 |

La documentación técnica está en [`streaming.md`](./streaming.md) y las capturas en [`evidencia/`](./evidencia/).
