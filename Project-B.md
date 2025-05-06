# 🎓 **Project B – Student Performance** (35%)   

This project focuses on designing a **Java console application** to help manage **student grades and marks** for university modules. It allows users to **track student performance**, input and update marks and calculate grades automatically. The system is built with **object-oriented principles**, ensuring smooth data handling and a structured approach to managing student records.
 

| 🎯 **Learning Outcome** | 🖊️ **Description** |  
|----------------------|-----------------|  
| ✅ **LO2** | Construct logically and syntactically correct programs by utilizing appropriate programming constructs, notations and conventions. |  
| ✅ **LO3** | Demonstrate systematic testing of programmed solutions to identify and correct syntax, semantic and logical errors. |  
| ✅ **LO4** | Present effective use of modeling standards to represent system structure, behavior and interaction. |  

---

## 🎨 Design  

The design section provides a **visual overview** of the Student Performance application, including **use-case interactions** and **system structure** using UML diagrams.  

---

<details>
<summary><b>📌 🎭 Use-Case Diagram 🔽</b></summary>  

&nbsp;  

The **Use-Case Diagram** visually represents how users interact with the **Student Marks and Grades Management System**. It **illustrates key functionalities** such as **managing students, managing modules, managing student marks, calculating grades, calculating module statistics and displaying grade profiles**.  
 

