# Autenticación Centralizada

Se usa **LDAP** (OpenLDAP) como directorio de identidades externo, para cumplir el requisito de no implementar un
sistema de usuarios basado en archivos locales o base de datos propia dentro de la aplicación principal. El servidor
**no almacena usuarios ni contraseñas**: delega toda la verificación en el directorio.

## Flujo de autenticación

1. El cliente envía `AUTH_REQ` con `usuario` y `password`.
2. El servidor construye el DN del usuario: `uid=<usuario>,ou=people,dc=smcd,dc=local`.
3. Hace un `bind` simple contra LDAP con ese DN y la contraseña recibida (`ldap_sasl_bind_s`, de `libldap`).
4. Si el *bind* es exitoso, el usuario queda **autenticado**. El servidor lee de su propia entrada el atributo
   `employeeType` para obtener su **perfil** y responde `AUTH_ACK(ok)` con el perfil y un **token de sesión**
   aleatorio (8 bytes de `/dev/urandom`, en hexadecimal).
5. Si el *bind* falla, responde `AUTH_ACK(rechazo)`. Tras 3 rechazos en una conexión, el servidor la cierra.
6. Cada `QUERY_REQ` debe incluir el token de sesión; un token incorrecto produce `SESION_INVALIDA`.

```
Cliente ──AUTH_REQ──▶ Servidor ──bind(uid=admin1,...)──▶ LDAP
Cliente ◀─AUTH_ACK(perfil, sesion)── Servidor ◀──resultado + employeeType── LDAP
```

## Autenticación vs. autorización: perfiles

| Concepto | Pregunta que responde | En SMCD |
|---|---|---|
| **Autenticación** | ¿Quién eres? | El *bind* a LDAP con tu contraseña |
| **Autorización** | ¿Qué puedes hacer? | El perfil (`employeeType`) que se aplica en cada consulta |

| Perfil | `estado` | `historial` | `eventos` |
|---|---|---|---|
| `viewer` | ✅ | ✅ | ❌ `ACCESO_DENEGADO` |
| `admin` | ✅ | ✅ | ✅ |

Si el usuario no tiene `employeeType` (o tiene un valor desconocido), se le asigna el perfil de **menor privilegio**
(`viewer`). Cambiar el perfil de una persona solo requiere editar su entrada en LDAP; el servidor no se modifica.

## Árbol del directorio

```
dc=smcd,dc=local
└── ou=people
    ├── uid=admin1    (employeeType: admin)
    └── uid=viewer1   (employeeType: viewer)
```

Se instala con `sudo ./ldap/setup_ldap.sh` (usa `ldap/usuarios.ldif`).

## Defensas implementadas

| Riesgo | Defensa |
|---|---|
| **Inyección en el DN** (`usuario=admin1,ou=otro`) | El nombre de usuario solo admite `A-Z a-z 0-9 . _ -`; además `FROM` debe coincidir con `usuario` |
| **Bind sin autenticar** (clave vacía: muchos LDAP lo aceptan como acceso anónimo) | Una contraseña vacía se rechaza **antes** de contactar a LDAP |
| **Enumeración de usuarios** | Usuario inexistente, clave incorrecta y clave vacía devuelven exactamente el mismo rechazo |
| **Fuerza bruta en una conexión** | Máximo 3 intentos por conexión |
| **Contraseña en los logs** | Se enmascara (`password=****`) antes de escribir en consola o archivo |
| **Contraseña con `;`, `=` o `%`** | Los valores del payload van codificados con `%XX`; no pueden alterar la estructura del mensaje |
| **Suplantación de identidad en la sesión** | Token aleatorio por sesión + `FROM` fijo para toda la conexión |
| **LDAP lento o caído** | Timeouts de 5 s; el servidor responde `SERVICIO_AUTH_NO_DISPONIBLE` y **sigue funcionando** (los nodos no dependen de LDAP) |
| **Nombre del servidor LDAP no resoluble** | Se trata igual que un LDAP caído; sin IPs codificadas (`SMCD_LDAP_URI` admite un nombre de host) |

## Limitaciones (a mejorar en un despliegue real)

- La contraseña viaja **sin cifrar** entre cliente y servidor (NMP sobre TCP plano) y entre servidor y LDAP (`ldap://`).
  Se resolvería con TLS en NMP y `ldaps://` o *StartTLS* hacia LDAP.
- Las contraseñas de prueba están en texto plano en `usuarios.ldif`; un LDAP real las guardaría con *hash* (`{SSHA}`).
- Los **nodos no se autentican** (se identifican por su `id` y su IP de origen): el enunciado pide autenticación para los
  clientes de administración.

## Justificación

Esto se apoya en contenido cubierto en el curso (estructura de directorio, DN/RDN, flujo NSS + PAM visto en la unidad
de LDAP/NFS) y cumple el requisito explícito del enunciado de mantener las identidades fuera de la aplicación principal.
