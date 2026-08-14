# Bitácora de Troubleshooting

## 1. Objetivo

Esta bitácora registra las situaciones encontradas durante el diseño, configuración y validación de la red de **Logística Andina**, junto con las acciones realizadas o pendientes para resolverlas.

El propósito es mantener un historial que permita identificar:

- Problema encontrado.
- Síntoma observado.
- Causa probable.
- Diagnóstico realizado.
- Acción aplicada.
- Resultado.
- Evidencia.

> **Criterio:** no se registran como solucionados problemas que no hayan sido comprobados mediante una prueba o evidencia.

---

## 2. Metodología utilizada

Para diagnosticar problemas de conectividad se sigue, de forma general, este orden:

```text
Equipo
  ↓
Interfaces
  ↓
VLAN
  ↓
Troncales
  ↓
Direccionamiento
  ↓
Gateway
  ↓
Enrutamiento
  ↓
OSPF
  ↓
ACL / NAT
  ↓
WAN / GRE / IPsec
  ↓
Servicios
```

Los principales comandos de diagnóstico utilizados son:

```cisco
show ip interface brief
show running-config
show vlan brief
show interfaces trunk
show ip route
show ip ospf neighbor
show access-lists
show ip nat translations
show crypto isakmp sa
show crypto ipsec sa
show interfaces tunnel 0
show ntp status
```

---

## 3. Hallazgos de documentación

### Incidente TR-001 — Diferencia entre direccionamiento documentado y configuración real

**Estado:** Resuelto documentalmente.

### Situación

La primera versión del documento utilizaba máscaras de red de referencia que no coincidían completamente con las configuraciones reales de los equipos.

### Diagnóstico

Al revisar los `running-config` se encontraron las siguientes redes:

| VLAN | Referencia inicial | Configuración real |
|---:|---|---|
| 10 | `172.16.0.0/26` | `172.16.0.0/24` |
| 20 | `172.16.1.0/26` | `172.16.1.0/24` |
| 30 | `172.16.2.0/26` | `172.16.2.0/25` |
| 40 | `172.16.3.0/26` | `172.16.3.0/26` |
| 50 | `172.16.4.0/27` | `172.16.4.0/28` |
| 60 | No estaba separada claramente | `172.16.4.16/28` |

### Acción

Se actualizó la documentación de diseño y direccionamiento para utilizar los valores observados en las configuraciones reales.

### Resultado

La documentación de Fase 1 quedó alineada con la implementación revisada.

---

## 4. Incidente TR-002 — VLAN 90 no contemplada en la documentación inicial

**Estado:** Resuelto documentalmente.

### Situación

La documentación inicial no contemplaba la VLAN 90 utilizada en Cali.

### Diagnóstico

La configuración de `R-CALI` y `SW-CALI` muestra:

```text
VLAN 90
Red: 172.16.3.128/26
Gateway: 172.16.3.129
```

### Acción

Se incorporó la VLAN 90 a la documentación de direccionamiento y diseño.

### Resultado

La red Cali quedó documentada con su segmentación real.

---

## 5. Incidente TR-003 — Configuración de SW-MED pendiente

**Estado:** Pendiente.

### Situación

Se dispone de la configuración de `R-MED`, pero no se ha incorporado una configuración identificada como `SW-MED.txt`.

### Impacto

No es posible declarar completamente documentado o verificado el segmento de acceso de Medellín.

### Acción requerida

Obtener el `running-config` de `SW-MED` y comprobar:

```cisco
show vlan brief
show interfaces trunk
show interfaces status
show port-security
```

### Resultado

Pendiente de evidencia.

---

## 6. Incidente TR-004 — Diferencia de nomenclatura de SW-CALI

**Estado:** Resuelto documentalmente.

### Situación

El archivo recibido se denomina:

```text
SW-CAL.txt
```

pero el hostname configurado corresponde a:

```text
SW-CALI
```

### Acción

Para la documentación técnica se debe utilizar el hostname real `SW-CALI` como referencia principal.

### Resultado

Se mantiene una nomenclatura única basada en el hostname configurado.

---

## 7. Incidente TR-005 — Funcionalidad configurada pero no verificada

**Estado:** Pendiente de pruebas.

### Situación

Se encontraron configuraciones de OSPF, NAT, GRE/IPsec, NTP, SYSLOG y SNMP.

Sin embargo, la existencia de comandos en `running-config` no demuestra por sí sola que los servicios estén funcionando correctamente.

### Acción requerida

Ejecutar las pruebas correspondientes:

```cisco
show ip ospf neighbor
show ip route
show ip nat translations
show crypto isakmp sa
show crypto ipsec sa
show interfaces tunnel 0
show ntp status
```

### Resultado

Pendiente de evidencia funcional.

---

## 8. Incidente TR-006 — Verificación de enlaces troncales

**Estado:** Pendiente de evidencia.

### Situación

`SW-CORE` contiene una configuración de trunk para transportar las VLAN principales.

### Diagnóstico esperado

Debe comprobarse mediante:

