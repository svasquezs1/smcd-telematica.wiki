# Concurrencia y Sincronización

Cómo atiende el servidor a muchos clientes a la vez sin corromper sus datos.

## Modelo de hilos

```mermaid
flowchart TB
    A["Hilo principal<br/>accept() cada 1 s"] -->|"pthread_create (detached)"| B["Hilo de conexión 1"]
    A --> C["Hilo de conexión 2"]
    A --> D["Hilo de conexión N"]
    U["Hilo UDP<br/>recvfrom()"] --> E
    M["Hilo monitor<br/>cada 1 s"] --> E
    B --> E[("Estado compartido<br/>nodos · historial · eventos<br/>protegido por UN mutex")]
    C --> E
    D --> E
```

| Hilo | Función | Qué comparte |
|---|---|---|
| Principal | Acepta conexiones TCP (con `select` de 1 s para poder apagar con `Ctrl+C`) y crea un hilo por cada una | Solo el contador de conexiones (con su propio mutex) |
| Uno por conexión TCP | Lee, valida, procesa y responde a su cliente | La tabla de estado, **solo mediante funciones del módulo `estado`** |
| UDP | Recibe toda la telemetría; descarta repetidos, atrasados o de origen no coincidente | La tabla de estado |
| Monitor | Cada segundo marca `INACTIVO` los nodos sin telemetría reciente y genera el evento | La tabla de estado |

## Por qué hilos

| Alternativa | Por qué no |
|---|---|
| Un proceso por cliente (`fork`) | No comparten memoria: compartir la tabla de estado sería complejo |
| Un solo hilo con `select`/`epoll` | Escala mejor a miles de conexiones, pero obliga a escribir cada conexión como una máquina de estados dividida en pedazos. Es lo que se hacía en la Fase 2 |
| **Un hilo por conexión (elegida)** | Código secuencial y legible, una conexión lenta no bloquea a las demás, memoria compartida |

## Condición de carrera y mutex

Una condición de carrera ocurre cuando el resultado depende del orden en que dos hilos tocan el mismo dato. Ejemplo:
dos hilos restan 1 a un contador que vale 5: ambos leen 5, ambos escriben 4, y la segunda actualización se pierde.
En este proyecto, el caso más grave sería que el hilo UDP escriba una muestra mientras un cliente la lee (lectura a medias).

La solución es un `pthread_mutex_t`: solo un hilo a la vez entra a la sección crítica.

## Decisiones de diseño

| Decisión | Razón |
|---|---|
| **Un único mutex** para toda la tabla de estado | Las secciones críticas duran microsegundos; un solo candado es más simple y no puede producir deadlock entre candados del estado |
| **Encapsulado en `estado.c`**: ningún otro archivo toca los datos | Es imposible olvidar el candado en otra parte |
| **Copiar dentro del candado, enviar fuera** | Enviar por la red es lento; un cliente lento no debe bloquear a los demás |
| **Mutex separados** para el log y el contador de conexiones | Independientes de los datos del estado |
| **Orden fijo de candados: estado → log**; el log nunca llama al estado | Sin ciclo de espera no hay deadlock |
| Cada `lock` tiene su `unlock` en todas las salidas | Un retorno sin liberar congelaría el servidor |
| Estado de cada conexión **privado** del hilo | No se comparte, no necesita candado |
| Hilos *detached*; argumentos en memoria dinámica | Se liberan solos; la siguiente conexión no sobrescribe la dirección que lee el hilo |
| `SIGPIPE` ignorado, `MSG_NOSIGNAL` | Escribir a un cliente que ya colgó no mata el servidor |
| Límite de conexiones (`SMCD_MAX_CONEXIONES`, 200) | Protege memoria y descriptores; las sobrantes reciben `SERVIDOR_OCUPADO` |

## Verificación

| Herramienta | Qué hace | Resultado |
|---|---|---|
| **ThreadSanitizer** (`-fsanitize=thread`) | Detecta accesos concurrentes peligrosos aunque no hayan causado fallos visibles | 0 reportes con 39 pruebas (modo `--rapido`, incluye 50 nodos y 20 clientes simultáneos) |
| **AddressSanitizer + UBSan** | Desbordes de memoria, uso tras liberar, comportamiento indefinido | 0 errores con 41 pruebas |
| Pruebas D1–D6 | 50 nodos a la vez, 20 clientes autenticándose a la vez, conexiones mudas, cliente lento, 200 conexiones rápidas, límite de conexiones | OK |
