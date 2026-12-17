# 01 — Plan de Red, Inventario y Matriz de Firewall

> **Sistema Operativo de referencia:** Debian 13 (Trixie)  
> **Dominios de ejemplo:** `cloud.empresa.local` (Nextcloud) / `office.empresa.local` (Collabora Online)

---

## 1. Segmentación de Red (VLANs)

La arquitectura se divide en **4 VLANs aisladas** bajo una política estricta de *Default Deny* (todo tráfico inter-VLAN no autorizado explícitamente queda bloqueado):

| VLAN | ID | Subred (Ejemplo) | Propósito y Nivel de Confianza |
------------------------------------------------------------------------------------------------
| **VLAN Prod (DMZ)** | `100` | `10.10.10.0/24` | Capa de borde expuesta a clientes/Internet. Terminación TLS y balanceo inverso. |
| **VLAN SI (Serv. Internos)** | `1000` | `10.10.20.0/24` | Capa de aplicación, caché/sesiones, edición colaborativa y árbitro Galera. |
| **VLAN DB** | `200` | `10.10.30.0/24` | Capa de persistencia relacional aislada (proxies de BD y clúster Galera). |
| **VLAN Storage (Admin)** | `300` | `10.10.40.0/24` | Red dedicada de almacenamiento para datos de usuarios (`SDU`). |

---

## 2. Inventario de Nodos y VIPs

### VLAN Prod (DMZ) — `10.10.10.0/24`
| Hostname | IP | Rol | Modo HA |
------------------------------------------------------------------------------------------------| `VIP-PROD` | `10.10.10.10` | IP Virtual de entrada HTTPS (`cloud` / `office`) | Keepalived VRRP |
| `APN1` | `10.10.10.11` | Apache Proxy Node 1 (Reverse Proxy + Balanceador) | Activo (Master) |
| `APN2` | `10.10.10.12` | Apache Proxy Node 2 (Reverse Proxy + Balanceador) | Pasivo (Backup) |

### VLAN SI (Servicios Internos) — `10.10.20.0/24`
| Hostname | IP | Rol | Alcance |
------------------------------------------------------------------------------------------------
| `ARRN1` | `10.10.20.11` | Apache RoundRobin Node 1 (Nextcloud PHP/Apache) | Lab y Empresarial |
| `ARRN2` | `10.10.20.12` | Apache RoundRobin Node 2 (Nextcloud PHP/Apache) | Lab y Empresarial |
| `NC` | `10.10.20.15` | Servidor de código fuente Nextcloud *(NFSv4 en Lab / origen de sync en Empresarial)* | Lab y Empresarial |
| `RSM` | `10.10.20.21` | Redis Server Master (+ Sentinel 1 en Empresarial) | Lab y Empresarial |
| `RSN1` | `10.10.20.22` | Redis Replica + Sentinel Node 2 | Empresarial *(opcional en Lab)* |
| `RSN2` | `10.10.20.23` | Redis Replica + Sentinel Node 3 | Empresarial *(opcional en Lab)* |
| `CN1` | `10.10.20.31` | Collabora Online Node 1 | Lab y Empresarial |
| `CN2` | `10.10.20.32` | Collabora Online Node 2 (balanceado por `WOPISrc`) | Empresarial *(opcional en Lab)* |
| `ACG` | `10.10.20.40` | Arbitrator Cluster Galera (`garbd`) — 3.er voto de quórum | Lab y Empresarial |

> **Nota sobre `ACG` en VLAN SI:** Ubicar el árbitro Galera fuera de la VLAN DB aísla el tercer voto de quórum en un dominio de fallo independiente.  
> **Nota sobre Redis Sentinel:** Sentinel requiere 3 procesos de votación (quórum = 2) y al menos 1 réplica de datos. Con `RSM` (Master + Sentinel 1), `RSN1` (Replica + Sentinel 2) y `RSN2` (Replica + Sentinel 3) se garantiza failover automático.

