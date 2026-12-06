# VLANs y direccionamiento

Todas las VLANs van etiquetadas sobre el puente `vmbr1` de Proxmox (VLAN-aware) y terminan en la interfaz `vtnet1` de OPNsense (fw01). OPNsense tiene la `.1` de cada red y hace de puerta de enlace y DNS.

| VLAN | Nombre | Red | Puerta de enlace / DNS | Uso |
|---|---|---|---|---|
| 10 | SERVIDORES | 192.168.10.0/24 | 192.168.10.1 | red01, bd01, fs01, mon01 |
| 20 | MOSTRADOR | 192.168.20.0/24 | 192.168.20.1 | PC del mostrador |
| 25 | WIFI_EMPLEADOS | 192.168.25.0/24 | 192.168.25.1 | Wifi de los empleados |
| 30 | TALLER | 192.168.30.0/24 | 192.168.30.1 | Equipos de clientes en reparación (no confiable) |
| 40 | WIFI_CLIENTES | 192.168.40.0/24 | 192.168.40.1 | Wifi de clientes (no confiable) |
| 50 | DMZ | 192.168.50.0/24 | 192.168.50.1 | web01 (publicada con Cloudflare Tunnel) |
| 99 | GESTION | 192.168.99.0/24 | 192.168.99.1 | Web de OPNsense, switch, AP, Proxmox |
| — | VPN (wg0) | 10.10.10.0/24 | 10.10.10.1 | Clientes WireGuard |

## Dispositivos VLAN en OPNsense

| Dispositivo | Padre | Etiqueta | Interfaz asignada |
|---|---|---|---|
| vlan01 | vtnet1 | 10 | SERVIDORES (opt2) |
| vlan02 | vtnet1 | 20 | MOSTRADOR (opt3) |
| vlan03 | vtnet1 | 30 | TALLER (opt4) |
| vlan04 | vtnet1 | 40 | WIFI_CLIENTES (opt5) |
| vlan05 | vtnet1 | 50 | DMZ (opt6) |
| vlan06 | vtnet1 | 99 | GESTION (opt7) |
| vlan07 | vtnet1 | 25 | WIFI_EMPLEADOS (opt8) |

## Pendiente
- Sacar `vmbr1` al switch físico (segunda NIC) y configurar puertos troncales y de acceso.
- AP: SSID Empleados → VLAN 25 y SSID Clientes → VLAN 40, con aislamiento de clientes.
