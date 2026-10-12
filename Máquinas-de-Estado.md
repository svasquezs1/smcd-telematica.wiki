# Máquinas de Estado

Versión final (Fase 3). Los estados descritos aquí corresponden al código: `sesion_tipo_t` en `server/servidor.c`
(`S_NUEVA`, `S_NODO`, `S_CLIENTE`) y `estado_nodo_t` en `server/estado.c`.

## Servidor — una conexión TCP (cada conexión tiene su hilo y su propio estado)

```mermaid
stateDiagram-v2
    [*] --> NUEVA: accept
    NUEVA --> NODO: REG_REQ valido
    NUEVA --> CLIENTE: AUTH_REQ valido y LDAP ok
    NUEVA --> [*]: 10 s sin identificarse (ERROR TIMEOUT)
    NODO --> NODO: EVENT_REQ
    CLIENTE --> CLIENTE: QUERY_REQ
    NODO --> [*]: cierre, formato invalido o 5 errores seguidos
    CLIENTE --> [*]: cierre, inactividad 300 s, formato invalido o 5 errores seguidos
```

Qué hace el servidor con cada mensaje según el estado de la conexión:

| Estado | `REG_REQ` | `AUTH_REQ` | `EVENT_REQ` | `QUERY_REQ` | Otros tipos |
|---|---|---|---|---|---|
| **NUEVA** | registra → `NODO` | autentica → `CLIENTE` | `ERROR NO_REGISTRADO` | `ERROR NO_AUTENTICADO` | `ERROR FUERA_DE_SECUENCIA` |
| **NODO** | `ERROR FUERA_DE_SECUENCIA` | `ERROR FUERA_DE_SECUENCIA` | procesa y confirma | `ERROR FUERA_DE_SECUENCIA` | `ERROR FUERA_DE_SECUENCIA` |
| **CLIENTE** | `ERROR FUERA_DE_SECUENCIA` | `ERROR FUERA_DE_SECUENCIA` | `ERROR FUERA_DE_SECUENCIA` | valida token y perfil, responde | `ERROR FUERA_DE_SECUENCIA` |

Reglas transversales (en cualquier estado):

- Mensaje con formato inválido → `ERROR FORMATO_INVALIDO` y **cierre** (el flujo TCP queda desincronizado).
- `TYPE` fuera de 1–10 → `ERROR TIPO_DESCONOCIDO`.
- En `NODO` y `CLIENTE`, un `FROM` distinto de la identidad de la sesión → `ERROR IDENTIDAD_INVALIDA`.
- Cada `ERROR` cuenta; **5 errores seguidos** cierran la conexión. Un mensaje correcto reinicia el contador.
- En `NUEVA`, tres `AUTH_REQ` rechazados cierran la conexión.

## Servidor — estado de cada nodo en la tabla compartida

```mermaid
stateDiagram-v2
    [*] --> ACTIVO: REG_REQ valido
    ACTIVO --> INACTIVO: sin telemetria mas de N segundos
    INACTIVO --> ACTIVO: llega TELEMETRY
    ACTIVO --> DESCONECTADO: se cierra la conexion TCP
    INACTIVO --> DESCONECTADO: se cierra la conexion TCP
    DESCONECTADO --> ACTIVO: REG_REQ de nuevo
```

`N` es `SMCD_TIMEOUT_NODO` (15 s por defecto). Cada transición a `INACTIVO`, `DESCONECTADO` y la recuperación generan un
**evento del servidor** (`nodo_inactivo`, `nodo_desconectado`, `nodo_recuperado`) visible para los administradores.
El historial de un nodo se conserva aunque se desconecte.

## Servidor — hilos del proceso

```
hilo principal ── accept() ──▶ crea un hilo por cada conexión TCP (NODO o CLIENTE)
hilo UDP       ── recvfrom() ─▶ valida TELEMETRY y actualiza la tabla compartida
hilo monitor   ── cada 1 s ───▶ marca INACTIVOS a los nodos que dejaron de reportar
```

Los tres tipos de hilo comparten la tabla de estado (`estado.c`), protegida con un único `mutex`.

## Nodo

```mermaid
stateDiagram-v2
    [*] --> RESOLVIENDO
    RESOLVIENDO --> CONECTANDO: nombre resuelto
    RESOLVIENDO --> ESPERANDO: fallo de DNS
    CONECTANDO --> REGISTRANDO: TCP conectado
    CONECTANDO --> ESPERANDO: conexion rechazada
    REGISTRANDO --> OPERANDO: REG_ACK ok
    REGISTRANDO --> ESPERANDO: ERROR o sin respuesta
    OPERANDO --> OPERANDO: TELEMETRY por UDP y EVENT_REQ con reintento
    OPERANDO --> ESPERANDO: conexion perdida
    ESPERANDO --> RESOLVIENDO: espera 1, 2, 4, 8 o 15 s
```

El nodo **nunca termina** por un fallo de red: pasa a `ESPERANDO` y reintenta con espera creciente.

## Cliente de administración

```mermaid
stateDiagram-v2
    [*] --> CONECTANDO
    CONECTANDO --> CONECTANDO: fallo de DNS o red, reintenta
    CONECTANDO --> AUTENTICANDO: TCP conectado
    AUTENTICANDO --> AUTENTICADO: AUTH_ACK ok
    AUTENTICANDO --> AUTENTICANDO: rechazo, hasta 3 intentos
    AUTENTICANDO --> [*]: 3 rechazos
    AUTENTICADO --> AUTENTICADO: QUERY_REQ y QUERY_RESP
    AUTENTICADO --> CONECTANDO: conexion perdida, vuelve a iniciar sesion
    AUTENTICADO --> [*]: el usuario sale
```