### VLAN DB — `10.10.30.0/24`
| Hostname | IP | Rol | Modo HA |
------------------------------------------------------------------------------------------------
| `VIP-DB` | `10.10.30.10` | IP Virtual de Base de Datos | Keepalived VRRP |
| `HPN1` | `10.10.30.11` | HAProxy Node 1 | Activo (Master) |
| `HPN2` | `10.10.30.12` | HAProxy Node 2 | Pasivo (Backup) |
| `GN1` | `10.10.30.21` | MariaDB Galera Node 1 | Principal en HAProxy |
| `GN2` | `10.10.30.22` | MariaDB Galera Node 2 | Respaldo (`backup`) en HAProxy |

### VLAN Storage (Admin) — `10.10.40.0/24`
| Hostname | IP | Rol | Variante |
------------------------------------------------------------------------------------------------
| `SDU` | `10.10.40.11` | Storage Data User (Debian 13 + ZFS + NFSv4) | **Versión Base / Lab** |
| `SDU-VIP` | `10.10.40.10` | Storage Empresarial Dual-Controller (LACP/Multipath NFSv4 o S3) | **Versión Deseable Empresarial** |

---

## 3. Matriz de Firewall y Enrutamiento (Política *Default Deny*)

| # | Origen | Destino | Protocolo / Puerto | Propósito |
------------------------------------------------------------------------------------------------
| 1 | Clientes / Internet | `VIP-PROD` (`10.10.10.10`) | `TCP 80, 443` | Redirección HTTP→HTTPS, Nextcloud y Collabora (WSS) |
| 2 | `APN1` ↔ `APN2` | `APN1` ↔ `APN2` | `IP Proto 112` (VRRP) | Heartbeat Keepalived (recomendado VRRP Unicast) |
| 3 | `APN1`, `APN2` | `ARRN1`, `ARRN2` | `TCP 80` *(o `443`)* | Proxy inverso Round-Robin hacia Nextcloud |
| 4 | `APN1`, `APN2` | `CN1`, `CN2` | `TCP 9980` | Proxy inverso + WebSockets hacia Collabora (`WOPISrc`) |
| 5 | `CN1`, `CN2` | `VIP-PROD` *(o `ARRN1/2`)* | `TCP 443` | Callback WOPI de Collabora hacia Nextcloud (lectura/guardado) |
| 6 | `ARRN1`, `ARRN2` | `NC` | `TCP 2049` *(o `22`)* | Montaje NFSv4 de código fuente en Lab *(o `rsync`/SSH en Prod)* |
| 7 | `ARRN1`, `ARRN2` | `SDU` / `SDU-VIP` | `TCP 2049` *(o `443` S3)* | Montaje NFSv4 de datos de usuarios (puerto único TCP 2049) |
| 8 | `ARRN1`, `ARRN2` | `RSM`, `RSN1`, `RSN2` | `TCP 6379, 26379` | Caché, sesiones, *file locking* (`6379`) y Sentinel (`26379`) |
| 9 | `RSM` ↔ `RSN1` ↔ `RSN2` | Entre sí | `TCP 6379, 26379` | Replicación Redis y quórum Sentinel |
| 10 | `ARRN1`, `ARRN2` | `VIP-DB` (`10.10.30.10`) | `TCP 3306` | Consultas SQL hacia la VIP de HAProxy |
| 11 | `HPN1` ↔ `HPN2` | `HPN1` ↔ `HPN2` | `IP Proto 112` (VRRP) | Heartbeat Keepalived de la `VIP-DB` |
| 12 | `HPN1`, `HPN2` | `GN1`, `GN2` | `TCP 3306` *(opc. `9200`)* | Tráfico MariaDB y *healthchecks* de estado de clúster |
| 13 | `GN1` ↔ `GN2` | `GN1` ↔ `GN2` | `TCP/UDP 4567`, `TCP 4568, 4444` | Replicación Galera (`4567`), IST (`4568`) y SST (`4444`) |
| 14 | `ACG` | `GN1`, `GN2` (bidireccional) | `TCP/UDP 4567` | Quórum del árbitro Galera (`garbd`; no requiere `4444` ni `4568`) |

> **¿Por qué NFSv4 y no NFSv3?** NFSv4 opera exclusivamente sobre **`TCP 2049`**, eliminando `rpcbind` y puertos dinámicos RPC que obligan a abrir rangos amplios en el firewall entre VLANs.
