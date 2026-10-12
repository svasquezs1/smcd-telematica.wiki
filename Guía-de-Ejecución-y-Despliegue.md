# Guía de Ejecución y Despliegue

Escenario probado: el **servidor y LDAP** corren en una máquina virtual Ubuntu (ARM); los **nodos y clientes** corren
en un Mac y se conectan por red. También funciona todo en una sola máquina usando `localhost`.

```mermaid
flowchart LR
    subgraph Mac
      N["nodos Python"]
      C["cliente admin"]
      T["pruebas"]
    end
    subgraph "VM Ubuntu"
      S["servidor C :5000 TCP+UDP"]
      L[("OpenLDAP :389")]
    end
    N -->|"TCP + UDP"| S
    C -->|TCP| S
    T --> S
    S --> L
```

## 1. En la VM (una vez)

```bash
sudo apt install gcc make libldap2-dev slapd ldap-utils python3
cd ~/smcd-telematica
sudo ./ldap/setup_ldap.sh
hostname -I            # anotar la IP de la VM (si es dinámica puede cambiar)
```

Comprobar LDAP:

```bash
ldapwhoami -x -H ldap://localhost -D "uid=admin1,ou=people,dc=smcd,dc=local" -w admin123
```

## 2. Compilar y probar en la VM

```bash
cd ~/smcd-telematica/server
make clean && make
make test               # 34 / 34
```

## 3. Arrancar el servidor (ventana propia, queda ejecutándose)

```bash
cd ~/smcd-telematica/server
./servidor 5000 s.log
```

## 4. Desde el Mac

Comprobar alcance y luego lanzar los programas, usando la IP (o el nombre) de la VM:

```bash
nc -vz <IP_VM> 5000                                    # conexión TCP de prueba
python3 nodo/nodo.py <IP_VM> 5000 sensor-01 --tipo iot
python3 cliente/cliente_admin.py <IP_VM> 5000 admin1
python3 pruebas/pruebas_fase3.py <IP_VM> 5000          # suite de integración
```

## 5. Pruebas especiales (en la VM + Mac)

| Prueba | Preparación | Comando en el Mac |
|---|---|---|
| **D6** límite de conexiones | Arrancar el servidor con `SMCD_MAX_CONEXIONES=10 ./servidor 5000 s.log` | `pruebas_fase3.py <IP_VM> 5000 --solo D6 --max-conexiones 10` |
| **C10** LDAP caído | `sudo systemctl stop slapd` y servidor normal; **después** `sudo systemctl start slapd` | `pruebas_fase3.py <IP_VM> 5000 --solo C10 --ldap-caido` |
| Resiliencia | Cerrar el servidor; la prueba arranca el suyo | En la VM: `python3 pruebas/prueba_resiliencia.py` |

## 6. Problemas frecuentes

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| `No route to host` desde el Mac | Permiso de *Red local* de macOS para Terminal/VS Code, VM apagada o IP nueva | Revisar el permiso, `ping <IP_VM>`, `hostname -I` en la VM |
| `Connection refused` | Servidor no está corriendo o puerto distinto | Revisar la ventana del servidor; `ss -tulpn \| grep 5000` |
| `Address already in use` | Quedó otro servidor activo | `pkill -x servidor` |
| Autenticación siempre falla | `slapd` apagado o sin usuarios | `systemctl status slapd`; repetir `setup_ldap.sh` |
| `SERVIDOR_OCUPADO` en todo | Quedó arrancado con `SMCD_MAX_CONEXIONES` bajo | Reiniciar el servidor sin esa variable |
| Nodo "reintentando" | Servidor apagado o dirección errónea | Es normal: se registra solo al volver |
