# Deliverable 2: Solution design + Functionality preview
## 1. Architecture & Data
### 1.1. Deployment Diagram

<img width="788" height="697" alt="DD" src="https://github.com/user-attachments/assets/f3a88a43-ea45-49a2-bfd4-0de7122e82ae" />

### 1.2. Component Diagram 

<img width="1134" height="605" alt="image" src="https://github.com/user-attachments/assets/ca26a542-429a-4301-899b-d9a092b17747" />

### 1.3. Data Model

<img width="1379" height="612" alt="image" src="https://github.com/user-attachments/assets/9c6edc67-adc4-4fae-9623-f41fc0ef4d94" />


## 2. Mockups
### Home
<img width="525" height="469" alt="image" src="https://github.com/user-attachments/assets/6fd4a268-063b-47e8-b2c0-8248593300fb" />

### Inventory
<img width="532" height="470" alt="image" src="https://github.com/user-attachments/assets/f4ab53d7-fef8-4f75-b848-4966d2150496" />

### Sales
<img width="1057" height="579" alt="image" src="https://github.com/user-attachments/assets/834e2ad7-a3ba-4c8b-80d3-d222849ef8bc" />

### Suppliers
<img width="525" height="471" alt="image" src="https://github.com/user-attachments/assets/21d5d093-786c-4362-96ae-44b2221e4d21" />

## 3. Repository 
Each requirement in this section is already updated in the repository.

## 4. Video
[Click aquí](https://youtu.be/w_3lrUW_Bas?si=H5QuSGc8u4SAV9Ja)

## 5. Project management 
### Report Retrospective
#### 1. What should we continue to do (best practices)?
- Maintain local validation before pushing, which has reduced repository errors.  
- Continue following the defined Django architecture (**apps separation, models, views, templates**) to keep the codebase organized.  
- Keep holding short, focused sync meetings to ensure alignment.  
- Continue documenting functionalities in the **README.md** and maintaining consistency in styles (color palette, button design, etc.).  

---

#### 2. What should we start doing (process improvements)?
- Progressively implement **automated tests** starting with the most critical cases (suppliers, inventory).  
- Define a guide for **commit and branch naming conventions** to standardize the Git workflow.  
- Add clearer and centralized user feedback messages for create/edit/delete actions, ensuring a consistent alert system.  
- Preload **sample suppliers and products** to speed up development and validation.  

---

#### 3. What should we stop doing (process problems and bottlenecks)?
- Avoid confirmation messages stacking or repeating in forms (as happened in `supplier_entry`).  
- Stop leaving small tasks untracked; mark them as “In Progress” or “Blocked” on the board so the team is aware.  
- Avoid postponing minor usability improvements; address them within the sprint instead of accumulating them.  

---

The class assignments are up to date in the wiki and can be found in the Homeworks section. Likewise, the details of the weekly meetings, including each member’s responses, are available in the Weeklys section of the wiki.
