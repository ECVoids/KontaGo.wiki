# Deliverable 3: MVP
## 1. Architecture & Data
### 1.1. Deployment Diagram

![Untitled (1)](https://github.com/user-attachments/assets/a968021d-21d1-47af-8a0b-b2d97eede9df)


En esta versión del diagrama de despliegue se realizaron ajustes significativos para mejorar la precisión y la coherencia del modelo. Se incorporó explícitamente el nodo Client Mobile, reflejando la interacción desde dispositivos móviles mediante navegadores compatibles con HTML5, CSS3 y JavaScript. Además, se finalizó y confirmó la organización por componentes dentro del entorno Django, garantizando que cada módulo (Account, Inventory, Invoices y Analytics) quedara correctamente representado dentro del entorno de ejecución del servidor. Igualmente, se definió y consolidó la organización de la base de datos y sus modelos, especificando los esquemas y su relación con el componente de persistencia SQLite. También se agregó información del servidor, incluyendo el sistema operativo (Debian 12), el entorno de despliegue en GCP y los requerimientos de instalación. Finalmente, se corrigió el posicionamiento de los elementos principales —devices, database y execution environments— para cumplir con la notación estándar UML y reflejar con mayor precisión la arquitectura real del sistema desplegado.

### 1.2. Component Diagram 

<img width="1134" height="605" alt="image" src="https://github.com/user-attachments/assets/ca26a542-429a-4301-899b-d9a092b17747" />

### 1.3. Data Model

<img width="1379" height="612" alt="image" src="https://github.com/user-attachments/assets/9c6edc67-adc4-4fae-9623-f41fc0ef4d94" />