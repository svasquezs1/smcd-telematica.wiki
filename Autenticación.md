# Autenticación Centralizada

Se usará **LDAP** como directorio de identidades externo, para cumplir el requisito de no implementar un sistema de usuarios basado únicamente en archivos locales o BD propia dentro de la aplicación principal.

## Flujo de autenticación

1. El servidor **no almacena usuarios ni contraseñas** propios.
2. Al recibir `AUTH_REQ`, el servidor intenta un `ldap_bind` contra el servidor LDAP con las credenciales recibidas.
3. Si el *bind* es exitoso, el servidor responde `AUTH_ACK(ok)` con un identificador de sesión.
4. Si falla, responde `AUTH_ACK(rechazo)`.

## Justificación

Esto se apoya en contenido cubierto en el curso (estructura de directorio, DN/RDN, flujo NSS + PAM visto en la unidad de LDAP/NFS) y cumple el requisito explícito del enunciado de mantener las identidades fuera de la aplicación principal.