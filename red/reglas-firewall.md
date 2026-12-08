# Reglas del cortafuegos (OPNsense)

Política por defecto: **todo bloqueado** salvo lo que se permite expresamente. Las reglas se evalúan de arriba abajo y gana la primera que coincide.

Alias usados:
- **REDES_PRIVADAS** = `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- **RED01** = `192.168.10.10` (servidor DNS y DHCP).

## MOSTRADOR (20) y WIFI_EMPLEADOS (25)
| # | Acción | Protocolo | Origen | Destino | Puerto | Log | Descripción |
|---|---|---|---|---|---|---|---|
| 1 | Permitir | TCP/UDP | red de la VLAN | RED01 | 53 | No | DNS a red01 |
| 2 | Bloquear | any | red de la VLAN | REDES_PRIVADAS | any | **Sí** | Bloquear redes internas |
| 3 | Permitir | any | red de la VLAN | any | any | No | Salida a Internet |

Cuando estén los servidores se añadirá encima de la regla 2 el acceso a fs01 (SMB 445).

## SERVIDORES (10)
| # | Acción | Protocolo | Origen | Destino | Puerto | Log | Descripción |
|---|---|---|---|---|---|---|---|
| 1 | Permitir | TCP/UDP | SERVIDORES net | dirección SERVIDORES | 53 | No | DNS al firewall |
| 2 | Bloquear | any | SERVIDORES net | REDES_PRIVADAS | any | **Sí** | Bloquear redes internas |
| 3 | Permitir | any | SERVIDORES net | any | any | No | Salida a Internet |

La regla 2 solo afecta a lo que los servidores **inician**; las respuestas a otras VLANs (por ejemplo, el DNS) pasan porque el cortafuegos guarda el estado de la conexión.

## TALLER (30) y WIFI_CLIENTES (40)
| # | Acción | Protocolo | Origen | Destino | Puerto | Log | Descripción |
|---|---|---|---|---|---|---|---|
| 1 | Permitir | TCP/UDP | red de la VLAN | dirección de la VLAN | 53 | No | DNS al firewall |
| 2 | Bloquear | any | red de la VLAN | REDES_PRIVADAS | any | **Sí** | Bloquear redes internas |
| 3 | Bloquear | TCP | red de la VLAN | any | 25 (SMTP) | **Sí** | Bloquear SMTP |
| 4 | Permitir | any | red de la VLAN | any | any | No | Salida a Internet |

### Límite de ancho de banda (Moldeador) — WIFI_CLIENTES
| Tubería | Ancho de banda | Regla |
|---|---|---|
| Wifi clientes bajada | 20 Mbit/s | destino 192.168.40.0/24, dirección salida |
| Wifi clientes subida | 5 Mbit/s | origen 192.168.40.0/24, dirección entrada |

## wg0 (VPN WireGuard)
| # | Acción | Origen | Destino | Log | Descripción |
|---|---|---|---|---|---|
| 1 | Permitir | wg0 net | GESTION net | No | VPN a gestión |
| 2 | Permitir | wg0 net | SERVIDORES net | No | VPN a servidores |
| 3 | Permitir | wg0 net | TALLER net | No | VPN a taller (soporte) |
| 4 | Permitir | wg0 net | DMZ net | No | VPN a DMZ (web01) |
| 5 | Bloquear | wg0 net | any | **Sí** | Bloquear resto por VPN |

La regla provisional "todo permitido" queda **desactivada**.

## WAN
| # | Acción | Protocolo | Destino | Puerto | Descripción |
|---|---|---|---|---|---|
| 1 | Permitir | UDP | dirección WAN | 51820 | Entrada VPN WireGuard |

La regla temporal de acceso web desde la WAN se ha **eliminado**.

## Administración
- La web de OPNsense **solo escucha en GESTION** (https://192.168.99.1).
- Acceso desde fuera: VPN WireGuard. Acceso de emergencia: consola de fw01 en Proxmox (Proxmox accesible por Tailscale).
- Snapshot de fw01 antes de cada cambio importante y copia cifrada de la configuración fuera del repositorio.
