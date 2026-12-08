# Matriz de conectividad (pruebas realizadas)

Pruebas hechas con el contenedor de pruebas **cli01**, cambiando su VLAN, y con el portátil conectado por **VPN**. Las capturas de cada prueba y del registro del cortafuegos están en la memoria.

| Origen | Internet (8.8.8.8) | DNS (debian.org) | Servidores (10.1) | Gestión (99.1) | Wifi clientes (40.1) | SMTP (25) |
|---|---|---|---|---|---|---|
| MOSTRADOR (20) | ✅ | ✅ | ❌ (log) | ❌ (log) | — | — |
| WIFI_EMPLEADOS (25) | ✅ | ✅ | ❌ (log) | ❌ (log) | — | ✅ |
| TALLER (30) | ✅ | ✅ | ❌ (log) | ❌ (log) | — | — |
| WIFI_CLIENTES (40) | ✅ | ✅ | ❌ (log) | ❌ (log) | — | ❌ |
| VPN (wg0) | — | — | — | ✅ | ❌ (log) | — |

✅ permitido · ❌ bloqueado · (log) aparece en el registro del cortafuegos · — no probado

**Control del SMTP:** desde la VLAN 25 el puerto 25 de un servidor de correo se abre, y desde la VLAN 40 no. Esto demuestra que el bloqueo es de la regla y no del operador.

## DNS interno (red01)
| Origen | Nombre interno (bd01.trastienda.internal) | Internet por red01 | Ping a red01 |
|---|---|---|---|
| MOSTRADOR (20) | ✅ 192.168.10.20 | ✅ | ❌ (solo se permite el 53) |

## Pendiente de probar
- SERVIDORES (10), DMZ (50) y GESTION (99), cuando estén los servidores.
- VPN → SERVIDORES / TALLER / DMZ.
- Límite de velocidad de la wifi de clientes (cuando esté el AP).
