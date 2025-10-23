# 🧩 Arquitectura del Núcleo Simulado – *Kernel-Sim*

## 🎯 Propósito
Esta página describe la **arquitectura interna de Kernel-Sim**, explicando los módulos principales del núcleo, sus relaciones y los contratos entre ellos.  
Sirve como guía para entender cómo el simulador representa el comportamiento de un sistema operativo real.

---

## 🧱 Estructura General

El proyecto se divide en los siguientes componentes principales:

| Componente | Descripción |
|-------------|-------------|
| **CLI (Command Line Interface)** | Recibe los comandos del usuario (`run`, `status`, etc.) y los envía al núcleo simulado. |
| **Núcleo Simulado (Kernel-Sim)** | Coordina los módulos internos del sistema operativo. |
| **CPU** | Simula la ejecución y planificación de procesos. |
| **Memoria** | Administra la asignación y liberación de espacios en memoria. |
| **I/O (Entrada/Salida)** | Maneja operaciones de dispositivos simulados (lectura, escritura, etc.). |
| **Disco** | Representa el almacenamiento persistente o archivos simulados. |

---

## 🧩 Módulos y Contratos


<img width="1052" height="662" alt="Captura de pantalla 2025-10-23 015325" src="https://github.com/user-attachments/assets/883248ff-7bd4-46c1-b267-27061801232f" />


---

### 🔗 Relaciones entre módulos

| Relación | Descripción |
|-----------|-------------|
| **CPU ↔ Memoria** | La CPU solicita memoria para crear procesos, leer datos y liberar espacio al finalizar. |
| **CPU ↔ I/O** | El CPU envía solicitudes de entrada/salida (leer, escribir) y recibe interrupciones cuando terminan. |
| **I/O ↔ Disco** | El módulo I/O usa el Disco para simular operaciones de lectura y escritura de archivos o bloques de datos. |
| **Memoria ↔ Disco** | Se usa para simular *swap* o la carga de programas desde almacenamiento. |
| **CLI ↔ Núcleo** | La CLI interpreta comandos del usuario y los envía al Coordinador del Núcleo como llamadas al sistema. |

---

## ⚙️ Coordinador del Núcleo

El **Coordinador del Núcleo** es el componente encargado de:
- Crear, destruir y sincronizar procesos simulados.  
- Coordinar los módulos **CPU**, **Memoria**, **I/O** y **Disco**.  
- Manejar interrupciones, bloqueos y colas de ejecución.  

---

## 🧠 Flujo de ejecución

1. El **usuario** ejecuta un comando desde la **CLI**.  
2. La **CLI** traduce el comando a una acción dentro del **Núcleo Simulado**.  
3. El **Coordinador** determina qué módulos deben intervenir.  
4. **CPU**, **Memoria**, **I/O** y **Disco** colaboran según la operación.  
5. Los resultados se muestran en la **CLI**