| 📷 **Use-Case Diagram** |
|------------------------|
| ![project-b drawio (1)](https://github.com/user-attachments/assets/351c4534-7356-4584-811a-eb2b90212511) |

</details>  

---

<details>
<summary><b>📌 📝 Use-Case Descriptions 🔽</b></summary>  

&nbsp;  

Below is a **detailed breakdown** of each use case, describing **what happens in different user interactions** with the system.

| 🎯 **Use Case Name**          | 👤 **Primary Actor** | 📖 **Brief Description**                                            | 🔄 **Preconditions**                     | ✅ **Postconditions**                                                                 |
|------------------------------|------------------|--------------------------------------------------------------|--------------------------------------|----------------------------------------------------------------------------------|
| **➕ Add Student**           | Admin             | Allows the admin to add a new student to the system.            | The system is initialized.        | 🎓 The new student is successfully added to the system.                             |
| **✏️ Edit Student**         | Admin             | Enables the admin to edit the details of an existing student.   | The student exists in the system.    | 📋 The student's details are updated in the system.                               |
| **❌ Delete Student**       | Admin             | Allows the admin to delete a student from the system.           | The student exists in the system.    | 🗑️ The student is removed from the system.                                        |
| **➕ Add Module**           | Admin             | Allows the admin to add a new module to the system.             | The system is initialized.        | 📘 The new module is added to the system.                                          |
| **✏️ Edit Module**         | Admin             | Enables the admin to edit the details of an existing module.    | The module exists in the system.     | 📝 The module's details are updated in the system.                                |
| **❌ Delete Module**       | Admin             | Allows the admin to delete a module from the system.            | The module exists in the system.     | 🗑️ The module is removed from the system.                                         |
| **📝 Input Student Marks** | Admin             | Allows the admin to input marks for students in a specific module. | The student and module exist in the system. | 📊 The student's marks are recorded in the system.                                |
| **✏️ Update Student Marks**| Admin             | Enables the admin to update the marks of students.              | The student and module exist in the system. | 🔄 The student's marks are updated in the system.                                 |
| **📊 Display Student Grades**| Admin            | Displays the grades of students based on their marks.           | The student marks are recorded in the system. | 🎓 The grades of students are displayed.                                          |
| **📈 Calculate Module Statistics** | Admin       | Calculates mean, minimum and maximum marks for a specific module. | The marks for the module are recorded in the system. | 📊 The calculated statistics (mean, min and max marks) are displayed.            |
| **📊 Display Grade Profile** | Student         | Displays the grade profile (percentage of students achieving each grade). | The grades of all students in the module are recorded. | 📉 The grade profile is displayed with percentage breakdown by grade category (e.g., A, B, etc.). |



</details>  

---

<details>
<summary><b>📌 🏗️ UML-Class Diagram 🔽</b></summary>  

&nbsp;  

The **UML-Class Diagram** provides a **structural view** of the student module system. It **shows the relationships** between classes like **Student, Module, Mark and GradeCalculator**, illustrating their interactions and dependencies.  
  

| 📷 **UML-Class Diagram** |
|------------------------|
| ![projectB-uml](https://github.com/user-attachments/assets/7d92cb58-df13-4a04-a200-316f04eb621a) |

</details>  

---



## 🖥 Development  

The development section provides an **implementation overview** of the Student Performance application, demonstrating its **functionality** through a video that showcase key features and system behavior.

---


<details>
<summary><b>🔽 Watch the Video</b></summary>

<br>

[![Watch the Video](https://github.com/user-attachments/assets/5e40ee26-59c7-4651-9ff3-b9c1e4cf2584)](https://vimeo.com/1081159364)

<br>

</details>


---
## 🔍 Testing  

The **Testing** section evaluates the **functionality and reliability** of the Student Performance application. It includes **unit tests and black-box testing** with **screenshots of results.**  

---

<details>
<summary><b>📌 🧪 Unit Testing 🔽</b></summary>  

&nbsp;  


Unit testing ensures that **individual components of the student marks and grades system function correctly.** The following tests validate student and module creation, grade calculation, statistics generation and edge case handling.  

### **🎓 Test Student Creation**  

| ✅ - **Verifies that a student object is correctly created with an ID and name.** |  
|------------------------|  
| ![Screenshot 2025-04-22 174114](https://github.com/user-attachments/assets/ade6c386-292b-437c-ba07-bd2a71f31f29) |  

---  

### **📚 Test Module Creation**  

| 🎯 - **Ensures that a module object is correctly created with a module code and name.** |  
|------------------------|  
| ![Screenshot 2025-04-22 174644](https://github.com/user-attachments/assets/dcf68a05-5ba9-4dee-a6ce-d0dc7420b00a) |  

---  

### **📝 Test Add or Update Student Mark**  

| ✏️ - **Verifies that student marks are correctly added and updated.** |  
|------------------------|  
| ![Screenshot 2025-04-22 175124](https://github.com/user-attachments/assets/ccdff6c5-3c99-4ce8-bd3d-03266f64f77a) |  

---  

### **📊 Test Calculate Mean Mark**  

| 🔢 - **Checks that the mean mark is correctly calculated across students.** |  
|------------------------|  
| ![Screenshot 2025-04-22 175412](https://github.com/user-attachments/assets/fa3a5c63-ce0e-4e9d-a54e-7f2305ff4e9d) |  

---  

### **📉 Test Calculate Minimum & Maximum Marks**  

| 📈 - **Ensures that the system correctly determines the lowest and highest marks for a module.** |  
|------------------------|  
| ![Screenshot 2025-04-22 175853](https://github.com/user-attachments/assets/5c287633-b9c5-45d4-8ab8-e268748b9a8c) |  

---  

### **🎯 Test Grade Calculation**  

| 🏆 - **Verifies that marks are correctly classified into grades.** |  
|------------------------|  
| ![Screenshot 2025-04-22 180300](https://github.com/user-attachments/assets/0ac78f8a-1137-49c4-940f-23cbdd79fda9) |  

---  

### **📈 Test Grade Profile Calculation**  

| 🎭 - **Ensures that the grade profile correctly summarizes the percentage of students in each grade category.** |  
|------------------------|  
| ![Screenshot 2025-04-22 180629](https://github.com/user-attachments/assets/6da3f8f9-104f-4023-9108-7cfc10c3c854) |  

---  

### **🔍 Test Find Student**  

| 🏷️ - **Checks that students can be correctly retrieved using their ID.** |  
|------------------------|  
| ![Screenshot 2025-04-22 181312](https://github.com/user-attachments/assets/1f61645a-f49e-4d79-a198-636b1650e56c) |  

---  

### **🔍 Test Find Module**  

| 🏷️ - **Checks that modules can be correctly retrieved using their module code.** |  
|------------------------|  
| ![Screenshot 2025-04-22 181647](https://github.com/user-attachments/assets/8c05bf67-d027-4a04-acee-49d556546e22) |  

---  

### **🚫 Test Invalid Marks Handling**  

| ❌ - **Ensures that marks outside the valid range (0-100) are prevented.** |  
|------------------------|  
| ![Screenshot 2025-04-22 184611](https://github.com/user-attachments/assets/00be0a39-937c-4a6c-acbf-a4a0333bcf4d) |  

---

### **🗑️ Test Delete Module**  

| 🔄 - **Verifies that modules can be successfully removed from the system.** |  
|------------------------|  
| ![Screenshot 2025-04-22 185131](https://github.com/user-attachments/assets/4f05b218-6991-446b-8b1a-acb998188115) |  

---  

### **📭 Test Empty Student List**  

| ⚠️ - **Ensures the system handles an empty student list correctly.** |  
|------------------------|  
| ![Screenshot 2025-04-22 185747](https://github.com/user-attachments/assets/3d1ef6c0-5920-426e-ad01-2a167dfa2ee8) | 

---  

### 🎨 **Overall Screenshots in IDE**  
<details>
<summary>📌 Click to view 🔽</summary>  

&nbsp;  

📷 Below are **general screenshots** showing the unit tests running inside the development environment.  

![Screenshot 2025-04-22 223504](https://github.com/user-attachments/assets/1f1af504-f043-489e-af9a-6064d4e35791)

![Screenshot 2025-04-22 223719](https://github.com/user-attachments/assets/f2669d62-0e6a-4b0a-bd40-0f690b07ad59)

![Screenshot 2025-04-22 223837](https://github.com/user-attachments/assets/b71263e5-c03a-4669-92da-488a92855b38)
 
![Screenshot 2025-04-22 223925](https://github.com/user-attachments/assets/3567e669-bbc4-45b9-93af-17baf0db1009)


</details>  

</details>  

---

<details>
<summary><b>📌 🏴‍☠️ Black-Box Testing 🔽</b></summary>  

&nbsp;  

Black-box testing evaluates the **system’s functionality without looking at the internal code.** The tests check for **expected vs. actual results.**  

| 🆂 Test No | 📝 Proposed Test | 🎤 Data Entered | ✅ Expected Result | 🎯 Actual Result | 🖼️ Evidence | 🗒️ Comments |
|-----------|-----------------|----------------|--------------------|----------------|------------|----------|
| **1** | Add a new student | **Student ID:** 100190242 <br> **Name:** Sarah | "Student added successfully!" | ✅ Works as expected | Refer to Screenshot 1 | Adding students functions correctly. |
| **2** | Add a new module | **Module Code:** SWE4306 <br> **Module Name:** Game Development | "Module added successfully!" | ✅ Works as expected | Refer to Screenshot 2 | Modules added correctly. |
| **3** | Remove an existing student | **Student ID:** 100190217 | "Student removed successfully!" | ✅ Works as expected | Refer to Screenshot 3 | Removing students works properly. |
| **4** | Remove a non-existing student | **Student ID:** 999999999 | "Student not found!" | ✅ Works as expected | Refer to Screenshot 4 | Handles non-existing students gracefully. |
| **5** | Input marks for a student | **Student ID:** 100190221 (Diana) <br> **Module Code:** COM4301 (Maths For Computing) <br> **Mark:** 85 | "Mark has been added/updated successfully!" | ✅ Works as expected | Refer to Screenshot 5 | Adding marks works correctly. |
| **6** | Update an existing mark | **Student ID:** 100190221 (Diana) <br> **Module Code:** COM4301 (Maths For Computing) <br> **Mark:** 90 | "This student already has a mark for this module. Do you want to update the mark? (yes/no): Yes\nMark updated successfully!" | ✅ Works as expected | Refer to Screenshot 6 | Updates marks after user confirmation. |
| **7** | Display all students | - | A list of all students with their IDs and names (e.g., 100190217: Javeria, 100190218: Alice) is displayed. | ✅ Works as expected | Refer to Screenshot 7 | Displays students as intended. |
| **8** | Display grades for a module | Select Display Grades → **Module Code:** COM4301 | Grade details for each student (e.g., "Student: Diana <br> Mark: 90 <br> Grade: A (First Class)") displayed. | ✅ Works as expected | Refer to Screenshot 8 | Grade calculation and display are correct. |
| **9** | View module statistics | Select View Module Statistics → **Module Code:** SWE4304 (Databases) | "Module: Databases <br> Mean Mark: 75.00 <br> Minimum Mark: 50 <br> Maximum Mark: 100" | ✅ Works as expected | Refer to Screenshot 9 | Statistics calculated and displayed properly. |
| **10** | View grade profile | Select Display Grade Profile → **Module Code:** COM4302 (CS Fundamentals) | "A (First Class): 33.33% (1 student), D (Third Class): 33.33% (1 student)" | ✅ Works as expected | Refer to Screenshot 10 | Grade profile percentages are calculated accurately. |
| **11** | Add invalid marks | **Student ID:** 100190240 (William) <br> **Module Code:** SWE4305 (OO Programming) <br> **Mark:** -10 | "Error: Marks should be between 0 and 100." | ✅ Works as expected | Refer to Screenshot 11 | Handles invalid mark inputs correctly. |
| **12** | Delete a module | **Module Code:** SWE4303 (Computing Infrastructure) | "Module removed successfully!" | ✅ Works as expected | Refer to Screenshot 12 | Module deletion tested and confirmed. |
| **13** | Print all modules | - | A list of all modules with their codes and names (e.g., COM4301: Maths For Computing, COM4302: CS Fundamentals). | ✅ Works as expected | Refer to Screenshot 13 | Modules are displayed properly. |
| **14** | Exit the application | Select Exit | "Exiting the system. Goodbye!" | ✅ Works as expected | Refer to Screenshot 14 | Application exits cleanly and safely. |

---  

### 📸 **Black-Box Testing Screenshots**  

| 📷 **Test Case 1 - Add a new student** |
|------------------------|  
| ![Screenshot 2025-04-22 211907](https://github.com/user-attachments/assets/816cf28c-1091-4f8c-8521-891d2755f691) |  

---  

| 📷 **Test Case 2 - Add a new module** |
|------------------------|  
| ![Screenshot 2025-04-22 212253](https://github.com/user-attachments/assets/7997edcb-9011-4371-9df7-3bee98c291a4) |  

---  

| 📷 **Test Case 3 - Remove an existing student** |
|------------------------|  
| ![Screenshot 2025-04-22 212451](https://github.com/user-attachments/assets/b0050bf1-6411-412c-85a5-57a488a2e373) |  

---  

| 📷 **Test Case 4 - Remove a non-existing student** |
|------------------------|  
| ![Screenshot 2025-04-22 212659](https://github.com/user-attachments/assets/0f79b43e-5b15-4b2c-92a9-57474a2e5aad) |  

---

| 📷 **Test Case 5 - Input marks for a student** |
|------------------------|  
| ![Screenshot 2025-04-22 213746](https://github.com/user-attachments/assets/f80d3b0e-e11f-404c-9a98-4cb9bbed9494) |  

---

| 📷 **Test Case 6 - Update an existing mark** |
|------------------------|  
| ![Screenshot 2025-04-22 214023](https://github.com/user-attachments/assets/3df0d4f8-919c-4a56-a99c-2f29a9c76a79) |  

---

| 📷 **Test Case 7 - Display all students** |
|------------------------|  
| ![Screenshot 2025-04-22 215448](https://github.com/user-attachments/assets/6fc728e5-4633-4723-82d1-173183fd53a1) |  

---

| 📷 **Test Case 8 - Display grades for a module** |
|------------------------|  
| ![Screenshot 2025-04-22 220406](https://github.com/user-attachments/assets/2bf20230-9210-450a-8b63-0403969d55a5) |  

---

| 📷 **Test Case 9 - View module statistics** |
|------------------------|  
| ![Screenshot 2025-04-22 221038](https://github.com/user-attachments/assets/b1cb26f8-2bb6-4663-a961-3bcbf58dea03) |  

---

| 📷 **Test Case 10 - View grade profile** |
|------------------------|  
| ![Screenshot 2025-04-22 221550](https://github.com/user-attachments/assets/b4dc2ed0-0f8d-429c-9c3c-245eb993381e) |  

---

| 📷 **Test Case 11 - Add invalid marks** |
|------------------------|  
| ![Screenshot 2025-04-22 221845](https://github.com/user-attachments/assets/c33208ce-364e-4928-a079-765ba94dc60b) |  

---

| 📷 **Test Case 12 - Delete a module** |
|------------------------|  
| ![Screenshot 2025-04-22 222103](https://github.com/user-attachments/assets/b8e8e70e-b76c-4854-8aab-0dad9ed24b22) |  

---

| 📷 **Test Case 13 - Print all modules** |
|------------------------|  
| ![Screenshot 2025-04-22 222723](https://github.com/user-attachments/assets/92f8b320-09a6-4487-b861-6506bc39d8f2) |  

---

| 📷 **Test Case 14 - Exit the application** |
|------------------------|  
| ![Screenshot 2025-04-22 223000](https://github.com/user-attachments/assets/ba008bb9-92bc-46f6-8fbd-bf05fdb9b209) | 

</details>  

---

## 📋 Evaluation

The evaluation section explores **potential limitations** of the Student Performance application and suggests **useful extensions**, providing **justifications** for their importance to the user experience.  

---
<details>  
<summary><b>📌 Discussion 🔽</b></summary>  

<br>  

 🔸 Students and modules are currently added or edited one-by-one which can get tedious if there’s a lot of data. Allowing batch operations like importing or exporting data from a CSV file or adding multiple students/modules at once would save a lot of time and make the system more efficient for users and avoid wasting hours on manual entry.

 🔸 The current error handling covers basic input validation but deeper issues like deleting a module that already has student marks attached aren’t properly handled. Improved error handling would catch and prevent these kinds of problems and make the system much more stable and prevent crashes which is important because users need to trust that their information is safe and won’t accidentally get messed up.

 🔸 The console interface works fine but it’s just basic text like no colors, no buttons, no easy navigation. A GUI version would make the app way more user-friendly especially for people who aren’t comfortable using command-line interfaces and it would also make the system feel professional for a wider range of users.

 🔸 Right now, the system can show a student's grade for individual modules but there’s no proper report that lists all modules, marks and grades together for one student. A detailed grade report would be much more useful as it would make the system more practical for real academic use.

 🔸 The application treats all students as if they are from the same year of study, without any separation for different levels. Adding fields for year and semester would help organize modules properly and make it easier to manage student data across different academic years like a real university system.

 🔸 Right now, the analytics only include mean, minimum and maximum marks per module. More advanced performance analytics like pass rates and grade distribution percentages would make the system more powerful and give better insights into how students are performing overall, which is really helpful for the users when tracking academic progress over time.

</details>