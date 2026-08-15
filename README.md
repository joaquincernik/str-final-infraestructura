# Infraestructura del Servidor

Este repositorio contiene el **firmware que corre sobre la ESP32-CAM**. La
infraestructura del servidor, donde se reciben y almacenan los datos reportados
por el dispositivo, vive en un repositorio separado. Esta carpeta documenta qué
rol juega cada componente de esa infraestructura **visto desde el código del ESP**.

## Flujo de datos generado por la ESP

El firmware (`str.ino`, `tasks.cpp`, `mqtt.cpp`) produce tres tipos de salida:

1. **Fotos**: ante una apertura de la puerta, `HttpTask` hace un `POST` HTTP
   `multipart/form-data` (campo `file`, `photo.jpg`) a
   `https://cernikiw3.chickenkiller.com/foto` (`tasks.cpp:91-137`).
2. **Estado de puerta**: `MqttTask` publica `ABIERTA` / `CERRADA` en el tópico
   `estado-puerta` del broker `cernikiw3.chickenkiller.com:1883` (`mqtt.cpp:65-73`).
3. **Mediciones**: `AdsTask` mide tensión y corriente (RMS + EMA) y `MqttTask`
   las publica en los tópicos `tension` y `corriente` (`mqtt.cpp:75-82`).
4. **Control**: la ESP se suscribe a `foco/control` para encender/apagar un
   relé (`mqtt.cpp:12-28`).

Toda esta información llega a la infraestructura descrita abajo.

---

## Componentes y su objetivo

### Mosquitto — Broker MQTT

**Objetivo:** concentrar el tráfico MQTT de la ESP.

Es el punto de entrada de los eventos del sensor. Recibe los mensajes que publica
`MqttTask` (`estado-puerta`, `tension`, `corriente`) y los reenvía a todos los
suscriptores (Node-RED, y el propio ESP para `foco/control`).

Interpretación según el código del ESP:

- Escucha en el puerto `1883`, el mismo `MQTT_PORT` que configura `MqttTask`
  (`wifi_config.h.example:12-13`).
- El ESP se conecta con un client ID derivado de su MAC
  (`esp-xxxxxxxxxxxx`, `mqtt.cpp:40-43`), por lo que Mosquitto debe aceptar
  múltiples clientes (idealmente uno por dispositivo).
- Es un **broker público en internet** (`cernikiw3.chickenkiller.com`): el ESP
  se conecta desde la red local a través de la WAN. No requiere autenticación
  en la configuración actual (sin usuario/contraseña en el firmware).
- Debe mantenerse conectado con el ESP incluso cuando el dispositivo no publica:
  el ESP usa QoS 0 y **no retiene** el último mensaje, así que la conexión
  persistente la sostiene `MqttTask` con su loop de mantenimiento
  (`mqtt.cpp:49-61`).

### Node-RED — Orquestador / lógica de negocio

**Objetivo:** recibir, procesar, almacenar y reenviar los datos del sistema.

Es el cerebro del backend: se suscribe a los tópicos MQTT que publica la ESP y
expone el endpoint HTTP `/foto` que recibe las imágenes.

Interpretación según el código del ESP:

- **Receptor de fotos**: el `POST` que hace `HttpTask` a `/foto` termina en
  Node-RED (detrás de Nginx). Node-RED extrae el archivo del body
  `multipart/form-data` y lo guarda en **SeaweedFS**.
- **Consumidor MQTT**: se suscribe a `estado-puerta`, `tension` y `corriente`.
  Con cada evento (abrir/cerrar la puerta, nueva medición) genera un registro.
- **Persistencia**: escribe los eventos y mediciones en una base de datos
  (InfluxDB u otra) para que Grafana pueda graficar el historial.
- **Control inverso**: publica en `foco/control` para que el usuario (o una
  automatización) encienda o apague el foco a través del relé de la ESP.
- El retry de 3 intentos de `HttpTask` (`tasks.cpp:114`) significa que si
  Node-RED está caído, el ESP reintenta cada 1 s; es la única garantía de
  entrega de fotos que hay en el lado embebido.

### SeaweedFS — Almacenamiento distribuido de archivos

**Objetivo:** almacenar las fotos capturadas por la ESP.

Es el storage al que Node-RED deriva cada imagen recibida en `/foto`. Es un
sistema de archivos distribuido, escalable horizontalmente y liviano, pensado
para manejar muchos archivos pequeños (exactamente el caso de una foto JPEG por
evento).

