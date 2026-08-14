# Línea Base de Seguridad

## 1. Objetivo

Este documento establece la línea base de seguridad identificada para la infraestructura de red de **Logística Andina**.

La línea base reúne los controles observados en los routers y switches revisados y define los aspectos que deben mantenerse, verificarse y mejorar.

> **Criterio:** se diferencia entre controles configurados y controles verificados. La existencia de una instrucción en `running-config` demuestra configuración, pero no necesariamente funcionamiento.

---

## 2. Alcance

La línea base aplica a los dispositivos de red revisados:

- `R-BOG-CORE`
- `R-BOG-EDGE`
- `R-MED`
- `R-CALI`
- `SW-CORE`
- `SW-ADM`
- `SW-OPER`
- `SW-DMZ`
- `SW-CALI`
- Equipos de infraestructura WAN revisados.

La configuración de `SW-MED` queda pendiente hasta disponer de su archivo.

---

## 3. Controles de acceso administrativo

### SSH

Los dispositivos revisados utilizan **SSH versión 2** para administración remota.

La administración remota debe mantenerse mediante SSH y evitar protocolos de administración inseguros cuando sea posible.

### Restricción por ACL

Se utiliza la ACL `TI-MGMT-ONLY` para limitar el acceso administrativo al segmento de TI.

La política observada restringe el acceso VTY a la red:

```text
172.16.3.0/26
```

### Bloqueo de intentos

Los dispositivos revisados incorporan mecanismos de bloqueo temporal después de varios intentos fallidos de autenticación.

Esto ayuda a reducir intentos repetitivos de acceso.

---

## 4. Segmentación de red

La red utiliza VLAN para separar las funciones de la organización.

| VLAN | Segmento | Red |
|---:|---|---|
| 10 | Administración | `172.16.0.0/24` |
| 20 | Invitados | `172.16.1.0/24` |
| 30 | Operaciones | `172.16.2.0/25` |
| 40 | TI | `172.16.3.0/26` |
| 50 | Gestión/servidores | `172.16.4.0/28` |
| 60 | DMZ | `172.16.4.16/28` |
| 70 | Medellín – usuarios | `172.16.2.128/25` |
| 80 | Medellín – operaciones | `172.16.3.64/26` |
| 90 | Cali | `172.16.3.128/26` |

La segmentación permite aplicar controles diferentes según el tipo de usuario o servicio.

---

## 5. Seguridad de puertos en switches

En los switches revisados se utiliza **port-security** en puertos de acceso.

También se observa:

- Aprendizaje de MAC mediante sticky.
- Restricción ante violaciones mediante `restrict`.
- Puertos no utilizados colocados en VLAN 999.
- Puertos no utilizados administrativamente apagados.

### Objetivo

Reducir el riesgo de conexión de dispositivos no autorizados y limitar el uso indebido de puertos físicos.

---

## 6. VLAN 999

La VLAN 999 se utiliza como VLAN de aislamiento para puertos no utilizados.

Los puertos que no se necesitan para la operación deben mantenerse:

```text
VLAN 999
shutdown
```

Esta medida evita dejar puertos activos sin una función definida.

---

## 7. Protección de invitados

La red de invitados utiliza una ACL específica para restringir su acceso a determinados recursos internos.

El objetivo es evitar que los usuarios invitados tengan acceso directo a segmentos administrativos, de TI o de gestión.

La efectividad de esta ACL debe comprobarse mediante pruebas de conectividad permitidas y bloqueadas.

---

## 8. Protección de la DMZ

El servidor WEB se encuentra en la VLAN 60:

```text
Red:      172.16.4.16/28
Gateway:  172.16.4.17
Servidor: 172.16.4.18
```

El acceso hacia la DMZ se controla mediante ACL.

Además, `R-BOG-EDGE` realiza la publicación del servidor WEB mediante HTTP y HTTPS.

La exposición debe limitarse exclusivamente a los servicios que requiere el portal.

---

## 9. NAT y exposición externa

`R-BOG-EDGE` utiliza NAT/PAT para las redes internas.

También se observa publicación estática del servidor WEB:

```text
HTTP  → 172.16.4.18:80
HTTPS → 172.16.4.18:443
```

La publicación de servicios debe mantenerse limitada al mínimo necesario.

---

## 10. Seguridad de la comunicación WAN

La arquitectura incorpora GRE protegido mediante IPsec entre los extremos correspondientes.

La configuración observada utiliza:

- AES-256.
- SHA.
- Crypto map `VPNMAP`.
- ACL para tráfico GRE.

El uso de IPsec permite proteger el tráfico que atraviesa la infraestructura WAN.

La configuración debe verificarse operacionalmente mediante:

```cisco
show crypto isakmp sa
show crypto ipsec sa
show interfaces tunnel 0
```

---

## 11. Registro y monitoreo

### SYSLOG

Los dispositivos revisados envían registros hacia:

```text
172.16.4.5
```

Esto permite centralizar eventos y facilitar el análisis de incidentes.

### SNMP

SNMP está configurado para permitir el monitoreo de la infraestructura.

La comunidad SNMP y las credenciales utilizadas no deben exponerse en repositorios públicos.

