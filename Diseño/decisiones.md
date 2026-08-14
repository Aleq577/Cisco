# Decisiones de diseño

## 1. Switch CORE
Se utiliza `SW-CORE` como punto central de conectividad de Bogotá.

## 2. Router de núcleo
`R-BOG-CORE` realiza el enrutamiento entre las VLAN internas mediante subinterfaces 802.1Q.

## 3. Segmentación
Las áreas se separan mediante VLAN:

- 10: Administración.
- 20: Invitados.
- 30: Operaciones.
- 40: TI.
- 50: Gestión/servidores.
- 60: DMZ.
- 70 y 80: Medellín.
- 90: Cali.

## 4. DMZ
El servidor WEB se mantiene en la VLAN 60, separada de los segmentos internos.

## 5. Doble salida a Internet
`R-BOG-EDGE` posee enlaces hacia `ISP-1` e `ISP-2`. La configuración incluye una ruta principal y una ruta de respaldo.

## 6. Enrutamiento dinámico
Se utiliza OSPF proceso 1 para el intercambio de rutas entre routers.

## 7. WAN segura
Se utiliza GRE sobre una infraestructura protegida mediante IPsec entre Bogotá y Medellín.

## 8. Gestión centralizada
NTP, SYSLOG, SNMP y TFTP se utilizan como servicios de administración y operación.

## 9. Seguridad de acceso
La administración se restringe mediante ACL al segmento TI. Los switches utilizan port-security y colocan puertos no utilizados en VLAN 999 con `shutdown`.

## 10. Principio de documentación
Se diferencia entre:

- **Diseñado:** aparece en la arquitectura.
- **Configurado:** aparece en un `running-config`.
- **Verificado:** existe evidencia funcional.

Una característica no debe declararse verificada únicamente porque aparezca en la configuración.
