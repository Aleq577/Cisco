# Direccionamiento IP

## 1. Criterio

Este documento fue actualizado a partir de las configuraciones reales recibidas durante la Fase 2.

La configuración real tiene prioridad sobre la tabla inicial de referencia.

## 2. VLAN Bogotá

| VLAN | Segmento | Red | Gateway |
|---:|---|---|---|
| 10 | Administración | `172.16.0.0/24` | `172.16.0.1` |
| 20 | Invitados | `172.16.1.0/24` | `172.16.1.1` |
| 30 | Operaciones | `172.16.2.0/25` | `172.16.2.1` |
| 40 | TI | `172.16.3.0/26` | `172.16.3.1` |
| 50 | Gestión/servidores | `172.16.4.0/28` | `172.16.4.1` |
| 60 | DMZ | `172.16.4.16/28` | `172.16.4.17` |

## 3. VLAN Medellín

| VLAN | Segmento | Red | Gateway |
|---:|---|---|---|
| 70 | Usuarios | `172.16.2.128/25` | `172.16.2.129` |
| 80 | Operaciones | `172.16.3.64/26` | `172.16.3.65` |

## 4. VLAN Cali

| VLAN | Segmento | Red | Gateway |
|---:|---|---|---|
| 90 | Cali | `172.16.3.128/26` | `172.16.3.129` |

## 5. Hosts

| Host | IP | Máscara | Gateway |
|---|---|---|---|
| PC-ADM | `172.16.0.2` | `/24` | `172.16.0.1` |
| PC-GUEST | `172.16.1.2` | `/24` | `172.16.1.1` |
| PC-OPER | `172.16.2.2` | `/25` | `172.16.2.1` |
| PC-TI | `172.16.3.2` | `/26` | `172.16.3.1` |
| PC-MED-USR | `172.16.2.130` | `/25` | `172.16.2.129` |
| PC-MED-OPER | `172.16.3.66` | `/26` | `172.16.3.65` |
| PC-CALI | `172.16.3.130` | `/26` | `172.16.3.129` |

## 6. Servidores

| Servidor | IP | Máscara | Gateway |
|---|---|---|---|
| Server-NTP | `172.16.4.2` | `/28` | `172.16.4.1` |
| Server-SNMP | `172.16.4.3` | `/28` | `172.16.4.1` |
| Server-TFTP | `172.16.4.4` | `/28` | `172.16.4.1` |
| Server-SYSLOG | `172.16.4.5` | `/28` | `172.16.4.1` |
| Server-WEB | `172.16.4.18` | `/28` | `172.16.4.17` |

## 7. Enlaces WAN

| Enlace | IP A | IP B | Red |
|---|---|---|---|
| R-BOG-CORE ↔ R-BOG-EDGE | `172.16.4.34` | `172.16.4.33` | `/30` |
| R-BOG-CORE ↔ R-CALI | `172.16.4.37` | `172.16.4.38` | `/30` |
| R-BOG-EDGE ↔ ISP-1 | `209.165.200.225` | `209.165.200.226` | `/30` |
| R-BOG-EDGE ↔ ISP-2 | `209.165.201.1` | `209.165.201.2` | `/30` |

## 8. Túnel GRE

| Equipo | Tunnel0 |
|---|---|
| R-BOG-EDGE | `172.16.4.49/30` |
| R-MED | `172.16.4.50/30` |

## 9. Red externa simulada

| Elemento | Dirección |
|---|---|
| ISP-2 / red externa | `200.100.100.0/24` |
| Gateway ISP-2 | `200.100.100.1` |

## 10. Observaciones

- El direccionamiento fue actualizado a partir de los equipos revisados.
- La configuración de `SW-MED` todavía no fue incorporada.
- Las rutas y estados de los enlaces deben verificarse operacionalmente.
