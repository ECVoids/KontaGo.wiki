# Deliverable 1: Project definition and Software Requirements Specification
## 1. Introduction

### 1.1. Product Perspective

**General Overview:**  
KontaGo is a standalone web application designed for small merchants and entrepreneurs who need a simple way to manage sales, inventory, and finances. While it can operate independently, it can also integrate with external systems such as payment gateways, accounting software, or electronic invoicing modules.

**Relationship to Larger System:**  
In a broader ecosystem, KontaGo can be part of a business management environment that includes:  
- Electronic invoicing system  
- Payment gateways  
- E-commerce platforms  

**Interfaces:**

a) **System interfaces:**
- API REST integration with payment gateways and electronic invoicing systems.

b) **User interfaces:**
- Responsive web interface accessible from PC and mobile.
- Simple and intuitive design with clear menus and smart filters.

c) **Hardware interfaces:**
- Compatible with standard PCs, mobile devices, and USB/Bluetooth barcode scanners.

d) **Software interfaces:**
- Compatible with modern browsers.
- Integrable with accounting software via API.

e) **Communications interfaces:**
- HTTPS protocol for secure communication.
- JWT-based authentication.

f) **Memory:**
- Minimal consumption and cloud-based storage.

g) **Operations:**
- 24/7 operation with scheduled maintenance windows.

h) **Site adaptation requirements:**
- Initial configuration for language, currency, and tax rate.

---

### 1.2. Product Functions

The system will provide:  
- Inventory management with creation, editing, and deactivation of products.  
- Sales recording and tracking.  
- Automatic stock update after each sale.  
- Financial and sales report generation.  
- Notifications when stock reaches the defined minimum level.  
- Smart filters for searching by category, name, or stock.  
- Dashboard with key performance indicators (total sales, low-stock items, etc.).  
- Expense tracking with category classification.  
- Supplier management and product association.  

---

### 1.3. User Characteristics

- **Small merchants and entrepreneurs:**  
  - Education level: varies, mostly secondary or technical.  
  - Technical expertise: low to medium.  
  - Require simple interfaces and usage guidance.

- **Business administrators:**  
  - Education level: technical or university degree.  
  - Technical expertise: medium (frequent use of spreadsheets and mobile apps).  

---

### 1.4. Limitations

a) **Regulatory policies:**  
- Compliance with local tax regulations.

b) **Hardware limitations:**  
- Requires internet connection and devices compatible with modern browsers.

c) **Interfaces to other applications:**  
- Integration with accounting or invoicing software depends on public APIs.

d) **Parallel operation:**  
- Supports multiple concurrent users in real time.

e) **Audit functions:**  
- Immutable logging of transactions and inventory changes.

f) **Control functions:**  
- Roles and permissions to restrict access to certain features.

g) **Signal handshake protocols:**  
- Not applicable, since no low-level physical communication protocols are used.

h) **Quality requirements:**  
- Minimum availability of 99%.  
- User action response time < 2 seconds.

i) **Criticality of the application:**  
- Medium: affects business decisions but does not involve life-threatening risks.

j) **Safety and security considerations:**  
- HTTPS usage, encrypted passwords, and daily backups.

k) **Physical/mental considerations:**  
- Accessible interface, readable colors, and intuitive navigation to prevent visual and cognitive fatigue.


## 2. References

#### a) Supporting or background information:
This project aims to address the complexity of traditional POS systems by offering a streamlined and AI-assisted inventory management tool. The solution is particularly relevant for small businesses and local merchants who require:

- **Low learning curve**  
- **Real-time stock tracking**  
- **AI recommendations** for stock, pricing, and sales strategies  

The idea is supported by studies showing that over 60% of small businesses avoid POS adoption due to cost and complexity (Source: Small Business Trends, 2023).

---

#### b) Problem to be solved by the software
Small and medium-sized merchants often lack affordable and simple tools to track inventory and sales. Manual management increases the risk of stock errors, expired products, and lost sales opportunities. This system will simplify these tasks while leveraging AI for better decision-making.

---

#### c) Special packaging instructions
- The codebase must be delivered in a single GitHub repository in compliance with **DCR-01**.  
- The Django project will be packaged with all dependencies listed in a **requirements.txt** file.  
- For deployment, a **Docker container** will be provided with environment variables for database credentials and security keys.  
- No proprietary or export-restricted software is included, ensuring compliance with **DCR-03**.  
- Initial loading scripts for database setup will be included in `/scripts/init_db.py`.  

---

We also identified research studies showing that food often sustains damage at various stages of the supply chain. This is frequently due to ineffective or inefficient product management. Several of these studies, among others, delve into and analyze this issue in depth:

