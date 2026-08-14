# Análisis y Diseño WAN

## 1. Objetivo

Este documento describe la infraestructura **WAN (Wide Area Network)** de **Logística Andina**, incluyendo la conectividad entre Bogotá, Medellín y Cali, la salida hacia Internet mediante proveedores simulados y los mecanismos utilizados para mantener la comunicación y disponibilidad de la red.

El documento se basa en el diseño y en las configuraciones reales revisadas durante el proyecto.

> **Criterio:** se diferencia entre elementos configurados y elementos verificados. Una configuración presente en un `running-config` no se considera operacionalmente verificada hasta realizar la prueba correspondiente.

---

## 2. Arquitectura WAN

La infraestructura WAN está organizada alrededor de la sede principal de Bogotá.

```text
                         INTERNET
                        /        \
                    ISP-1       ISP-2
                      |           |
                      |           |
                 R-BOG-EDGE
                      |
                 R-BOG-CORE
                   /      \
                  /        \
             R-CALI        R-MED
                |             |
             SW-CALI       SW-MED
```

La arquitectura contempla:

- Bogotá como sede principal.
- Medellín como sede remota.
- Cali como sede remota.
- ISP-1 como proveedor principal.
- ISP-2 como proveedor secundario.
- ISP-MED para la conectividad asociada a Medellín.
- OSPF para el intercambio dinámico de rutas.
- GRE/IPsec para la comunicación WAN protegida.

---

## 3. Equipos WAN

| Equipo | Función |
|---|---|
| `R-BOG-EDGE` | Router de borde de Bogotá, NAT, Internet y WAN |
| `R-BOG-CORE` | Núcleo y enrutamiento interno de Bogotá |
| `R-MED` | Router de Medellín |
| `R-CALI` | Router de Cali |
| `ISP-1` | Proveedor principal |
| `ISP-2` | Proveedor secundario |
| `ISP-MED` | Infraestructura WAN de Medellín |

---

## 4. Conectividad Bogotá

La sede principal cuenta con una arquitectura de doble salida hacia Internet.

### ISP-1

Enlace observado:

```text
R-BOG-EDGE
209.165.200.225/30
        |
        |
209.165.200.226/30
ISP-1
```

### ISP-2

Enlace observado:

```text
R-BOG-EDGE
209.165.201.1/30
        |
        |
209.165.201.2/30
ISP-2
```

Esta configuración permite disponer de un segundo camino hacia Internet.

---

## 5. Redundancia de Internet

`R-BOG-EDGE` tiene dos rutas por defecto configuradas.

La ruta principal utiliza:

```text
0.0.0.0/0 → 209.165.200.226
```

La ruta de respaldo utiliza:

```text
0.0.0.0/0 → 209.165.201.2
```

La segunda ruta utiliza una distancia administrativa mayor, por lo que se emplea como respaldo.

### Objetivo

Si el camino principal deja de estar disponible, el router puede utilizar el segundo proveedor.

La conmutación debe comprobarse mediante pruebas de conectividad y revisión de la tabla de enrutamiento.

---

## 6. Conectividad interna de Bogotá

El enlace entre el núcleo y el borde utiliza:

```text
R-BOG-CORE
172.16.4.34/30
        |
        |
172.16.4.33/30
R-BOG-EDGE
```

Este enlace permite que el núcleo de la organización utilice el router de borde para alcanzar las redes externas.

---

## 7. Conectividad con Cali

El enlace observado entre Bogotá y Cali utiliza:

```text
R-BOG-CORE
172.16.4.37/30
        |
        |
172.16.4.38/30
R-CALI
```

La red local de Cali está definida mediante:

```text
VLAN 90
172.16.3.128/26
Gateway: 172.16.3.129
```

El enrutamiento entre las redes se realiza mediante OSPF.

---

## 8. Conectividad con Medellín

La sede de Medellín utiliza:

```text
R-MED
```

con las siguientes redes locales:

```text
VLAN 70
172.16.2.128/25
Gateway: 172.16.2.129

VLAN 80
172.16.3.64/26
Gateway: 172.16.3.65
```

También se observa conectividad hacia `ISP-MED`.

La configuración de `R-MED` incluye OSPF y un túnel GRE protegido mediante IPsec.

---

## 9. Enrutamiento dinámico

La infraestructura utiliza:

```text
OSPF
Proceso: 1
```

Router IDs observados:

| Router | Router ID |
|---|---|
| `R-BOG-EDGE` | `1.1.1.1` |
| `R-BOG-CORE` | `2.2.2.2` |
| `R-CALI` | `3.3.3.3` |
| `R-MED` | `4.4.4.4` |

OSPF permite distribuir las rutas internas entre los routers sin depender exclusivamente de rutas estáticas.

La operación debe comprobarse mediante:

```cisco
show ip ospf neighbor
show ip route
```

---

## 10. GRE

La arquitectura contempla un túnel GRE entre los extremos WAN correspondientes.

En `R-BOG-EDGE` se observa:

```text
Tunnel0
172.16.4.49/30
```

En `R-MED`:

```text
Tunnel0
172.16.4.50/30
```

El túnel permite transportar tráfico entre los extremos utilizando una interfaz lógica.

La operación debe verificarse mediante:

```cisco
show interfaces tunnel 0
```

---

## 11. Protección IPsec

El tráfico GRE está acompañado por una configuración de IPsec.

Los parámetros observados incluyen:

- Transform-set AES-256/SHA.
- Crypto map `VPNMAP`.
- ACL específica para el tráfico de VPN.

La configuración proporciona protección al tráfico que atraviesa la infraestructura WAN.

La validación se realizará mediante:

```cisco
show crypto isakmp sa
show crypto ipsec sa
```

