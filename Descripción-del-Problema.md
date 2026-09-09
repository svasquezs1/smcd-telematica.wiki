# Descripción del Problema

Una organización cuenta con una infraestructura distribuida compuesta por **nodos heterogéneos**: sensores IoT (temperatura, batería) y equipos de red / servidores (uso de CPU, disco, estado de conectividad). Cada nodo debe reportar periódicamente su estado a un **servidor central**, y notificar de forma inmediata y confiable cualquier evento crítico (falla, umbral superado, pérdida
de conectividad).

El servidor central mantiene el estado agregado de toda la infraestructura y permite que **clientes de administración** autenticados consulten esa información en tiempo real y su historial reciente.

## El reto de diseño central

No toda la información tiene los mismos requisitos:

- La **telemetría** es frecuente y tolera pérdidas ocasionales.
- Los **eventos críticos** no pueden perderse bajo ninguna circunstancia.

Esto exige decidir, mensaje por mensaje, qué transporte usar: TCP, UDP, o UDP con confiabilidad añadida en la capa de aplicación.

## Entidades participantes

| Entidad | Lenguaje | Rol |
|---|---|---|
| **Nodo** | Python | Simula un sensor IoT o un equipo de red/servidor. Se registra ante el servidor, envía telemetría periódica y reporta eventos críticos. |
| **Servidor central** | C (Sockets Berkeley) | Registra nodos, recibe telemetría y eventos, mantiene el estado de la infraestructura, autentica clientes contra LDAP, responde consultas, atiende múltiples clientes/nodos concurrentemente y registra logs. |
| **Cliente de administración** | Python | Se autentica (vía el servidor, contra LDAP), consulta el estado instantáneo de los nodos y su historial reciente (mínimo 5 registros), y visualiza la información. |
| **Servidor LDAP** | Servicio externo (ej. OpenLDAP) | Directorio centralizado de identidades. El servidor SMCD delega en él la verificación de credenciales. |

> **Restricción de comunicación:** los nodos y los clientes **nunca se hablan
> directamente**. Todo pasa por el servidor central.