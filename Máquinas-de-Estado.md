# Preliminares
 
---

## Nodo
 
```
DESCONECTADO ──REG_REQ enviado ──▶ ESPERANDO_REG
ESPERANDO_REG ──REG_ACK(ok) ──▶ ACTIVO
ESPERANDO_REG ──REG_ACK(rechazo) / timeout ──▶ DESCONECTADO
ACTIVO ──(loop) ──▶ envía TELEMETRY (UDP) y/o EVENT_REQ (TCP)
ACTIVO ──cierre de conexión / error ──▶ DESCONECTADO
```
 
## Cliente de administración
 
```
DESCONECTADO ──conecta + AUTH_REQ ──▶ AUTENTICANDO
AUTENTICANDO ──AUTH_ACK(ok) ──▶ AUTENTICADO
AUTENTICANDO ──AUTH_ACK(rechazo) ──▶ DESCONECTADO
AUTENTICADO ──QUERY_REQ / QUERY_RESP ──▶ AUTENTICADO (repetible)
AUTENTICADO ──cierre / timeout de sesión ──▶ DESCONECTADO
```
 
## Servidor (por hilo de conexión)
 
```
ESCUCHANDO ──accept() ──▶ CONEXIÓN_NUEVA
CONEXIÓN_NUEVA ──primer mensaje es REG_REQ ──▶ ATENDIENDO_NODO
CONEXIÓN_NUEVA ──primer mensaje es AUTH_REQ ──▶ ATENDIENDO_CLIENTE
ATENDIENDO_NODO ──procesa REG_REQ/EVENT_REQ, actualiza tabla de estado ──▶ ATENDIENDO_NODO
ATENDIENDO_CLIENTE ──valida contra LDAP, procesa QUERY_REQ ──▶ ATENDIENDO_CLIENTE
(cualquiera) ──cierre/error ──▶ hilo termina, libera recursos
```
 
> En paralelo corre un hilo único dedicado exclusivamente a `recvfrom()` sobre
> el socket UDP de telemetría, que actualiza la misma tabla de estado
> compartida.