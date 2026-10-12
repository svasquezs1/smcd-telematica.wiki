# Especificación del Protocolo NMP (Node Monitoring Protocol)

## Visión general

NMP es el protocolo de capa de aplicación diseñado para este proyecto. Opera sobre TCP y UDP según el tipo de mensaje
(ver [[Análisis TCP vs UDP]]), bajo un modelo cliente-servidor con dos tipos de cliente: **nodos** y **clientes de
administración**. Nodos y clientes nunca hablan directamente: todo pasa por el servidor.

Esta es la versión **final** de la especificación (Fase 3). Cada regla descrita aquí está implementada en
`server/protocolo.c` y `server/servidor.c`, y verificada por la suite de pruebas (ver [[Fase de Desarrollo y Pruebas]]).

## Formato de mensaje

Formato basado en texto plano, tipo cabecera HTTP simplificada:

```
NMP/1.0
TYPE:<código_de_mensaje>
ID:<identificador_de_mensaje>
FROM:<id_nodo_o_usuario>
LEN:<longitud_del_payload_en_bytes>
<línea en blanco>
<payload>
```

| Campo | Descripción | Validación en el servidor |
|---|---|---|
| `NMP/1.0` | Primera línea, versión del protocolo | Debe ser exactamente `NMP/1.0` |
| `TYPE` | Entero que identifica la primitiva (1–10) | Entero ≥ 0; si no está en 1–10 → `TIPO_DESCONOCIDO` |
| `ID` | Identificador del mensaje; correlaciona petición/respuesta y detecta duplicados | Entero ≥ 0 |
| `FROM` | Identificador del nodo o del usuario autenticado | Solo `A-Z a-z 0-9 . _ -`, de 1 a 63 caracteres |
| `LEN` | Longitud exacta del payload en bytes (resuelve el *framing* en TCP) | 0 ≤ LEN < 8192 y debe coincidir con los bytes recibidos |

Todos los campos son obligatorios. Las líneas de cabecera desconocidas se ignoran (máximo 16 líneas, 255 caracteres
cada una). Las **respuestas del servidor repiten el `ID` de la petición** que responden (`FROM:servidor`).

### Sintaxis del payload

El payload es una lista de pares `clave=valor` separados por `;`:

```
temp=23.5;bateria=97.4;humedad=54.6
```

- **Clave:** letras, números y `_`.
- **Valor:** codificado con **`%XX`** (como en una URL). Los caracteres `;`, `=`, `%`, espacios y de control **deben**
  codificarse: `;`→`%3B`, `=`→`%3D`, `%`→`%25`, espacio→`%20`. Así una contraseña como `a;b=c%` viaja sin ambigüedad:
  `password=a%3Bb%3Dc%25`.
- Ejemplo corregido respecto a la Fase 1: `tipo=cpu;valor=87.5;unidad=%25`.
- Sin segmentos vacíos (`a=1;;b=2` es inválido), sin `;` final, sin caracteres de control sin codificar.
- Las respuestas a consultas (`QUERY_RESP`) usan además líneas separadas por `\n` (ver más abajo); eso es posible
  porque `LEN` delimita el payload.

## Primitivas del servicio

| Código | Nombre | Sentido | Transporte | Descripción |
|---|---|---|---|---|
| 1 | `REG_REQ` | Nodo → Servidor | TCP | Solicitud de registro de un nodo nuevo. |
| 2 | `REG_ACK` | Servidor → Nodo | TCP | Confirmación de registro. |
| 3 | `TELEMETRY` | Nodo → Servidor | UDP | Reporte periódico de estado/métricas. |
| 4 | `EVENT_REQ` | Nodo → Servidor | TCP | Notificación de evento crítico. |
| 5 | `EVENT_ACK` | Servidor → Nodo | TCP | Confirmación de recepción del evento. |
| 6 | `AUTH_REQ` | Cliente → Servidor | TCP | Solicitud de autenticación, validada contra LDAP. |
| 7 | `AUTH_ACK` | Servidor → Cliente | TCP | Resultado de autenticación (éxito + perfil + sesión / rechazo). |
| 8 | `QUERY_REQ` | Cliente → Servidor | TCP | Consulta de estado instantáneo o histórico. |
| 9 | `QUERY_RESP` | Servidor → Cliente | TCP | Resultado de la consulta. |
| 10 | `ERROR` | Servidor → Nodo/Cliente | Canal TCP donde ocurrió | Reporte de error. |

## Formato de cada mensaje

### `REG_REQ` / `REG_ACK` — registro de un nodo

| | Payload |
|---|---|
| `REG_REQ` | `tipo=<iot\|red\|servidor>` — `FROM` es el id del nodo |
| `REG_ACK` | `resultado=ok;sesion=<número>` |

Si el registro no es posible, el servidor responde `ERROR` (`PARAMETRO_INVALIDO` o `TABLA_LLENA`) en lugar de `REG_ACK`.
Si el nodo ya estaba registrado y conectado (reconexión antes de que el servidor detecte la caída), **la nueva conexión
reemplaza a la anterior**; cerrar la conexión vieja después no marca al nodo como caído.

