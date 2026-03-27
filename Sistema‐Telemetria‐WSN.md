# WIKI: SISTEMA DE TELEMETRÍA WSN PARA EL MONITOREO DE CALIDAD DEL AIRE (PM2.5)

---

## 1. INTRODUCCIÓN Y ROLES

### 1.1 Contexto del Desafío
El monitoreo de material particulado de 2.5 micras (PM2.5) es una prioridad de salud pública, dado que estas partículas pueden penetrar profundamente en el sistema respiratorio [1]. Este proyecto diseña una infraestructura de red robusta para capturar, transmitir y visualizar estos datos mediante nodos inteligentes y protocolos de baja latencia.

### 1.2 Equipo de Trabajo (Acta de Roles)
* **Juanita Parra:** Líder de Arquitectura. Responsable del diseño de la red y documentación técnica.
* **Alejandro Parra:** Ingeniero de Implementación. Responsable de la simulación en Packet Tracer y programación de MCUs.

---

### 1.3 Justificación

La contaminación del aire por partículas PM2.5 representa un riesgo significativo para la salud humana, especialmente en zonas urbanas. La implementación de sistemas de monitoreo en tiempo real permite la toma de decisiones informadas y la generación de alertas tempranas.

El uso de redes de sensores inalámbricos (WSN) reduce costos de infraestructura, mejora la escalabilidad del sistema y permite el despliegue en múltiples ubicaciones de forma eficiente.
### 1.4 Objetivos

**Objetivo General:**
Diseñar un sistema de telemetría basado en WSN para el monitoreo de la calidad del aire (PM2.5).

**Objetivos Específicos:**
- Implementar comunicación eficiente usando MQTT.
- Simular la red en Cisco Packet Tracer.
- Validar la transmisión de datos en tiempo real.
- Analizar el comportamiento del sistema bajo condiciones simuladas.

## 2. DISEÑO DE LA CONECTIVIDAD (PASO 1)

### 2.1 Investigación de Protocolos (Estado del Arte)
Se investigaron protocolos estándar para garantizar una solución de ingeniería óptima según los requisitos del ecosistema IoT:

* **HTTP/REST:** Descartado por su alta latencia y el tamaño excesivo de los encabezados (overhead).
* **MQTT (Message Queuing Telemetry Transport):** **Seleccionado.** Usa modelo publicación/suscripción, bajo consumo de ancho de banda y energía.

### 2.2 Arquitectura y Ecosistema IoT
La solución se basa en una arquitectura de tres capas:

1. **Capa de Percepción:** Sensores PM2.5 y MCUs (Publishers).
2. **Capa de Red:** Gateway que conecta la WSN con el Broker.
3. **Capa de Aplicación:** Broker MQTT + Laptop (Subscriber).

Ejemplo de topic:
air/pm25/nodo1 
Ventajas de MQTT:
- Bajo consumo de ancho de banda
- Alta eficiencia energética
- Ideal para IoT
- Comunicación desacoplada

### 2.3 Funcionamiento del Protocolo MQTT

MQTT funciona bajo un modelo de publicación/suscripción donde:

- **Publisher:** Dispositivo que envía datos (MCU).
- **Broker:** Servidor que gestiona los mensajes.
- **Subscriber:** Cliente que recibe los datos.


### 2.4 Flujo de Datos del Sistema

1. El sensor mide la concentración de PM2.5.
2. El MCU procesa la señal.
3. El MCU publica el dato al Broker MQTT.
4. El Broker distribuye la información.
5. La Laptop recibe y visualiza los datos.

Este flujo garantiza transmisión eficiente y en tiempo real.

---

## 3. PROCESO DE VALIDACIÓN (PASO 2)

### 3.1 Implementación en Cisco Packet Tracer

| Dispositivo | Interfaz | Dirección IP | Gateway | Función |
|------------|---------|-------------|---------|--------|
| Broker Server | FE 0 | 192.168.1.10 | --- | Broker |
| Gateway | Wireless | 192.168.1.1 | --- | Acceso IoT |
| Laptop | Wireless | 192.168.1.11 | 192.168.1.1 | Subscriber |
| MCU_Sensor | Wireless | 192.168.1.12 | 192.168.1.1 | Publisher |

### 3.2 Evidencia de funcionamiento

* **Ping exitoso** entre laptop y servidor.
* **Mensajes MQTT** enviados desde el MCU al Broker.

> **Nota:** Insertar aquí capturas de pantalla.

### 3.3 Pruebas Adicionales

- **Prueba de latencia:** Se verificó el tiempo de respuesta del envío de datos.
- **Prueba de estabilidad:** Se evaluó la conexión continua entre nodos.
- **Prueba de pérdida de paquetes:** Se comprobó la integridad de los datos transmitidos.

---

## 4. CONCLUSIONES

- MQTT es un protocolo eficiente para sistemas IoT.
- La arquitectura en capas mejora la organización del sistema.
- La simulación en Packet Tracer valida la viabilidad del diseño.
- El sistema permite monitoreo en tiempo real con bajo consumo de recursos.
## 4. ANEXO: ACTA DE REUNIÓN (PASO 3)

| Sesión | Participantes | Temas | Acuerdos |
|--------|-------------|------|---------|
| 25/03 | Juanita & Alejo | Análisis | Uso de MQTT |
| 26/03 | Juanita & Alejo | Programación | División de tareas |
| 27/03 | Juanita & Alejo | Validación | Entrega final |

---

## 5. REFERENCIAS

[1] WHO, "Air pollution", 2024.  
[2] Hanes et al., *IoT Fundamentals*, Cisco Press, 2017.  
[3] OASIS, "MQTT 3.1.1", 2014.  
[4] IEEE Std 2413-2019.