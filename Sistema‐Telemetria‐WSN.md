# SISTEMA DE TELEMETRÍA WSN PARA EL MONITOREO DE CALIDAD DEL AIRE (PM2.5)

**Autores:**
- Juanita Parra Suarez – ID: 0000325708  
- Alejandro Parra Galvis – ID: 0000322607  

---

## 1. INTRODUCCIÓN

### 1.1 Contexto del Problema
El monitoreo de la calidad del aire es un aspecto fundamental para la salud pública, especialmente en lo relacionado con partículas finas PM2.5, las cuales pueden ingresar al sistema respiratorio y causar enfermedades graves.

En este proyecto se propone el diseño e implementación de un sistema de telemetría basado en redes de sensores inalámbricos (WSN), capaz de capturar, transmitir y visualizar datos ambientales en tiempo real.

---

### 1.2 Justificación
El uso de tecnologías IoT permite implementar soluciones escalables y de bajo costo para el monitoreo ambiental. En particular, el uso de protocolos ligeros como MQTT optimiza el consumo de recursos y mejora la eficiencia en la transmisión de datos.

---

### 1.3 Objetivos

**Objetivo General:**
Diseñar un sistema de telemetría basado en WSN para el monitoreo de calidad del aire.

**Objetivos Específicos:**
- Implementar comunicación eficiente mediante MQTT.
- Simular la red en Cisco Packet Tracer.
- Validar la transmisión de datos en tiempo real.
- Analizar el comportamiento del sistema.

---

### 1.4 Roles del Equipo

- **Juanita Parra Suarez:** Diseño de arquitectura y documentación.
- **Alejandro Parra Galvis:** Implementación, simulación y configuración de dispositivos.

---

## 2. DISEÑO DEL SISTEMA

### 2.1 Arquitectura IoT

El sistema está basado en una arquitectura de tres capas:

1. **Capa de Percepción:**
   Sensores de temperatura, humo (PM2.5 simulado) y humedad conectados a microcontroladores (MCU).

2. **Capa de Red:**
   Gateway IoT y routers encargados de transmitir la información hacia el servidor.

3. **Capa de Aplicación:**
   Servidor que actúa como Broker MQTT y una laptop como cliente suscriptor.

---

### 2.2 Protocolo de Comunicación

Se seleccionó **MQTT (Message Queuing Telemetry Transport)** debido a:

- Bajo consumo de ancho de banda  
- Arquitectura publicación/suscripción  
- Alta eficiencia en entornos IoT  

Se descartó HTTP debido a su alto overhead.

---

### 2.3 Funcionamiento del Sistema

El sistema opera de la siguiente manera:

1. Los sensores capturan datos ambientales (temperatura, humedad, humo).
2. Los datos son enviados al MCU.
3. El MCU actúa como **Publisher MQTT**.
4. Los datos son enviados al Broker MQTT alojado en el servidor.
5. La laptop actúa como **Subscriber**, recibiendo los datos en tiempo real.

Ejemplo de tópico MQTT:

air/pm25/nodo1

Donde:
- air → tipo de sistema
- pm25 → variable medida
- nodo1 → dispositivo que envía los datos


---

### 2.4 Flujo de Datos

1. Sensor → MCU  
2. MCU → Gateway IoT  
3. Gateway → Router → Internet (simulado)  
4. Internet → Servidor (Broker MQTT)  
5. Servidor → Laptop (Subscriber)  

---

## 3. IMPLEMENTACIÓN Y SIMULACIÓN

### 3.1 Topología de Red

Figura 1. Topología del sistema IoT implementado en Cisco Packet Tracer.

<img width="1612" height="688" alt="image" src="https://github.com/user-attachments/assets/c0332b5f-b09f-4635-8603-ac02b69208c1" />


---

### 3.2 Configuración de Red

| Dispositivo | IP | Función |
|------------|----|--------|
| Server | 192.168.1.10 | Broker MQTT |
| Gateway | 192.168.1.1 | Acceso IoT |
| Laptop | 192.168.1.11 | Subscriber |
| MCU | 192.168.1.12 | Publisher |

---

### 3.3 Validación del Sistema

Se realizaron las siguientes pruebas:

- **Prueba de conectividad:** Ping exitoso entre dispositivos.
- **Prueba de comunicación MQTT:** Envío y recepción correcta de datos.
- **Prueba de estabilidad:** Conexión continua sin pérdidas.

---

### 3.4 Evidencia de Funcionamiento

- Recepción de datos en tiempo real en la laptop.
- Transmisión continua desde los sensores.
- Comunicación estable mediante MQTT.

---

## 4. ANÁLISIS DE RESULTADOS

El sistema demuestra que:

- MQTT es altamente eficiente para IoT.
- La arquitectura WSN permite escalabilidad.
- La simulación valida la viabilidad del diseño.

---

## 5. CONCLUSIONES

- Se logró implementar un sistema funcional de monitoreo.
- MQTT permite transmisión eficiente y en tiempo real.
- La simulación confirma la correcta integración de sensores y red.
- El sistema puede ser implementado en escenarios reales.

---

## 6. TRABAJO FUTURO

- Implementación en hardware real (ESP32, Arduino).
- Integración con plataformas cloud.
- Desarrollo de aplicación móvil.
- Inclusión de más sensores ambientales.

---

## 7. REFERENCIAS 

[1] World Health Organization, “Ambient (outdoor) air pollution,” 2024.  

[2] D. Hanes, G. Salgueiro, P. Grossetete, R. Barton, J. Henry, *IoT Fundamentals: Networking Technologies, Protocols, and Use Cases for the Internet of Things*, Cisco Press, 2017.  

[3] OASIS, “MQTT Version 3.1.1,” 2014. [Online]. Available: http://docs.oasis-open.org/mqtt/mqtt/v3.1.1/mqtt-v3.1.1.html
[4] IEEE, “IEEE Standard for an Architectural Framework for the Internet of Things (IoT),” IEEE Std 2413-2019.
[5] OpenAI, “ChatGPT (modelo GPT-5.3),” 2026. [Online]. Available: https://chat.openai.com/


## 8. USO DE HERRAMIENTAS DE IA

Se utilizó la herramienta ChatGPT de OpenAI como apoyo para la estructuración del documento, redacción técnica y organización del contenido, sin afectar el desarrollo conceptual del proyecto.

## SESIÓN DE ACTA
Acta completa del proyecto:  
[Ver acta en PDF](PEGA_AQUI_EL_LINK)https://github.com/juanitapasu/Reinforcement-Activity-2.2/blob/main/IOT%20Acta%20de%20Reunion%20V2.pdf