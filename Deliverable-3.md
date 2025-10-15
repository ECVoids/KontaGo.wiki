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


### Color palette
### Other elements
### Interface Screenchots

