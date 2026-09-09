---
## Diagrama general

```mermaid
graph TB
    subgraph Nodos
        N1["Nodo IoT #1<br/>(Python)"]
        N2["Nodo Red #2<br/>(Python)"]
    end

    subgraph "Servidor Central (C)"
        SRV["Servidor SMCD<br/>Sockets Berkeley<br/>Multihilo"]
    end

    LDAP["Servidor LDAP<br/>(Identidades)"]

    CLI["Cliente Admin<br/>(Python)"]

    N1 -->|"UDP: TELEMETRY"| SRV
    N1 <-->|"TCP: REG_REQ / EVENT_REQ"| SRV

    N2 -->|"UDP: TELEMETRY"| SRV
    N2 <-->|"TCP: REG_REQ / EVENT_REQ"| SRV

    CLI <-->|"TCP: AUTH_REQ / QUERY_REQ"| SRV

    SRV <-->|"bind (autenticación)"| LDAP

    style SRV fill:#4a90d9,stroke:#333,stroke-width:2px,color:#fff
    style LDAP fill:#e8a33d,stroke:#333,stroke-width:2px,color:#fff
    style N1 fill:#7cb342,stroke:#333,color:#fff
    style N2 fill:#7cb342,stroke:#333,color:#fff
    style CLI fill:#8e5fc9,stroke:#333,color:#fff
```

---

## Descripción de los canales

- **Nodos → Servidor:** conexión TCP persistente para registro y eventos críticos; canal UDP independiente (mismo puerto de datos, distinto socket) para telemetría periódica.
- **Servidor → LDAP:** el servidor actúa como cliente LDAP; realiza un *bind* con las credenciales que recibe del cliente para validar la autenticación, sin almacenarlas.
- **Clientes → Servidor:** conexión TCP; primero autenticación, luego consultas.

## Estrategia de concurrencia

El servidor lanza un **hilo por conexión TCP** entrante (nodo o cliente) y un **hilo dedicado** para el receptor UDP de telemetría, todos sincronizados sobre una estructura de estado compartida (tabla de nodos) protegida con mutex.

## Resolución de nombres

Ningún componente usa direcciones IP escritas directamente en el código. Todos reciben nombres de host/dominio (por parámetro o archivo de configuración) y usan `getaddrinfo()` (C) / `socket.getaddrinfo()` (Python) para resolverlos en tiempo de ejecución. Si la resolución falla, se captura la excepción, se registra en el log, y el proceso continúa activo sin finalizar.