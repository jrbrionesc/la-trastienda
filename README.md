# La Trastienda

Infraestructura IT segura para pequeñas tiendas u oficinas, pensada para una tienda de informática con servicio técnico.

## Autor
- **Alumno:** Juan Ramón Briones Cotaina
- **Centro:** CEEDCV (Centro Específico de Educación a Distancia de la Comunitat Valenciana)
- **Ciclo:** CFGS Administración de Sistemas Informáticos en Red (ASIR)
- **Módulo:** Proyecto Intermodular II
- **Curso:** 2026/2027

## Descripción
Muchas tiendas pequeñas tienen todo en la misma red: el mostrador, los equipos de clientes que se reparan en el taller y la wifi que usan los clientes. Este proyecto separa la red por zonas (VLANs), la protege con un firewall, permite el acceso remoto seguro por VPN y añade copias de seguridad y monitorización.

Todo está montado en un laboratorio virtualizado con Proxmox.

## Tecnologías
- **Virtualización:** Proxmox VE
- **Firewall y VPN:** OPNsense, WireGuard y DuckDNS
- **Servicios:** Docker, Bind9, Kea DHCP, MySQL, Samba
- **Publicación web:** Cloudflare Tunnel
- **Monitorización:** Prometheus y Grafana
- **Copias de seguridad:** estrategia 3-2-1

## Estructura del repositorio
| Carpeta | Contenido |
|---|---|
| `docs/` | Documentación y diagramas |
| `red/` | VLANs, direccionamiento y reglas del firewall |
| `scripts/` | Scripts de copias, avisos y automatización |
| `servicios/` | Ficheros Docker Compose y configuraciones |

## Estado
🚧 En desarrollo.

> Este repositorio no contiene contraseñas ni claves. Las configuraciones se publican sin datos sensibles.

## Licencia
Este proyecto se publica bajo la licencia **MIT**. Puedes usarlo, copiarlo y modificarlo, siempre que mantengas el aviso de autoría. Más detalles en el fichero `LICENSE`.
