# Especificación del Protocolo NMP (Node Monitoring Protocol)
 
## Visión general
 
NMP es el protocolo de capa de aplicación diseñado para este proyecto. Opera
sobre TCP y UDP según el tipo de mensaje (ver [[Análisis TCP vs UDP]]), bajo un
modelo cliente-servidor con dos tipos de cliente: nodos y clientes de
administración.
 
## Formato de mensaje
 
Formato basado en texto plano, tipo cabecera HTTP simplificada:
 
```
NMP/1.0
TYPE:<código_de_mensaje>
ID:<identificador_de_mensaje>
FROM:<id_nodo_o_usuario>
LEN:<longitud_del_payload_en_bytes>
 
<payload>
```
 
- **TYPE:** entero que identifica la primitiva.
- **ID:** identificador único de mensaje (correlación petición/respuesta y
  detección de duplicados en UDP).
- **FROM:** identificador del nodo o del usuario autenticado.
- **LEN:** longitud del payload, para resolver el framing sobre TCP.
- **payload:** formato `clave=valor` separado por `;`, ejemplo:
  `tipo=cpu;valor=87.5;unidad=%;timestamp=1725648000`
## Primitivas del servicio
 
| Código | Nombre | Sentido | Transporte | Descripción |
|---|---|---|---|---|
| 1 | `REG_REQ` | Nodo → Servidor | TCP | Solicitud de registro de un nodo nuevo. |
| 2 | `REG_ACK` | Servidor → Nodo | TCP | Confirmación de registro (éxito/rechazo). |
| 3 | `TELEMETRY` | Nodo → Servidor | UDP | Reporte periódico de estado/métricas. |
| 4 | `EVENT_REQ` | Nodo → Servidor | TCP | Notificación de evento crítico. |
| 5 | `EVENT_ACK` | Servidor → Nodo | TCP | Confirmación de recepción del evento. |
| 6 | `AUTH_REQ` | Cliente → Servidor | TCP | Solicitud de autenticación, validada contra LDAP. |
| 7 | `AUTH_ACK` | Servidor → Cliente | TCP | Resultado de autenticación (éxito + token de sesión / rechazo). |
| 8 | `QUERY_REQ` | Cliente → Servidor | TCP | Consulta de estado instantáneo o histórico. |
| 9 | `QUERY_RESP` | Servidor → Cliente | TCP | Resultado de la consulta. |
| 10 | `ERROR` | Cualquiera → Cualquiera | El del canal donde ocurrió | Reporte de error (formato inválido, nodo desconocido, sesión no autenticada, etc.). |
 
## Reglas básicas de comunicación
 
1. Ningún nodo puede enviar `TELEMETRY` ni `EVENT_REQ` antes de completar un
   `REG_REQ` / `REG_ACK` exitoso.
2. Ningún cliente puede enviar `QUERY_REQ` antes de completar `AUTH_REQ` /
   `AUTH_ACK` exitoso.
3. Todo mensaje `TYPE` inválido o con `LEN` inconsistente respecto al payload
   recibido genera `ERROR` y no se procesa.
4. `EVENT_REQ` siempre debe recibir un `EVENT_ACK` correlacionado por `ID`; si
   el nodo no lo recibe en un tiempo definido, reintenta.
5. `TELEMETRY` no espera respuesta explícita del servidor (UDP,
   *fire-and-forget*).
6. El servidor identifica cada conexión/paquete con IP:puerto de origen para
   el logging, independientemente del `FROM` declarado en el mensaje.