### `TELEMETRY` — métricas periódicas (UDP)

Payload: métricas libres como pares `clave=valor`, no vacío y de menos de 256 bytes. Ejemplos:
`temp=23.0;bateria=97.4;humedad=54.6` (IoT) o `cpu=7.9;mem=47.6;latencia_ms=50.3` (red).

**No tiene respuesta** (*fire-and-forget*). El servidor la descarta (y lo registra en el log) si: el nodo no está
registrado, la IP de origen no coincide con la IP desde la que el nodo se registró, el `ID` no es mayor que el último
aceptado de ese nodo (repetida o desordenada), el formato es inválido, o el payload es vacío/demasiado grande.

### `EVENT_REQ` / `EVENT_ACK` — eventos críticos

| | Payload |
|---|---|
| `EVENT_REQ` | `tipo=<texto>` obligatorio; recomendados `severidad`, `metrica`, `valor`, `umbral`. Menos de 256 bytes |
| `EVENT_ACK` | `resultado=ok` — o `resultado=ok;duplicado=1` si el servidor ya tenía ese evento |

`FROM` debe ser el id con el que la conexión se registró (si no: `IDENTIDAD_INVALIDA`). El `EVENT_ACK` repite el `ID`.

### `AUTH_REQ` / `AUTH_ACK` — autenticación del cliente

| | Payload |
|---|---|
| `AUTH_REQ` | `usuario=<u>;password=<p>` — `FROM` debe ser igual a `usuario` |
| `AUTH_ACK` (éxito) | `resultado=ok;perfil=<admin\|viewer>;sesion=<16 caracteres hexadecimales>` |
| `AUTH_ACK` (rechazo) | `resultado=rechazo;motivo=credenciales_invalidas` |

Usuario inexistente, contraseña incorrecta y contraseña vacía producen **exactamente la misma respuesta** (para no
revelar qué usuarios existen). Si el servicio LDAP no responde: `ERROR` con `SERVICIO_AUTH_NO_DISPONIBLE`.

### `QUERY_REQ` / `QUERY_RESP` — consultas

`QUERY_REQ`: `sesion=<token>;consulta=<tipo>[;nodo=<id>][;n=<1..10>]`. El `token` es el recibido en `AUTH_ACK`.

| `consulta` | Parámetros | Perfil requerido | Contenido de la respuesta |
|---|---|---|---|
| `estado` | — | viewer, admin | Una línea por nodo con su último estado |
| `historial` | `nodo` (obligatorio), `n` (opcional, 1–10, por defecto 10) | viewer, admin | Las últimas `n` muestras de telemetría del nodo |
| `eventos` | — | **admin** | Hasta 50 eventos recientes (de nodos y del propio servidor) |

`QUERY_RESP`: la primera línea es la cabecera `resultado=ok;consulta=<tipo>;registros=<N>`, seguida de `N` líneas con
el formato **`meta|datos`** (más reciente primero):

```
resultado=ok;consulta=estado;registros=2
nodo=sensor-01;tipo=iot;estado=ACTIVO;visto_hace=1;eventos=1|temp=23.0;bateria=97.4;humedad=54.6
nodo=router-01;tipo=red;estado=INACTIVO;visto_hace=18;eventos=0|cpu=7.9;mem=47.6;latencia_ms=50.3
```

| Consulta | Campos de `meta` (antes de `\|`) | `datos` (después de `\|`) |
|---|---|---|
| `estado` | `nodo`, `tipo`, `estado` (`ACTIVO`/`INACTIVO`/`DESCONECTADO`), `visto_hace` (segundos), `eventos` (cantidad) | Última telemetría |
| `historial` | `ts` (hora Unix), `hace` (segundos) | Métricas de esa muestra |
| `eventos` | `ts`, `hace`, `nodo` | Payload del evento (`tipo`, `severidad`, …) |

El servidor conserva **10 muestras por nodo** (el enunciado exige al menos 5), 50 eventos y hasta 100 nodos.

### `ERROR`

Payload: `codigo=<CÓDIGO>;detalle=<texto>`. El `ID` es el del mensaje que provocó el error (0 si el mensaje no pudo
ni interpretarse).