- **F. Sgarbossa, A. Romsdal, O. E. Oluyisola y J. O. Strandhagen**, «Chapter 16 - Digitalization in production and warehousing in food supply chains» of *The Digital Supply Chain*, Elsevier, 2022, pp. 273-287.  
- **H. Trollman, F. Bader, Y. Luo, G. Garcia-Garcia, S. Jagtap, C. Parra-López, J. Colwill y F. Trollman**, «Chapter 4 - Food Safety 4.0» de *Food Industry 4.0*, Academic Press, 2024, pp. 61-81.  
- **K. Liljestrand**, «Logistics solutions for reducing food waste» de *International Journal of Physical Distribution & Logistics Management*, Emerald Publishing Limited, 2017, pp. 318-339.  
- **S. Macnaughton, M. Barthel y J. Parfitt**, *Food waste within food supply chains: quantification and potential for change to 2050*, The Royal Society, 2010.  


## 3. Specific requirements
### 3.1. Functions
- **FR-01**: If a new user wants to access the system, the system shall allow the user to register by providing an username, and password
- **FR-02**: The system shall provide users with the ability to log in into their accounts, if and only if, they had been created before; not giving access when fields are filled incorrectly
- **FR-03**: The system shall display the available amount of the products, updating it each time units of that product enter and leave the company through a sale
- **FR-04**: The system shall provide users with the ability to register the entry of products, whether it's a new product or new units of an existing one
- **FR-05**: The system shall provide users with the ability to register the takeout of products, reducing the units available of that product
- **FR-06**: The system shall provide smart filters to search products by name, category, and supplier
- **FR-07**: The system shall suggest the handling of the product based on the food category given to it, through the AI inventory assistance
- **FR-08**: The system should display an image of the products if and only if there is an image stored of it
- **FR-09**: The system should display selling suggestions based on analytics of the stored data through the AI inventory assistance
- **FR-10**: The system should collect data to create graphics with important information about the products and operations
- **FR-11**: In case stock of a product reaches the minimum defined level, the system shall send a notification to the user
- **FR-12**: The system should notify the expiration of products in the inventory
- **FR-13**: While a user is registering a new product, the system could estimate a suggested price for the product using AI
- **FR-14**: The system shall allow users to register suppliers and associate them with specific products
- **FR-15**: The system shall analyze stock trends and recommend optimal product quantities and restock dates, through the AI inventory assistance
- **FR-16**: The system shall allow exporting inventory data in pdf for external analysis or backup purposes
- **FR-17**: The system shall alert the user about slow-moving or obsolete inventory based on sales and time in stock, through the AI inventory assistance
- **FR-18**: If a product is linked to multiple suppliers, the system shall allow comparison of supplier prices to recommend the best restocking option
- **FR-19**: The system shall let the user record each sales transaction including date, products, and the sold quantity of each
- **FR-20**: The system could provide the user with the ability to register the information of the suppliers of a company
### 3.2. Usability requirements
- **UR-01**: The system shall guarantee that all audit logs (user activity, sales, inventory changes) are immutable and securely stored.
- **UR-02**: The system shall provide a user interface that is simple and intuitive for non-technical users.
- **UR-03**: WHILE under normal load, the system SHALL respond to user actions in less than 2 seconds.
- **UR-04**: The system shall allow a new user to complete the entire registration process in no more than three (3) clicks from the initial registration screen.
- **UR-05**: The system shall allow users to complete product sales registration tasks with an error rate of 0%.
### 3.3. Logical database requirements
- **LDR-01**: The database SHALL store information about products, including name, description, stock level, category and supplier.
- **LDR-02**: Stock data SHALL be accessible for reporting purposes in real-time.
- **LDR-03**: Each sale record in the database shall be linked to one or more product entries, maintaining referential integrity.
- **LDR-04**: The system shall enforce that stock levels cannot drop below zero during any transaction or inventory update.
- **LDR-05**: The system shall retain all generated sales reports for a minimum of 1 month.
### 3.4. Constraints
- **DCR-01**: The system shall be stored in the same GitHub repository.
- **DCR-02**: The system shall be developed with Python and Django.
- **DCR-03**: The system should use open-source software to avoid license costs.

## 4. Video :[ Click here](https://youtu.be/3KZ4opInneQ?si=ahpH5sSFCWiEBwIw)

## 5. Project management
### Weekly 4:[ Click here](https://youtube.com/shorts/5MDiAAi4Gno?si=s9jOUyA_PycQLJEm)

### Report Retrospective
#### a) What should we continue to do (best practices)?
- Maintain the practice of testing features locally before pushing to the repository.  
- Continue following the defined Django architecture (**apps separation, models, views, templates**) to keep the codebase organized.  
- Keep holding short daily/weekly syncs to ensure everyone is aligned with the sprint goals.  

---

#### 2. What should we start doing (process improvements)?
- Implement automated testing for critical features (e.g., product stock updates, login, and registration).  
- Begin using feature branches for each new functionality to avoid merge conflicts.  
- Add more detailed documentation in the **README.md** to help onboard new contributors faster.  

---

#### 3. What should we stop doing (process problems and bottlenecks)?
- Avoid leaving tasks halfway without updating their status in the sprint board.  
- Avoid long unproductive meetings — focus on short, goal-oriented discussions.  

---

The class assignments are up to date in the wiki and can be found in the Homeworks section. Likewise, the details of the weekly meetings, including each member’s responses, are available in the Weeklys section of the wiki.
 