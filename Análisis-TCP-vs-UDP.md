# Análisis TCP vs UDP

## Tabla de decisión por tipo de mensaje

| Tipo de mensaje | Transporte | Justificación |
|---|---|---|
| Registro de nodo | **TCP** | Ocurre una sola vez por sesión; necesita confirmación explícita y no puede perderse. |
| Telemetría periódica (CPU, temperatura, batería...) | **UDP** | Alta frecuencia, mensajes pequeños; la pérdida ocasional es tolerable porque el siguiente reporte llega pronto. |
| Evento crítico (falla, umbral, desconexión) | **TCP** | Baja frecuencia pero criticidad alta: una pérdida puede significar no detectar una falla real. |
| Autenticación de cliente | **TCP** | Requiere intercambio fiable y en orden; no admite pérdida ni duplicación. |
| Consulta / respuesta de cliente | **TCP** | Requiere conexión estable, respuesta completa y en orden. |
| Reporte de error | **TCP** | Debe llegar de forma confiable al emisor original. |

## Conclusión

Arquitectura **híbrida TCP + UDP**:

- **TCP** para todo lo que requiere fiabilidad, orden y confirmación: registro, eventos, autenticación, consultas.
- **UDP** exclusivamente para telemetría periódica de alta frecuencia y baja criticidad individual.

No se reimplementará TCP sobre UDP. Si en fases posteriores se detecta que algún dato UDP necesita garantías mínimas (por ejemplo, detectar que un nodo dejó de reportar), se usará un mecanismo simple de **temporización en el servidor**: si no llega telemetría en *N* segundos, se marca el nodo como "posible inactivo" — no una retransmisión.