# Deliverable 3: MVP
## 1. Architecture & Data
### 1.1. Deployment Diagram

![Untitled (1)](https://github.com/user-attachments/assets/d81a9349-5738-4cb2-a007-c412026df2bc)


In this version of the deployment diagram, significant adjustments were made to improve the accuracy and consistency of the model. The Client Mobile node was explicitly incorporated, reflecting interaction from mobile devices through browsers compatible with HTML5, CSS3, and JavaScript. In addition, the component organization within the Django environment was finalized and confirmed, ensuring that each module (Account, Inventory, Invoices, and Analytics) was correctly represented within the server’s execution environment. The database structure and its models were also defined and consolidated, specifying the schemas and their relationship with the SQLite persistence component. Furthermore, information about the server was added, including the operating system (Debian 12), the deployment environment in GCP, and the installation requirements. Finally, the positioning of the main elements —devices, database, and execution environments— was corrected to comply with standard UML notation and to more accurately reflect the actual architecture of the deployed system.

### 1.2. Component Diagram 

![Untitled (2)](https://github.com/user-attachments/assets/9f975967-c65e-436d-b9e6-d6c28e7f493f)

The system is structured around four main Django applications, each responsible for a specific functional area. The Account app manages user registration, authentication, and session control; the Inventory app handles the visualization and management of product stock and related operations; the Invoices app is responsible for creating and recording sales invoices; and the Analytics app manages the logic behind data visualization, generating stock analyses and insights powered by AI. The diagram was organized so that each application is represented as a distinct block, clearly showing how their programmed functionalities are interconnected within the overall system architecture.

### 1.3. Data Model

![Diagrama en blanco](https://github.com/user-attachments/assets/7b30ad4d-56bc-4606-8556-455acccf7a9b)

The code and data models of each component were carefully reviewed to create the corresponding classes and accurately understand their relationships, since the previous version contained several errors in this regard. During this process, the cardinality of each relationship was also taken into account to ensure consistency and correctness in the data model.

## 2. Corporate Image
### Logo
![KontaGoLogo](https://github.com/user-attachments/assets/ad69db26-b8bf-4137-be63-fa0e0e613873)

### Slogan
"Inventario inteligente & Manager de finanzas"

### Color palette
#f5f0e6 - Fondo principal de varias vistas
#3e2723 - Texto principal, hover y encabezados
#4b2e2e - Encabezados, botones y títulos
#fffaf3 - Fondo de tarjetas y formularios
#d9c7a6 - Bordes y acentos
#f7efe2 - Fondo de formularios o filtros
#6d4c41 - Botones secundarios y enlaces
#5d4037 - Hover de botones secundarios
#395f3a - Botón de reabastecimiento
#a5473c - Botón de alertas
#8d3c2b - Botón eliminar producto
#6e2c1a - Hover eliminar producto
#a97155 - Botones principales y enlaces
#8b5e3c - Hover botones principales
#fff3cd - Fondo alerta warning
#d4edda - Fondo alerta success
#155724 - Texto en alerta de éxito
#f8d7da - Fondo alerta error
#721c24 - Texto alerta de error
#ffeeba - Borde alerta warning
#c3e6cb - Borde alerta success
#f5c6cb - Borde alerta error
#856404 - Texto alerta warning
#ccc - Bordes de inputs
#fff - Texto, fondos y elementos neutros
#5c3d2e - Texto principal en home e invoices
#fdf6e3 - Fondo en home e invoices
#d9a066 - Encabezado home e invoices
#d17a22 - Botón proveedores y agregar fila
#6a994e - Botón de facturas
#fff8e7 - Fondo principal de tarjetas home
#f1e0c5 - Fondo de pie de página y carrito
#7b553c - Botón IA sugerencias ventas
#5b4d40 - Botón IA gráficas
rgba(169,113,85,.18) - Sombra al enfocar input
rgba(0,0,0,.1) - Sombra de tarjetas
rgba(169,113,85,.12) - Hover de link limpiar
#4e342e - Texto secundario
#9b8b7a - Placeholder inputs

### Other elements
📊 - Título de análisis de ventas y botón a gráficas
⬅ - Enlaces de volver a inventario o inicio
🔄 - Recomendaciones de reabastecimiento
💡 - Sugerencias de venta inteligente
⚠️ - Análisis de inventario lento
📦 - Ver inventario
🏢 - Ver proveedores
🧾 - Manejo de facturas / registrar factura
➕ - Crear producto / añadir unidad / agregar producto
📄 - Exportar PDF buscador
💰 - Sugerencia de ventas (IA)
🤖 - Reabastecimiento (IA)
🗑 - Eliminar producto
📋 - Sugerencias de almacenamiento
🛒 - Carrito
📜 - Ver facturas registradas

### Interface Screenshots
<img width="1348" height="585" alt="image" src="https://github.com/user-attachments/assets/286a04d9-6ec1-4341-a98d-8d1b74140667" />

<img width="1350" height="581" alt="image" src="https://github.com/user-attachments/assets/66707c50-43cf-4541-a748-f28faff0d517" />

<img width="1365" height="582" alt="image" src="https://github.com/user-attachments/assets/be633ed3-6eb9-4c81-8dd7-d7610e18184d" />

<img width="1350" height="580" alt="image" src="https://github.com/user-attachments/assets/a00a04a3-bac1-4439-ba94-de01bcf6a7db" />

## 3. Repository
This item is taken care of.

## 4. Video

## 5. Project Management
### Report Retrospective
#### 1. What should we continue to do (best practices)?
We should continue prioritizing clear communication, solid planning, and consistent team verification. These practices have kept our workflow organized and reduced misunderstandings. By maintaining transparent discussions and checking progress together, we make sure every member is aligned with the team’s goals and deadlines.

---

#### 2. What should we start doing (process improvements)?
We should start implementing short retrospective sessions after each major task or sprint. These quick check-ins would help us identify what worked well and what could be improved right away, rather than waiting until the end of the project. Additionally, introducing lightweight documentation habits could help new team members onboard faster and ensure knowledge doesn’t get lost over time.

---

#### 3. What should we stop doing (process problems and bottlenecks)?
We should stop working in isolation and delaying feedback until the last moment. When we wait too long to review each other’s work, small issues can grow into major blockers. Instead, we should avoid long silences in communication and prevent overlapping efforts by sharing progress early and collaborating more continuously.

---

The class assignments are up to date in the wiki and can be found in the Homeworks section. Likewise, the details of the weekly meetings, including each member’s responses, are available in the Weeklys section of the wiki.

