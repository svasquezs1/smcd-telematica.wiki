# Errores y Temporizadores

Principio central: **nada de lo que envíe un cliente puede tumbar el servidor ni dejarlo en un estado inconsistente.**
Toda entrada se valida antes de usarse.

## Errores y respuesta del servidor

| Situación | Respuesta |
|---|---|
| Formato inválido (versión, cabecera, `FROM`, `LEN`) | `ERROR FORMATO_INVALIDO` y **se cierra la conexión** |
| Mensaje incompleto y silencio | `ERROR` a los 10 s y cierre |
| `TYPE` desconocido | `ERROR TIPO_DESCONOCIDO` |
| Parámetro faltante o inválido | `ERROR PARAMETRO_INVALIDO` |
| Mensaje en momento equivocado | `ERROR NO_AUTENTICADO` / `NO_REGISTRADO` / `FUERA_DE_SECUENCIA` |
| `FROM` distinto al de la sesión | `ERROR IDENTIDAD_INVALIDA` |
| Historial de nodo inexistente | `ERROR NODO_DESCONOCIDO` |
| Perfil sin permiso | `ERROR ACCESO_DENEGADO` |
| LDAP caído o sin respuesta | `ERROR SERVICIO_AUTH_NO_DISPONIBLE` (el servidor sigue vivo) |
| Demasiadas conexiones | `ERROR SERVIDOR_OCUPADO` |
| Conexión que no se identifica | `ERROR TIMEOUT` a los 10 s |
| 5 errores seguidos | Se cierra la conexión |
| 3 intentos de autenticación fallidos | Se cierra la conexión |
| Telemetría de nodo no registrado o con IP distinta | Se descarta y se anota en el log (UDP no responde) |

**Por qué un formato inválido cierra la conexión:** en TCP ya no se sabe dónde empieza el siguiente mensaje; seguir
leyendo sería adivinar. Los errores de *significado* no desalinean el flujo, por eso la conexión continúa.

## Temporizadores

| Reloj | Valor | Para qué |
|---|---|---|
| Identificarse tras conectar | 10 s | Evitar conexiones mudas que agoten el servidor (ataque tipo *slowloris*) |
| Completar un mensaje ya iniciado | 10 s | Un cliente que envía la mitad y se calla no bloquea su hilo |
| Cliente administrador inactivo | 300 s | Liberar sesiones olvidadas |
| Nodo sin telemetría | 15 s (`SMCD_TIMEOUT_NODO`) | Pasa a `INACTIVO` aunque su conexión siga abierta |
| *Keepalive* TCP | 30 s + 3 sondeos cada 10 s | Detectar nodos cuya máquina murió sin cerrar la conexión |
| Esperar `EVENT_ACK` (nodo) | 5 s, 3 intentos con el mismo `ID` | Reenviar si se perdió algo |
| Reconexión del nodo | 1, 2, 4, 8, 15 s | Espera creciente: no saturar un servidor que se recupera |
| Operaciones con LDAP | 5 s | Un directorio lento no congela el servidor |
| Respuesta esperada por el cliente | 10 s | Detectar un servidor que no contesta |

## Estados de un nodo

| Estado | Significado | Cómo se detecta |
|---|---|---|
| `ACTIVO` | Registrado y reportando | — |
| `INACTIVO` | Conexión abierta pero sin telemetría | Hilo monitor, por tiempo |
| `DESCONECTADO` | Conexión TCP cerrada | Inmediato (o por *keepalive* si murió sin avisar) |

## Pérdida, repetición y desorden

| Canal | Mecanismo |
|---|---|
| **UDP** (telemetría) | Cada mensaje lleva un `ID` creciente; el servidor acepta solo uno **mayor** al último. Copias y atrasados se descartan. La pérdida no se corrige: la siguiente muestra reemplaza a la perdida |
| **TCP** (eventos) | El nodo reenvía con el **mismo** `ID`; el servidor recuerda los últimos 16 `ID` por nodo. Si ya lo tenía, responde `EVENT_ACK` con `duplicado=1` sin guardarlo de nuevo (idempotencia) |
| Sesiones | Cada registro recibe un número de sesión; si un nodo reconecta, gana la conexión nueva y el cierre tardío de la vieja no lo marca como caído |
| Suplantación UDP | La IP de origen del datagrama debe coincidir con la IP de registro del nodo |

## Defensas del log

- `log_sanear` reemplaza caracteres de control por `?` para impedir **inyección en el log** (falsificar líneas).
- Los valores de `password=` se enmascaran.
- Cada línea indica `IP:puerto` y el sentido (`<--` recibido, `-->` enviado).