| Código | Cuándo ocurre | ¿Cierra la conexión? |
|---|---|---|
| `FORMATO_INVALIDO` | Versión, cabecera, `FROM` o `LEN` incorrectos; mensaje incompleto | **Sí** (el flujo TCP queda desincronizado) |
| `TIPO_DESCONOCIDO` | `TYPE` fuera de 1–10 | No |
| `FUERA_DE_SECUENCIA` | Mensaje válido pero no permitido en el estado actual (p. ej. `REG_REQ` repetido, `TELEMETRY` por TCP) | No |
| `PARAMETRO_INVALIDO` | Payload mal formado o faltan/sobran campos o valores | No |
| `NO_REGISTRADO` | `EVENT_REQ` antes de `REG_REQ`, o sesión de nodo ya no válida | Solo si la sesión ya no es válida |
| `NO_AUTENTICADO` | `QUERY_REQ` antes de `AUTH_REQ` | No |
| `IDENTIDAD_INVALIDA` | `FROM` no coincide con la identidad de la sesión | No |
| `SESION_INVALIDA` | Token de sesión incorrecto en `QUERY_REQ` | No |
| `ACCESO_DENEGADO` | El perfil del usuario no permite la consulta | No |
| `NODO_DESCONOCIDO` | Historial de un nodo que no existe | No |
| `SERVICIO_AUTH_NO_DISPONIBLE` | LDAP caído, sin red o nombre sin resolver | No |
| `SERVIDOR_OCUPADO` | Se alcanzó el máximo de conexiones simultáneas | **Sí** |
| `TIMEOUT` | La conexión no se identificó a tiempo | **Sí** |
| `TABLA_LLENA` | No caben más nodos | **Sí** |
| `ERROR_INTERNO` | Fallo interno del servidor | **Sí** |

Los errores por `UDP` no se responden: solo se registran en el log del servidor.

## Reglas básicas de comunicación

1. Ningún nodo puede enviar `TELEMETRY` ni `EVENT_REQ` antes de completar un `REG_REQ` / `REG_ACK` exitoso.
2. Ningún cliente puede enviar `QUERY_REQ` antes de completar `AUTH_REQ` / `AUTH_ACK` exitoso.
3. Todo mensaje con `TYPE` inválido o con `LEN` inconsistente respecto al payload recibido genera `ERROR` y no se
   procesa.
4. `EVENT_REQ` siempre debe recibir un `EVENT_ACK` correlacionado por `ID`; si el nodo no lo recibe en 5 s, lo
   **reenvía con el mismo `ID`** (hasta 3 veces). El servidor reconoce el duplicado: lo confirma otra vez pero no lo
   guarda dos veces.
5. `TELEMETRY` no espera respuesta explícita del servidor (UDP, *fire-and-forget*).
6. El servidor identifica cada conexión/paquete con **IP:puerto de origen** para el logging, independientemente del
   `FROM` declarado en el mensaje. Tanto las peticiones recibidas (`<--`) como las respuestas enviadas (`-->`) se
   registran en consola y en el archivo de logs.
7. Después de autenticarse o registrarse, el `FROM` de todos los mensajes de esa conexión debe coincidir con la
   identidad de la sesión.
8. Las contraseñas **nunca** se escriben en el log (se enmascaran como `password=****`).

## Temporizadores

| Temporizador | Valor | Qué ocurre al vencer |
|---|---|---|
| Identificarse tras conectar (`REG_REQ` o `AUTH_REQ`) | 10 s | `ERROR TIMEOUT` y cierre |
| Lectura de un mensaje ya iniciado (cliente lento) | 10 s | `ERROR FORMATO_INVALIDO` y cierre |
| Inactividad de un cliente de administración | 300 s | Cierre de la conexión |
| Un nodo sin enviar telemetría | `SMCD_TIMEOUT_NODO` (15 s) | El nodo pasa a `INACTIVO` y se genera un evento; vuelve a `ACTIVO` al reportar |
| Pares TCP muertos (*keepalive*) | 30 s + 3 sondeos cada 10 s | Se detecta la caída y el nodo pasa a `DESCONECTADO` |
| `EVENT_ACK` esperado por el nodo | 5 s, 3 intentos | El nodo asume la conexión caída y reconecta |
| Reconexión del nodo | 1, 2, 4, 8, 15 s (tope) | Reintenta registrarse sin terminar |
| Operaciones LDAP | 5 s | `SERVICIO_AUTH_NO_DISPONIBLE` |
| Intentos de autenticación por conexión | 3 | Cierre de la conexión |
| Errores consecutivos por conexión | 5 | Cierre de la conexión |

## Detección de duplicados y pérdida

- **`TELEMETRY` (UDP):** el `ID` crece con cada mensaje del nodo. El servidor solo acepta un `ID` mayor que el último
  aceptado: una copia repetida o un datagrama que llegó tarde se descarta. Si se pierde un datagrama no hay
  retransmisión: la siguiente muestra lo reemplaza.
- **`EVENT_REQ` (TCP):** el servidor recuerda los últimos 16 `ID` de eventos por nodo. Un `ID` repetido se responde con
  `EVENT_ACK` (`duplicado=1`) sin guardarlo de nuevo.
- Al **registrarse de nuevo**, un nodo reinicia su contador de `ID`, por lo que el servidor olvida los `ID` previos de
  ese nodo.

## Perfiles de usuario

El perfil se obtiene de LDAP al autenticar (ver [[Autenticación]]) y se aplica en cada consulta:
`viewer` puede consultar `estado` e `historial`; `admin` además puede consultar `eventos`.
