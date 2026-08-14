# Diseño de red

## 1. Propósito

La arquitectura representa una infraestructura de red para **Logística Andina**, con sede principal en Bogotá y sedes remotas en Medellín y Cali.

## 2. Arquitectura lógica

```text
                         INTERNET
                         /      \
                      ISP-1    ISP-2
                        \       /
                         R-BOG-EDGE
                              |
                         R-BOG-CORE
                              |
                           SW-CORE
                _____________|______________
               |             |              |
            SW-ADM        SW-OPER         SW-DMZ
               |             |              |
            PC-ADM        PC-OPER        Server-WEB
```

Sedes:

```text
                 R-BOG-CORE
                    /     \
                   /       \
               R-CALI     R-MED
                  |          |
               SW-CALI    SW-MED
                  |          |
               PC-CALI   PCs Medellín
```

## 3. Núcleo de Bogotá

`SW-CORE` centraliza las conexiones de los switches de acceso y servicios.

`R-BOG-CORE` realiza el enrutamiento entre las VLAN internas mediante subinterfaces 802.1Q.

## 4. Segmentos

Bogotá utiliza VLAN 10, 20, 30, 40, 50 y 60.

Medellín utiliza VLAN 70 y 80.

Cali utiliza VLAN 90.

## 5. Borde

`R-BOG-EDGE` conecta la infraestructura interna con dos proveedores simulados:

- ISP-1.
- ISP-2.

La configuración observada incluye NAT, publicación del servidor WEB y rutas por defecto.

## 6. DMZ

`Server-WEB` pertenece a la VLAN 60 (`172.16.4.16/28`) y utiliza `172.16.4.17` como gateway.

## 7. WAN

La arquitectura utiliza OSPF para intercambio de rutas y contempla GRE protegido mediante IPsec entre Bogotá y Medellín.

## 8. Servicios

- NTP: `172.16.4.2`.
- SNMP: `172.16.4.3`.
- TFTP: `172.16.4.4`.
- SYSLOG: `172.16.4.5`.
- WEB: `172.16.4.18`.

## 9. Seguridad

La implementación observada incluye ACL de administración, segmentación, port-security, VLAN 999 para puertos no utilizados, SYSLOG, SNMP, NTP, NAT e IPsec.

## 10. Estado

Este documento describe el diseño contrastado con las configuraciones recibidas. Las pruebas funcionales se documentarán posteriormente.
