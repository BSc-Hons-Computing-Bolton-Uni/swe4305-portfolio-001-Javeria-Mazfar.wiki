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
| **📈 Calculate Module Statistics** | Admin       | Calculates mean, minimum, and maximum marks for a specific module. | The marks for the module are recorded in the system. | 📊 The calculated statistics (mean, min, and max marks) are displayed.            |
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

<details>

<summary><b>📌  Video 🔽</b></summary>


</details>

---
<details>
<summary><b>📌  Screenshot Gallery 🔽</b></summary>


</details>

---
## 🔍 Testing  

The **Testing** section evaluates the **functionality and reliability** of the playlist application. It includes **unit tests and black-box testing** with **screenshots of results.**  

---

<details>
<summary><b>📌 🧪 Unit Testing 🔽</b></summary>  

&nbsp;  

Unit testing ensures that **individual components of the playlist application work as expected.** The following tests verify song creation, play functionality, filtering and edge cases.  

### **🎵 Test Song Creation**  

| ✅ - **Verifies that a song object is correctly created with a title, artist and initial play count.** |
|------------------------|  
| ![Screenshot 2025-03-17 110410](https://github.com/user-attachments/assets/0cbbe979-d58d-42d2-bbb0-088da7f68dcc) |  

---  

### **▶️ Test Play Method**   

| 🔄 - **Ensures that playing a song correctly increments its play count.** |
|------------------------|  
| ![Screenshot 2025-03-17 110636](https://github.com/user-attachments/assets/5ac27cc2-a503-4c8d-ae7a-e04db22fdd3b) |  

---  

### **🔢 Test Play Count**   

| 📊 - **Verifies that the play count is correctly stored and retrieved for a song.** |
|------------------------|  
| ![Screenshot 2025-03-17 110748](https://github.com/user-attachments/assets/59632eb8-cc2d-4906-ab06-6ff0053f464a) |  

---  

### **🚫 Test Set Negative Play Count**   

| ❌ - **Ensures that setting a negative play count is prevented.** |
|------------------------|  
| ![Screenshot 2025-03-17 110926](https://github.com/user-attachments/assets/7693f810-857e-4d16-9d97-aa54e205811d) |  

---  

### **➕ Test Add Songs**   

| 🎶 - **Verifies that new songs can be added to the playlist.** |
|------------------------|  
| ![Screenshot 2025-03-17 111434](https://github.com/user-attachments/assets/dcd39097-9429-4c56-9bd2-59a612744056) |  

---  

### **❌ Test Remove Song**   

| 🗑️ - **Ensures that a song can be successfully removed from the playlist.** |
|------------------------|  
| ![Screenshot 2025-03-17 111538](https://github.com/user-attachments/assets/d857d7a2-5933-46d5-aa3b-d73edc1d30a5) |  

---  

### **🔍 Test Filter Songs by Play Count**   

| 📈 - **Verifies that only songs with a play count above a certain threshold are returned.** |
|------------------------|  
| ![Screenshot 2025-03-17 111642](https://github.com/user-attachments/assets/218ae5d2-215e-4189-a6a0-2888083cf3e9) |  

---  

### **📭 Test Playlist Empty**  

| ⚠️ - **Ensures the application handles an empty playlist correctly.** |
|------------------------|  
| ![Screenshot 2025-03-17 111742](https://github.com/user-attachments/assets/bb535688-750e-456a-879a-897c810e9d93) |  

---  

### 🎨 **Overall Screenshots in IDE**  
<details>
<summary>📌 Click to view 🔽</summary>  

&nbsp;  

📷 Below are **general screenshots** showing the unit tests running inside the development environment.  

![testsong](https://github.com/user-attachments/assets/e1325cef-097b-4891-a0a5-f042c2053770)  

![Screenshot](https://github.com/user-attachments/assets/092eca56-aa6d-4e38-8376-087e9ae69c36)  

</details>  

</details>  

---

<details>
<summary><b>📌 🏴‍☠️ Black-Box Testing 🔽</b></summary>  

&nbsp;  

Black-box testing evaluates the **system’s functionality without looking at the internal code.** The tests check for **expected vs. actual results.**  

| 🆂 Test No | 📝 Proposed Test | 🎤 Data Entered | ✅ Expected Result | 🎯 Actual Result | 🖼️ Evidence | 🗒️ Comments |
|-----------|-----------------|----------------|--------------------|----------------|------------|----------|
| **1** | Add a new song | **Title:** "Summertime Sadness" <br> **Artist:** "Lana Del Rey" <br> **Play Count:** 1,796,611,957 | Song added successfully to the playlist. | ✅ Works as expected | Refer to Screenshot 1 | Adding songs functions correctly. |
| **2** | Remove an existing song | **Title:** "Closer" | Message: "Song 'Closer' removed successfully." | ✅ Works as expected | Refer to Screenshot 2 | Song removal tested and confirmed. |
| **3** | Remove a non-existing song | **Title:** "Die With A Smile" | Message: "Song not found in the playlist." | ✅ Works as expected | Refer to Screenshot 3 | Case-sensitive removal handled well. |
| **4** | Print all songs when playlist is populated | - | All song details displayed. | ✅ Works as expected | Refer to Screenshot 4 | Playlist displays properly. |
| **5** | Print all songs when playlist is empty | - | Message: "No songs in the playlist." | ✅ Works as expected | Refer to Screenshot 5 | Empty playlist handled correctly. |

---  

### 📸 **Black-Box Testing Screenshots**  

| 📷 **Test Case 1 - Add a new song** |
|------------------------|  
| ![Screenshot 2025-03-17 112527](https://github.com/user-attachments/assets/ee97af08-89c7-45a9-94c6-dbcf2ba5499e) |  

---  

| 📷 **Test Case 2 - Remove an existing song** |
|------------------------|  
| ![Screenshot 2025-03-17 112925](https://github.com/user-attachments/assets/a08e5f5b-35fb-4b23-b25c-950821122d50) |  

---  

| 📷 **Test Case 3 - Remove a non-existing song** |
|------------------------|  
| ![Screenshot 2025-03-17 113144](https://github.com/user-attachments/assets/f1550a06-ec36-4f91-8021-cfccab322819) |  

---  

| 📷 **Test Case 4 - Print all songs when playlist is populated** |
|------------------------|  
| ![Screenshot 2025-03-17 113334](https://github.com/user-attachments/assets/3266d1a4-9ece-4453-b519-fc879c3249c1) |  

</details>  

---

## 📋 Evaluation