Debe comprobarse que exista una asociación activa y que los contadores de tráfico aumenten cuando se genera comunicación.

---

## 12. NAT y acceso a Internet

`R-BOG-EDGE` realiza NAT/PAT para las redes internas.

Se observa un pool:

```text
209.165.200.230 – 209.165.200.254
```

También existe publicación del servidor WEB:

```text
HTTP  → 209.165.200.229:80
HTTPS → 209.165.200.229:443
```

El servidor interno corresponde a:

```text
172.16.4.18
```

La publicación debe limitarse a los servicios necesarios.

---

## 13. Red externa simulada

`ISP-2` contiene una red externa simulada:

```text
200.100.100.0/24
```

con:

```text
Gateway: 200.100.100.1
```

Esta red permite realizar pruebas de conectividad desde el entorno externo de Packet Tracer.

---

## 14. Disponibilidad y redundancia

La arquitectura incorpora redundancia principalmente en la salida a Internet:

```text
             R-BOG-EDGE
               /     \
              /       \
           ISP-1     ISP-2
          Principal  Respaldo
```

El objetivo es reducir la dependencia de un único proveedor.

La redundancia debe verificarse mediante una prueba controlada:

1. Comprobar conectividad utilizando ISP-1.
2. Simular la pérdida del enlace principal.
3. Revisar la tabla de rutas.
4. Comprobar que la ruta de respaldo sea seleccionada.
5. Restaurar el enlace principal.
6. Confirmar el retorno a la ruta preferida.

---

## 15. Seguridad WAN

Los principales controles asociados a la WAN son:

- IPsec.
- ACL para tráfico de VPN.
- NAT.
- Rutas de respaldo.
- SSH para administración.
- Restricción de administración mediante ACL.
- SYSLOG.
- SNMP.
- NTP.

La administración de los equipos WAN debe realizarse únicamente desde segmentos autorizados.

---

## 16. QoS sobre WAN

La política QoS del proyecto se encuentra documentada en:

```text
qos/politica-qos.md
```

La aplicación de QoS debe concentrarse principalmente en los enlaces WAN, ya que son los puntos donde la congestión puede afectar con mayor facilidad a las comunicaciones entre sedes y a la salida a Internet.

Actualmente QoS está documentado como **política propuesta** y no como una característica verificada de la configuración.

---

## 17. Comandos de verificación

### Interfaces

```cisco
show ip interface brief
```

### Rutas

```cisco
show ip route
```

### OSPF

```cisco
show ip ospf neighbor
show ip ospf interface brief
```

### NAT

```cisco
show ip nat translations
show ip nat statistics
```

### GRE

```cisco
show interfaces tunnel 0
```

### IPsec

```cisco
show crypto isakmp sa
show crypto ipsec sa
```

### NTP

```cisco
show ntp status
```

---

## 18. Pruebas de conectividad WAN

Las pruebas recomendadas son:

### Bogotá → Cali

Desde una red de Bogotá:

```text
ping 172.16.3.130
```

### Bogotá → Medellín

Desde una red de Bogotá:

```text
ping 172.16.2.130
```

### Cali → Bogotá

Desde `PC-CALI`:

```text
ping 172.16.0.2
```

### Medellín → Bogotá

Desde un equipo de Medellín:

```text
ping 172.16.0.2
```

### Internet simulado

Desde un equipo interno:

```text
ping 200.100.100.1
```

Estas pruebas deben complementarse con `tracert` cuando se necesite identificar el camino seguido por los paquetes.

---

## 19. Estado actual

| Elemento | Estado |
|---|---|
| WAN Bogotá | Configurada |
| ISP-1 | Configurado |
| ISP-2 | Configurado |
| ISP-MED | Configurado |
| WAN Cali | Configurada |
| WAN Medellín | Configurada |
| OSPF | Configurado |
| Redundancia Internet | Configurada |
| NAT/PAT | Configurado |
| Publicación WEB | Configurada |
| GRE | Configurado |
| IPsec | Configurado |
| Pruebas WAN | Pendientes |
| Verificación OSPF | Pendiente |
| Verificación NAT | Pendiente |
| Verificación GRE/IPsec | Pendiente |
| Prueba de failover ISP | Pendiente |
| QoS WAN | Propuesta |

---

## 20. Recomendaciones

1. Mantener dos proveedores de Internet en Bogotá.
2. Verificar periódicamente la conmutación al enlace de respaldo.
3. Mantener OSPF para el intercambio dinámico de rutas.
4. Mantener IPsec para proteger los túneles WAN.
5. Registrar eventos WAN mediante SYSLOG.
6. Sincronizar los equipos mediante NTP.
7. Monitorear los enlaces mediante SNMP.
8. Implementar QoS cuando se conozcan los consumos reales y el ancho de banda disponible.
9. Realizar pruebas periódicas de conectividad entre las sedes.
10. Mantener respaldos de las configuraciones antes de realizar cambios.

---

## 21. Conclusión

La infraestructura WAN de Logística Andina está diseñada alrededor de Bogotá como sede principal, con conectividad hacia Medellín, Cali y dos proveedores de Internet.

La utilización de OSPF facilita el intercambio dinámico de rutas, mientras que la doble salida de Internet proporciona un mecanismo de respaldo. La configuración de GRE e IPsec permite establecer comunicación WAN protegida entre las sedes correspondientes.

La arquitectura actual cuenta con los componentes necesarios para una infraestructura WAN funcional y con mecanismos de redundancia y seguridad. Sin embargo, las pruebas operativas deben completarse antes de declarar cada componente como verificado.

El siguiente paso es conservar las evidencias de las pruebas de conectividad, enrutamiento, NAT, GRE/IPsec y failover para cerrar la validación de la WAN.
