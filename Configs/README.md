# Configuraciones de equipos

Esta carpeta contiene las configuraciones exportadas de los dispositivos de red.

## Convención recomendada

Usar el nombre lógico del dispositivo:

```text
R-BOG-CORE.txt
R-BOG-EDGE.txt
R-MED.txt
R-CALI.txt
ISP-1.txt
ISP-2.txt
SW-CORE.txt
SW-ADM.txt
SW-OPER.txt
SW-DMZ.txt
SW-MED.txt
SW-CALI.txt
```

## Fuente

Cada archivo debe corresponder al `running-config` real obtenido desde Cisco Packet Tracer.

Ejemplo:

```text
show running-config
```

## Regla de documentación

No modificar manualmente una configuración para hacerla coincidir con la documentación. Si existe una diferencia entre el diseño y el equipo, primero se documenta la diferencia y después se decide si corresponde corregir la configuración.

## Datos sensibles

No incluir contraseñas reales, claves privadas, tokens ni credenciales de producción. Para este ejercicio académico se conservarán únicamente los datos necesarios para documentar la configuración.
