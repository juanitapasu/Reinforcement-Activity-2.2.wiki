# WIKI: SISTEMA DE TELEMETRÍA WSN PARA EL MONITOREO DE CALIDAD DEL AIRE (PM2.5)

---

## 1. INTRODUCCIÓN Y ROLES

### 1.1 Contexto del Desafío
El monitoreo de material particulado de 2.5 micras (PM2.5) es una prioridad de salud pública, dado que estas partículas pueden penetrar profundamente en el sistema respiratorio [1]. Este proyecto diseña una infraestructura de red robusta para capturar, transmitir y visualizar estos datos mediante nodos inteligentes y protocolos de baja latencia.

### 1.2 Equipo de Trabajo (Acta de Roles)
* **Juanita Parra:** Líder de Arquitectura. Responsable del diseño de la red y documentación técnica.
* **Alejandro Parra:** Ingeniero de Implementación. Responsable de la simulación en Packet Tracer y programación de MCUs.

---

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

---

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