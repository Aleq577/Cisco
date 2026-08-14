# Política de Calidad de Servicio (QoS)

## 1. Objetivo

La política de Calidad de Servicio (QoS) tiene como objetivo establecer los criterios para administrar y priorizar el tráfico de la red de **Logística Andina**, especialmente en los enlaces WAN, donde los recursos de ancho de banda pueden ser más limitados.

La finalidad es mantener un funcionamiento estable de las aplicaciones importantes de la organización y evitar que el tráfico de menor importancia afecte a los servicios críticos.

> **Estado actual:** propuesta de política QoS. La implementación efectiva debe comprobarse en las configuraciones de los dispositivos antes de declararse como implementada.

---

## 2. Alcance

La política se plantea principalmente para:

- Enlaces WAN entre las diferentes sedes.
- Conectividad hacia los proveedores de Internet.
- Tráfico de aplicaciones empresariales.
- Tráfico de administración de la infraestructura.
- Tráfico web.
- Tráfico generado por usuarios invitados.

---

## 3. Tipos de tráfico

| Clase | Tráfico | Prioridad | Justificación |
|---|---|---:|---|
| Crítica | Aplicaciones empresariales y servicios esenciales | Alta | Impactan directamente la operación |
| Gestión | SSH, SNMP, SYSLOG y NTP | Media-Alta | Necesarios para administrar y supervisar la red |
| Web | HTTP/HTTPS | Media | Servicios de uso frecuente |
| Invitados | Tráfico de usuarios invitados | Baja | No debe afectar a los servicios corporativos |
| Predeterminada | Resto del tráfico | Normal | Se procesa según disponibilidad |

No se incluyen como tráfico implementado servicios como VoIP o videoconferencia porque no se han identificado como parte de la configuración suministrada.

---

## 4. Priorización propuesta

La prioridad propuesta es:

```text
                 TRÁFICO DE RED
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
     CRÍTICO         GESTIÓN        NORMAL
        |              |              |
        v              v              v
   Aplicaciones    SSH/SNMP/       WEB y
   empresariales   SYSLOG/NTP      otros
                                      |
                                      v
                                  INVITADOS
                                  Prioridad baja
```

El tráfico crítico debe recibir tratamiento preferencial cuando exista congestión.

---

## 5. Ubicación recomendada

La implementación de QoS debe analizarse principalmente en las interfaces WAN.

En la arquitectura actual se identifican como puntos de interés:

- `R-BOG-EDGE` hacia `ISP-1`.
- `R-BOG-EDGE` hacia `ISP-2`.
- Enlaces WAN asociados a Medellín.
- Enlace entre Bogotá y Cali.

La razón es que la congestión suele tener mayor impacto en enlaces con capacidad limitada que dentro de la LAN.

---

## 6. Mecanismos propuestos

### Clasificación
Identificar el tráfico según protocolo, dirección, aplicación o ACL.

### Marcado
Asignar una clasificación al tráfico para aplicar posteriormente una política determinada.

### Colas
Asignar diferentes niveles de atención a las clases de tráfico.

### Priorización
Garantizar atención preferencial al tráfico crítico cuando exista congestión.

### Policing
Limitar el consumo de determinadas clases de tráfico cuando sea necesario.

### Shaping
Regular la velocidad de transmisión para adaptarla a la capacidad disponible del enlace.

La selección definitiva de estos mecanismos debe realizarse después de conocer las necesidades de ancho de banda y las características reales de los enlaces.

---

## 7. Política propuesta

| Clase | Tratamiento propuesto |
|---|---|
| Crítica | Prioridad alta y garantía de ancho de banda |
| Gestión | Prioridad media-alta |
| Web | Tratamiento normal |
| Invitados | Limitación/prioridad baja |
| Predeterminada | Uso del ancho de banda restante |

La política debe evitar que el tráfico de usuarios invitados o tráfico no crítico consuma los recursos necesarios para las operaciones de la empresa.

---

## 8. Consideraciones de implementación

Antes de aplicar una política QoS se debe identificar:

1. Capacidad de cada enlace WAN.
2. Ancho de banda contratado con cada proveedor.
3. Aplicaciones críticas.
4. Consumo promedio y máximo de cada aplicación.
5. Comportamiento durante periodos de congestión.
6. Necesidades futuras de crecimiento.

No se recomienda asignar porcentajes de ancho de banda de manera arbitraria sin conocer primero la capacidad real de los enlaces.

---

## 9. Verificación de QoS

Una vez implementada una política, se deben revisar:

```cisco
show class-map
show policy-map
show policy-map interface
show running-config
```

La evidencia principal será `show policy-map interface`, ya que permite observar las clases y los contadores de tráfico procesado por la política.

---

## 10. Criterios de evaluación

Para comprobar el funcionamiento de QoS se pueden utilizar:

- Latencia.
- Jitter.
- Pérdida de paquetes.
- Utilización del enlace.
- Ancho de banda utilizado.
- Cantidad de paquetes procesados por cada clase.
- Comportamiento durante congestión.

---

## 11. Estado actual

| Elemento | Estado |
|---|---|
| Política QoS documentada | Propuesta |
| Clases de tráfico definidas | Sí |
| Prioridades definidas | Sí |
| Interfaces objetivo identificadas | Sí |
| `class-map` verificado | Pendiente |
| `policy-map` verificado | Pendiente |
| `service-policy` verificado | Pendiente |
| Pruebas de funcionamiento | Pendiente |

## 12. Conclusión

La política propuesta busca utilizar QoS como mecanismo de control para proteger el funcionamiento de las aplicaciones importantes de Logística Andina, principalmente sobre los enlaces WAN.

La prioridad debe centrarse en los servicios necesarios para la operación de la empresa y en la administración de la infraestructura, mientras que el tráfico de invitados y otros servicios no críticos debe recibir un tratamiento inferior.

La configuración definitiva se realizará únicamente después de verificar las necesidades de ancho de banda y las políticas actualmente presentes en los equipos.