```cisco
show interfaces trunk
```

### Validación

Se debe confirmar:

- Estado `trunking`.
- VLAN nativa.
- VLAN permitidas.
- VLAN activas.
- Correspondencia con el diseño.

### Resultado

Pendiente de captura/evidencia.

---

## 9. Incidente TR-007 — Verificación de OSPF

**Estado:** Pendiente de evidencia.

### Situación

Los routers principales tienen OSPF configurado.

### Diagnóstico

Ejecutar:

```cisco
show ip ospf neighbor
```

y:

```cisco
show ip route
```

### Criterio

Los vecinos esperados deben aparecer en estado:

```text
FULL
```

y las rutas OSPF deben aparecer correctamente en la tabla de enrutamiento.

### Resultado

Pendiente de pruebas.

---

## 10. Incidente TR-008 — Verificación de NAT y publicación WEB

**Estado:** Pendiente de evidencia.

### Situación

`R-BOG-EDGE` contiene configuración de NAT/PAT y publicación HTTP/HTTPS del servidor WEB.

### Diagnóstico

Generar tráfico desde una red interna o desde el entorno externo simulado y ejecutar:

```cisco
show ip nat translations
show ip nat statistics
```

También se debe probar el acceso al servidor WEB desde el segmento externo.

### Resultado esperado

Debe existir una traducción NAT válida y el servicio WEB debe responder en los puertos publicados.

### Resultado

Pendiente de pruebas.

---

## 11. Incidente TR-009 — Verificación de GRE/IPsec

**Estado:** Pendiente de evidencia.

### Situación

Se encontró configuración GRE e IPsec entre los equipos correspondientes.

### Diagnóstico

Ejecutar:

```cisco
show interfaces tunnel 0
show crypto isakmp sa
show crypto ipsec sa
```

### Criterio

Se debe comprobar:

- Tunnel0 activo.
- Asociación IPsec establecida.
- Contadores de tráfico.
- Comunicación entre las redes remotas.

### Resultado

Pendiente de pruebas.

---

## 12. Incidente TR-010 — Verificación de NTP

**Estado:** Pendiente de evidencia.

### Situación

Los dispositivos tienen configurado el servidor NTP `172.16.4.2`.

### Diagnóstico

Ejecutar:

```cisco
show ntp status
```

### Criterio

El dispositivo debe indicar sincronización con una referencia válida.

### Resultado

Pendiente de pruebas.

---

## 13. Incidente TR-011 — Verificación de SYSLOG y SNMP

**Estado:** Pendiente de evidencia.

### Situación

Los dispositivos tienen configurados servicios de SYSLOG y SNMP.

### Diagnóstico

Para SYSLOG se debe generar un evento controlado y comprobar su llegada al servidor `172.16.4.5`.

Para SNMP se debe comprobar desde el servidor de monitoreo que los dispositivos puedan ser consultados.

### Resultado

Pendiente de pruebas.

---

## 14. Plantilla para nuevos incidentes

Para cualquier problema encontrado durante las pruebas se utilizará esta estructura:

```text
### Incidente TR-XXX — Nombre

Estado: Pendiente / En análisis / Resuelto / No reproducible

Situación:
Descripción del problema.

Síntoma:
Qué se observa.

Diagnóstico:
Comandos y pruebas realizadas.

Causa:
Causa identificada, si se conoce.

Acción:
Cambio o procedimiento realizado.

Resultado:
Resultado después de la acción.

Evidencia:
Captura, salida de comando o prueba asociada.
```

---

## 15. Reglas de troubleshooting

1. No realizar cambios sin identificar primero el problema.
2. Registrar la configuración original antes de modificarla.
3. Realizar un cambio a la vez cuando sea posible.
4. Probar después de cada cambio.
5. Registrar los comandos utilizados.
6. Conservar evidencias de los resultados.
7. No declarar un problema como solucionado sin una prueba.
8. No modificar la documentación para ocultar una diferencia de configuración.
9. Mantener respaldos de las configuraciones.
10. Si una característica está configurada pero no se ha probado, marcarla como **pendiente de verificación**.

---

## 16. Estado general

| Área | Estado |
|---|---|
| Diferencias de direccionamiento | Documentadas |
| VLAN 90 Cali | Documentada |
| SW-MED | Pendiente |
| OSPF | Configurado / verificación pendiente |
| Troncales | Configuradas / verificación pendiente |
| NAT | Configurado / verificación pendiente |
| GRE/IPsec | Configurado / verificación pendiente |
| NTP | Configurado / verificación pendiente |
| SYSLOG | Configurado / verificación pendiente |
| SNMP | Configurado / verificación pendiente |
| Evidencias funcionales | Pendientes |

## 17. Conclusión

La bitácora permite mantener un registro de las diferencias encontradas entre el diseño y la implementación, así como de las pruebas que todavía deben realizarse.

Hasta completar las pruebas funcionales, los servicios configurados se consideran **configurados pero no verificados**. Esta distinción se mantiene para evitar presentar como operativo un componente que todavía no cuenta con evidencia.