### NTP

Los dispositivos utilizan:

```text
172.16.4.2
```

como referencia de tiempo.

La sincronización es importante para correlacionar eventos registrados por diferentes dispositivos.

---

## 12. Respaldo de configuraciones

La infraestructura contempla un servidor TFTP:

```text
172.16.4.4
```

Su finalidad es permitir el respaldo de configuraciones de los dispositivos.

Los respaldos deben realizarse periódicamente y comprobarse mediante una restauración controlada cuando corresponda.

---

## 13. Protección de credenciales

Las configuraciones que se publiquen en GitHub deben ser revisadas antes de subirlas.

No se deben publicar:

- Contraseñas.
- Secretos.
- Claves precompartidas.
- Tokens.
- Comunidades SNMP reales.
- Credenciales de producción.

Para el repositorio público se recomienda reemplazar estos valores por:

```text
<REDACTED>
```

Las configuraciones originales completas deben conservarse únicamente en el medio autorizado para la entrega académica.

---

## 14. Matriz de controles

| Control | Estado observado | Verificación |
|---|---|---|
| SSH versión 2 | Configurado | Pendiente |
| ACL de administración | Configurado | Pendiente |
| Bloqueo de intentos | Configurado | Pendiente |
| Segmentación VLAN | Configurado | Pendiente |
| Port-security | Configurado | Pendiente |
| MAC sticky | Configurado | Pendiente |
| VLAN 999 | Configurado | Pendiente |
| Puertos no utilizados apagados | Configurado | Pendiente |
| ACL de invitados | Configurado | Pendiente |
| ACL de DMZ | Configurado | Pendiente |
| NAT/PAT | Configurado | Pendiente |
| GRE/IPsec | Configurado | Pendiente |
| SYSLOG | Configurado | Pendiente |
| SNMP | Configurado | Pendiente |
| NTP | Configurado | Pendiente |
| TFTP | Configurado | Pendiente |

---

## 15. Pruebas de seguridad

Para cerrar la validación se deben realizar pruebas controladas.

### Administración

Verificar que un equipo autorizado pueda acceder mediante SSH y que un equipo fuera del segmento de administración no pueda hacerlo.

### Invitados

Desde un equipo de invitados:

- Probar acceso al gateway.
- Probar acceso a recursos permitidos.
- Probar acceso a recursos internos que deben estar bloqueados.

### Port-security

Comprobar:

```cisco
show port-security
```

y revisar el comportamiento ante una MAC no autorizada, siempre dentro del entorno de simulación.

### DMZ

Desde el segmento externo probar únicamente:

```text
HTTP
HTTPS
```

hacia el servidor publicado.

Después comprobar que no exista acceso innecesario a otros recursos internos.

### IPsec

Ejecutar:

```cisco
show crypto isakmp sa
show crypto ipsec sa
```

y comprobar que exista una asociación activa y tráfico procesado.

### SYSLOG

Generar un evento controlado y verificar que sea recibido por el servidor SYSLOG.

### NTP

Ejecutar:

```cisco
show ntp status
```

y verificar que el dispositivo esté sincronizado.

---

## 16. Recomendaciones de mejora

A partir de la configuración revisada se recomienda mantener y reforzar:

1. Administración exclusivamente mediante SSH.
2. Restricción de acceso administrativo mediante ACL.
3. Uso de VLAN para separación de funciones.
4. Port-security en puertos de acceso.
5. Apagado de puertos no utilizados.
6. Uso de VLAN 999 para puertos sin función.
7. Centralización de logs mediante SYSLOG.
8. Sincronización mediante NTP.
9. Monitoreo mediante SNMP.
10. Protección de tráfico WAN mediante IPsec.
11. Revisión periódica de ACL.
12. Revisión periódica de cuentas y credenciales.
13. Respaldo periódico de configuraciones.
14. Auditoría de configuraciones antes de cada cambio importante.
15. Evitar publicar secretos o credenciales en GitHub.

---

## 17. Estado de la línea base

| Área | Estado |
|---|---|
| Control de acceso administrativo | Configurado |
| Segmentación | Configurada |
| Seguridad de puertos | Configurada |
| Protección de invitados | Configurada |
| Protección DMZ | Configurada |
| NAT | Configurado |
| GRE/IPsec | Configurado |
| SYSLOG | Configurado |
| SNMP | Configurado |
| NTP | Configurado |
| TFTP | Configurado |
| Pruebas funcionales | Pendientes |
| Auditoría completa | Pendiente |

## 18. Conclusión

La infraestructura revisada ya incorpora varios controles de seguridad importantes. La combinación de segmentación, ACL, SSH, port-security, VLAN 999, monitoreo, registro de eventos, sincronización horaria, NAT e IPsec proporciona una base adecuada para proteger la red.

Sin embargo, la configuración por sí sola no permite afirmar que todos los controles funcionan correctamente. Por esta razón, la siguiente etapa consiste en realizar pruebas y conservar evidencias de cada control.

La línea base deberá actualizarse cuando se incorporen nuevas configuraciones o cuando las pruebas identifiquen diferencias entre el diseño y el funcionamiento real.
