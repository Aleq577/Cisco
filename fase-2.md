# Fase 2 — Implementación y configuraciones

## Objetivo

Incorporar al repositorio la topología vigente de Cisco Packet Tracer y las configuraciones reales exportadas de los equipos.

## Entregables

- Archivo `topologia/logistica-andina.pkt`.
- Configuraciones de routers y switches en `configs/`.
- Diagrama actualizado en `diseño/diagramas/`.
- Evidencia de que la documentación coincide con la implementación.

## Validación

La implementación se validará mediante comandos como:

```text
show ip interface brief
show vlan brief
show interfaces trunk
show ip route
show running-config
```

También se realizarán pruebas de conectividad mediante `ping` y, cuando corresponda, validaciones específicas de NTP, SYSLOG, SNMP, TFTP, WAN y túneles.

## Estado

- [ ] Archivo Packet Tracer incorporado.
- [ ] Configuraciones de routers exportadas.
- [ ] Configuraciones de switches exportadas.
- [ ] Diagrama actualizado.
- [ ] Direccionamiento comparado contra la configuración real.
- [ ] VLAN verificadas.
- [ ] Troncales verificadas.
- [ ] Enrutamiento verificado.
- [ ] Conectividad entre sedes verificada.
- [ ] Conectividad externa verificada.
- [ ] Servicios verificados.