Interpretación según el código del ESP:

- Cada foto es un JPEG de **VGA (640×480)** con calidad 12
  (`str.ino:35-36`), típicamente de decenas a ~100 KB. SeaweedFS está optimizado
  para esta clase de archivos pequeños, a diferencia de un filesystem clásico.
- La ESP captura **como máximo una foto por evento** y solo hay eventos cuando
  la puerta cambia de estado; el volumen es bajo pero impredecible (rafagas si
  la puerta se abre varias veces seguidas con >200 ms de separación por el
  debounce de `SensorTask`).
- La referencia a la foto almacenada (URL o ID) puede guardarse en la base de
  datos junto al evento de apertura, para que Grafana/el dashboard la muestren
  vinculada al estado `ABIERTA`.

### Nginx — Reverse proxy y terminación TLS

**Objetivo:** exponer los servicios hacia internet y terminar el HTTPS.

Es la puerta de entrada pública. Todo el tráfico de la ESP entra por aquí:

Interpretación según el código del ESP:

- **HTTPS obligatorio**: `HttpTask` usa `WiFiClientSecure::setInsecure()`
  (`tasks.cpp:121`) y hace el POST a `https://cernikiw3.chickenkiller.com/foto`.
  Nginx termina el TLS (certificado) y redirige la petición hacia Node-RED por
  HTTP interno. Sin un certificado válido detrás de ese dominio, la ESP no
  podría completar el POST.
- **Ruteo por path**: `/foto` se proxya a Node-RED; otros paths (dashboard,
  API) pueden ir a otros servicios internos.
- **Límites de tamaño**: como la ESP envía bodies de hasta ~100 KB
  (`head + fb->len + tail` en `tasks.cpp:101`), Nginx debe aceptar bodies de
  tamaño suficiente en `client_max_body_size`; un valor muy bajo descartaría
  las fotos.
- El puerto `1883` de Mosquitto puede también exponerse vía Nginx (stream) o
  abrirse directamente en el firewall; en la configuración actual el ESP se
  conecta directo al broker.

### Grafana — Visualización

**Objetivo:** mostrar el estado histórico del sistema en dashboards.

Es la capa de presentación: lee la base de datos que alimenta Node-RED y grafica
las series de tiempo.

Interpretación según el código del ESP:

- **Estado de puerta**: con los eventos `ABIERTA`/`CERRADA` publicados en
  `estado-puerta` se puede dibujar una línea temporal (abierta/cerrada) y la
  cantidad de aperturas por día/hora.
- **Tensión y corriente**: `AdsTask` publica una medición **cada 600 ms**
  (`ads.cpp:72`) filtrada con EMA; Grafana puede graficar la tensión de línea
  (~220 V) y el consumo del circuito, y alertar si la corriente cae a 0
  (el ESP ya descarta lecturas por debajo de 0.015 A como ruido, `ads.cpp:65`).
- **Alertas**: ante una apertura inesperada o valores fuera de rango, Grafana
  puede notificar (email, Telegram, etc.) usando los mismos datos.

---

## Diagrama de flujo completo

```
  ESP32-CAM (este repo)
     │
     ├─ POST /foto (HTTPS, multipart) ──▶ Nginx ──▶ Node-RED ──▶ SeaweedFS (fotos)
     │                                        └─────────────────▶ DB (eventos+mediciones)
     │
     └─ MQTT :1883 ──▶ Mosquitto ──▶ Node-RED ──▶ DB ──▶ Grafana (dashboards)
        (estado-puerta, tension,     └─ foco/control ──▶ (relé en la ESP)
         corriente)
```

---

## Resumen de responsabilidades

| Componente | Objetivo | Se conecta con |
|------------|----------|----------------|
| **Mosquitto** | Broker MQTT: recibe publicaciones de la ESP y las reparte a suscriptores | ESP (pub) → Node-RED (sub); Node-RED (pub) → ESP (sub, `foco/control`) |
| **Node-RED** | Lógica de negocio: recibe fotos y eventos MQTT, persiste y controla | Nginx, Mosquitto, SeaweedFS, base de datos |
| **SeaweedFS** | Almacenar las fotos JPEG enviadas por la ESP | Node-RED |
| **Nginx** | Reverse proxy + TLS: exponer `/foto` (y otros) hacia internet | ESP, Node-RED, Mosquitto |
| **Grafana** | Dashboards y alertas sobre estado, tensión y corriente | Base de datos |
