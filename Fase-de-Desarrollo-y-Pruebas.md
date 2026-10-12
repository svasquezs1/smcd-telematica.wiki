# Fase de Desarrollo y Pruebas

Esta página resume cómo evolucionó la implementación, qué decisiones de concurrencia se tomaron y cómo se verificó
cada requisito de la Fase 3.

## Evolución del desarrollo

| Fase | Qué se construyó |
|---|---|
| **Fase 1** | Diseño: arquitectura, análisis TCP/UDP, protocolo NMP, máquinas de estado, autenticación (esta wiki) |
| **Fase 2** | Comunicación básica: servidor con `select()`, nodo y cliente funcionales, registro/telemetría/evento/consulta, logging |
| **Fase 3** | Concurrencia con hilos, estado compartido con `mutex`, autenticación LDAP real con perfiles, validación completa de errores, temporizadores, resiliencia y pruebas |

Los commits de la rama `Entrega-3` siguen este orden, uno por hito:

1. **Capa de protocolo robusta:** validación estricta, códigos de retorno distintos y 34 pruebas unitarias.
2. **Servidor concurrente:** hilo por conexión, hilo UDP, hilo monitor y estado compartido con `mutex`.
3. **Autenticación LDAP real** con perfiles y la suite de pruebas.
4. **Clientes de la Fase 3:** nodo resiliente y cliente de administración; prueba de resiliencia.
5. **Documentación:** README, script de LDAP y esta wiki.

## Decisiones de concurrencia

| Decisión | Alternativa descartada | Por qué |
|---|---|---|
| **Un hilo por conexión TCP** (`pthread`, *detached*) | `select()`/`epoll` en un solo hilo; un proceso por conexión (`fork`) | Cada hilo escribe su lógica de forma secuencial y una conexión lenta no bloquea a las demás. Los procesos no comparten memoria fácilmente; `epoll` complica el código y aporta solo con miles de conexiones |
| **Un hilo UDP dedicado** | Mezclar UDP y TCP en el mismo bucle | La telemetría llega continuamente y no debe esperar a que se atienda una consulta |
| **Un único `mutex` global** sobre la tabla de estado | Un `mutex` por nodo | Las secciones críticas son muy cortas (copiar unos bytes); un solo candado es más simple y evita *deadlocks* |
| **Estado privado por conexión** (la `sesion_t` vive en la pila del hilo) | Variables globales por conexión | No se comparte → no necesita candado |
| **Hilo monitor** que marca nodos `INACTIVOS` | Comprobar la inactividad al consultar | El estado queda correcto aunque nadie consulte, y se genera el evento en el momento |
| **Límite de conexiones simultáneas** | Sin límite | Evita agotar memoria/descriptores; las conexiones sobrantes reciben `SERVIDOR_OCUPADO` |
| **Funciones sin estado global** en el protocolo (sin `strtok`, sin `static` mutable) | — | Son seguras para llamarse desde varios hilos a la vez |

## Verificación de los requisitos de la Fase 3

El enunciado exige gestionar: *formato incorrecto, parámetros inválidos, desconexiones, nodos desconocidos,
vencimiento de timers y pérdida/duplicados de mensajes*. Cada uno tiene pruebas automáticas
(`pruebas/pruebas_fase3.py`):

| Requisito | Pruebas |
|---|---|
| Mensajes con **formato incorrecto** | A1 basura por TCP · A2 versión · A3 cabecera incompleta · A4 `FROM` inválido · A5 `LEN` fuera de rango · A6 `LEN` desfasado · A14 datagramas UDP basura |
| **Parámetros inválidos** | A7 `TYPE` desconocido · A8 `REG_REQ` sin/ con tipo inválido · A9 payload mal formado · B4 evento sin `tipo` · C9 `n` fuera de rango |
| **Secuencia** incorrecta | A10 `EVENT` sin registro / `QUERY` sin auth · A11 mensajes de servidor enviados por el cliente · B5 `REG` repetido · C8 `AUTH` repetido · A12 5 errores seguidos |
| **Desconexiones** | B9 caída abrupta de un nodo · B10 reconexión conservando historial · B11 reemplazo de sesión · prueba de resiliencia (servidor muerto con `SIGKILL`) |
| **Nodos desconocidos** | B6 telemetría de un nodo no registrado · C9 historial de un nodo inexistente |
| **Vencimiento de timers** | A13 conexión que no se identifica (10 s) · B12 nodo inactivo y recuperación · D3/D4 clientes lentos |
| **Pérdida y duplicados** | B2 `EVENT_REQ` repetido (se guarda una vez) · B7 telemetría UDP repetida o desordenada · B8 historial circular |
| **Autenticación y perfiles** | C1–C8 (credenciales, enumeración, 3 intentos, perfil `viewer` denegado, token falso, caracteres especiales, inyección de DN) · C10 LDAP caído o con nombre sin resolver |
| **Concurrencia** | D1 50 nodos simultáneos · D2 20 clientes autenticándose a la vez · D3 conexiones mudas · D4 cliente que envía byte a byte · D5 tormenta de 200 conexiones · D6 límite de conexiones |

### Resultados

| Verificación | Resultado |
|---|---|
| Pruebas unitarias de la capa de protocolo (`make test`) | 34 / 34 OK |
| Suite de integración (43 pruebas) contra servidor y OpenLDAP reales, desde el Mac | 41 OK, 0 fallos; C10 y D6 (configuración especial) OK por separado |
| **ThreadSanitizer** (`-fsanitize=thread`) con la suite en modo `--rapido` (39 pruebas) | 0 condiciones de carrera detectadas |
| **AddressSanitizer + UBSan** con la suite (41 pruebas) | 0 errores de memoria ni comportamiento indefinido |
| Resiliencia: servidor matado con `SIGKILL`, nodo y cliente | El nodo detecta la caída, reintenta, se **re-registra solo**; el cliente reconecta |
| Nodo y cliente con nombre de host inexistente (fallo de DNS) | No terminan; informan y reintentan |

Entorno de pruebas: servidor y OpenLDAP en una VM Ubuntu (ARM); nodos, clientes y la suite ejecutados desde un Mac (ver [[Guía de Ejecución y Despliegue]]).

### Cómo reproducirlo

```bash
sudo ./ldap/setup_ldap.sh                       # LDAP (una vez)
cd server && make && make test                  # compila y corre las pruebas unitarias
SMCD_TIMEOUT_NODO=5 ./servidor 5000 s.log &     # servidor
python3 ../pruebas/pruebas_fase3.py localhost 5000 --timeout-nodo 5
python3 ../pruebas/prueba_resiliencia.py        # arranca su propio servidor en otro puerto
```

## Limitaciones conocidas

- **Sin cifrado:** NMP viaja en texto plano y el *bind* LDAP también (ver [[Autenticación]]).
- **Estado en memoria:** al reiniciar el servidor se pierden historial y eventos; los nodos se re-registran solos.
- **Los nodos no se autentican:** se identifican por `id` + IP de origen; la telemetría UDP no está firmada.
- **Tabla de nodos sin purga:** máximo 100 nodos distintos mientras el servidor esté encendido.
- **Eventos duplicados tras reconectar:** al re-registrarse se reinicia la memoria de `ID` de eventos, por lo que un
  evento reenviado justo después de una reconexión podría guardarse dos veces.
- **Escalabilidad:** un hilo por conexión funciona bien con cientos de conexiones; para decenas de miles se usaría `epoll`.
