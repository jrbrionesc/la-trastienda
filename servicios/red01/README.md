# red01 — DNS y DHCP

Contenedor LXC (Debian 13) en la VLAN 10 (SERVIDORES).

| Dato | Valor |
|---|---|
| CT ID | 110 |
| IP | 192.168.10.10/24 |
| Puerta de enlace | 192.168.10.1 |
| Recursos | 1 núcleo, 512 MB RAM, 8 GB disco |

## DNS (Bind9)
- Zona interna **trastienda.internal** (fichero `bind/db.trastienda.internal`).
- Lo que no es interno se reenvía a OPNsense (`forward only` a 192.168.10.1). No se resuelve directamente contra los servidores raíz porque el operador intercepta el DNS.
- Solo responde a las redes de confianza (ACL `confiables`): servidores, mostrador, wifi de empleados, gestión y VPN. El taller y la wifi de clientes usan el DNS del firewall.

### Instalación
```bash
apt update && apt upgrade -y
apt install -y bind9 bind9-dnsutils
# copiar los ficheros de bind/ a /etc/bind/
named-checkconf
named-checkzone trastienda.internal /etc/bind/db.trastienda.internal
systemctl restart named
```

### Comprobación
```bash
dig @192.168.10.10 bd01.trastienda.internal +short   # 192.168.10.20
dig @192.168.10.10 debian.org +short                 # IPs públicas
```

Al cambiar la zona hay que **subir el número de serie** (2026120802, 03…).

## DHCP (Kea)
Pendiente.
