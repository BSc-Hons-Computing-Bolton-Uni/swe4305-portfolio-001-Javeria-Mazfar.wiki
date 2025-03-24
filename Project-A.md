# 🎶 Project A – Playlist (25%)  

This project is about building a Java console app that works like a basic music streaming service. It lets users manage a list of songs—adding, removing, displaying or filtering them based on how often they've been played.  

> **🎯 Learning Outcomes (LO):**  
✅ **LO2** - Construct logically and syntactically correct programs by utilising appropriate programming constructs, notations and conventions  
✅ **LO3** - Demonstrate systematic testing of programmed solutions to identify and correct syntax, semantic and logical errors 
✅ **LO4** - Present effective use of modelling standards to represent system structure, behaviour and interaction  

---

## 🎨 Design  

<details>
<summary><b>📌  Use-Case Diagram 🔽</b></summary> 

| 📷 |
|------------------------|
| ![projectA drawio](https://github.com/user-attachments/assets/ab6bae74-b2b9-469b-8fc5-afcd2e9bfcba)|

</details>

---
<details>
<summary><b>📌  Use-Case Descriptions 🔽</b></summary>

---

Below is a description of use cases for the playlist.

| **Use Case Name**            | **Primary Actor** | **Brief Description**                                                     | **Preconditions**                          | **Postconditions**                                                                 |
|------------------------------|------------------|---------------------------------------------------------------------------|--------------------------------------------|----------------------------------------------------------------------------------|
| **Add New Song**             | User             | Allows the user to add a new song to the playlist by providing title, artist, and play count. | The playlist is initialized.               | The new song is added to the playlist.                                           |
| **Remove A Song**            | User             | Enables the user to remove a song from the playlist by providing the song title. | The playlist contains at least one song.   | The specified song is removed or a message indicates the song was not found.     |
| **Print All Songs**          | User             | Displays a list of all songs currently stored in the playlist.              | The playlist is initialized.               | A list of all songs is displayed or a message indicates the playlist is empty.   |
| **Filter Songs by Play Count** | User             | Filters and displays songs with a play count exceeding the specified threshold. | The playlist contains at least one song.   | A list of songs matching the filter is displayed or a message indicates no matches. |
| **Exit Application**         | User             | Terminates the playlist.                                                   | The application is running.                | The application is closed and all resources are released.                        |


</details>

---
<details>
<summary><b>📌  UML-Class Diagram 🔽</b></summary>
 

| 📷 |
|------------------------|
| ![projectA-uml](https://github.com/user-attachments/assets/44fff9ac-2cfc-4697-a9bf-31ecc17d706b) |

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

<details>
<summary><b>📌  Unit testing 🔽</b></summary>

### **🎵-Test song creation** 

| ✅ - **Verifies that a song object is correctly created with a title, artist and initial play count** |
|------------------------| 
| ![Screenshot 2025-03-17 110410](https://github.com/user-attachments/assets/0cbbe979-d58d-42d2-bbb0-088da7f68dcc) |

---

### **▶️-Test play method** 
 
| 🔄 - **Ensures that playing a song correctly increments its play count** |
|------------------------|
| ![Screenshot 2025-03-17 110636](https://github.com/user-attachments/assets/5ac27cc2-a503-4c8d-ae7a-e04db22fdd3b) |

---

### **🔢-Test play count** 

| 📊 - **Verifies that the play count is correctly stored and retrieved for a song** |
|------------------------|
| ![Screenshot 2025-03-17 110748](https://github.com/user-attachments/assets/59632eb8-cc2d-4906-ab06-6ff0053f464a) |

---

### **🚫-Test set negative playcount** 

| ❌ - **Ensures that setting a negative play count is prevented** |
|------------------------|
| ![Screenshot 2025-03-17 110926](https://github.com/user-attachments/assets/7693f810-857e-4d16-9d97-aa54e205811d) |

---

### **➕-Test add songs** 
 
| 🎶 - **Verifies that new songs can be added to the playlist** |
|------------------------|
| ![Screenshot 2025-03-17 111434](https://github.com/user-attachments/assets/dcd39097-9429-4c56-9bd2-59a612744056) |

---

### **❌-Test remove song** 

| 🗑️ - **Ensures that a song can be successfully removed from the playlist** |
|------------------------|
| ![Screenshot 2025-03-17 111538](https://github.com/user-attachments/assets/d857d7a2-5933-46d5-aa3b-d73edc1d30a5) |

---

### **🔍-Test filter songs by playcount** 

| 📈 - **Verifies that only songs with a play count above a certain threshold are returned** |
|------------------------|
| ![Screenshot 2025-03-17 111642](https://github.com/user-attachments/assets/218ae5d2-215e-4189-a6a0-2888083cf3e9) |

### **📭-Test playlist empty**

| ⚠️ - **Ensures the application handles an empty playlist correctly** |
|------------------------|
| ![Screenshot 2025-03-17 111742](https://github.com/user-attachments/assets/bb535688-750e-456a-879a-897c810e9d93) |

### 🎨 **Overall Screenshots in IDE**
<details>
<summary>📌 Click to view 🔽</summary>

![testsong](https://github.com/user-attachments/assets/e1325cef-097b-4891-a0a5-f042c2053770)  

![Screenshot](https://github.com/user-attachments/assets/092eca56-aa6d-4e38-8376-087e9ae69c36)  

</details>

</details>

---
<details>
<summary><b>📌  Blackbox testing 🔽</b></summary>

| 🆂 Test No | 📝 Proposed Test | 🎤 Data Entered | ✅ Expected Result | 🎯 Actual Result | 🖼️ Evidence | 🗒️ Comments |
|-----------|-----------------|----------------|--------------------|----------------|------------|----------|
| **1** | Add a new song | **Title:** "Summertime Sadness" <br> **Artist:** "Lana Del Rey" <br> **Play Count:** 1,796,611,957 | Song added successfully to the playlist. | ✅ Works as expected | Refer to Screenshot 1 | Adding songs functions correctly. |
| **2** | Remove an existing song | **Title:** "Closer" | Message: "Song 'Closer' removed successfully." | ✅ Works as expected | Refer to Screenshot 2 | Song removal tested and confirmed. |
| **3** | Remove a non-existing song | **Title:** "Die With A Smile" | Message: "Song not found in the playlist." | ✅ Works as expected | Refer to Screenshot 3 | Case-sensitive removal handled well. |
| **4** | Print all songs when playlist is populated | - | All song details displayed. | ✅ Works as expected | Refer to Screenshot 4 | Playlist displays properly. |
| **5** | Print all songs when playlist is empty | - | Message: "No songs in the playlist." | ✅ Works as expected | Refer to Screenshot 5 | Empty playlist handled correctly. |
| **6** | Filter songs by play count (matching songs) | **Play Count:** 3,500,000,000 | Songs with play count above threshold displayed. | ✅ Works as expected | Refer to Screenshot 6 | Filtering logic confirmed. |
| **7** | Filter songs by play count (no matches) | **Play Count:** 10,000,000,000 | Message: "No songs found with more than X plays." | ✅ Works as expected | Refer to Screenshot 7 | Correctly identifies no matches. |
| **8** | Play an existing song | **Title:** "Yellow" | Message: "Playing: Yellow by Coldplay"; play count incremented by 1. | ✅ Works as expected | Refer to Screenshot 8 | Play count increments successfully. |
| **9** | Play a non-existing song | **Title:** "Die With A Smile" | Message: "Song not found in the playlist." | ✅ Works as expected | Refer to Screenshot 9 | Graceful handling of invalid input. |
| **10** | Exit the application | **Choice:** 6 | Message: "Exiting the application. Goodbye!" | ✅ Works as expected | Refer to Screenshot 10 | Application exits safely. |

---
### **Screenshot 1️⃣**    

| 📷 Test Case 1 - Add a new song |
|------------------------|
| ![Screenshot 2025-03-17 112527](https://github.com/user-attachments/assets/ee97af08-89c7-45a9-94c6-dbcf2ba5499e) |

---

### **Screenshot 2️⃣**

| 📷 Test Case 2 - Remove an existing song |
|------------------------|
| ![Screenshot 2025-03-17 112925](https://github.com/user-attachments/assets/a08e5f5b-35fb-4b23-b25c-950821122d50) |

---

### **Screenshot 3️⃣**

| 📷 Test Case 3 - Remove a non-existing song |
|------------------------|
| ![Screenshot 2025-03-17 113144](https://github.com/user-attachments/assets/f1550a06-ec36-4f91-8021-cfccab322819) |

---

### **Screenshot 4️⃣**

| 📷 Test Case 4 - Print all songs when playlist is populated |
|------------------------|
| ![Screenshot 2025-03-17 113334](https://github.com/user-attachments/assets/3266d1a4-9ece-4453-b519-fc879c3249c1) |

---

### **Screenshot 5️⃣**

| 📷 Test Case 1 - Add a new song |
|------------------------|
| ![Screenshot 2025-03-17 113712](https://github.com/user-attachments/assets/3d628255-7231-4471-abf4-ffd11ce3efca) |

---

### **Screenshot 6️⃣**

| 📷 Test Case 6 - Filter songs by play count (matching songs) |
|------------------------|
| ![Screenshot 2025-03-17 113712](https://github.com/user-attachments/assets/3d628255-7231-4471-abf4-ffd11ce3efca) |

---

### **Screenshot 7️⃣**

| 📷 Test Case 7 - Filter songs by play count (no matches) |
|------------------------|
| ![Screenshot 2025-03-17 113853](https://github.com/user-attachments/assets/3501d292-7977-4b27-b283-da23554ff7b6) |

---

### **Screenshot 8️⃣**

| 📷 Test Case 8 - Play an existing song |
|------------------------|
| ![Screenshot 2025-03-17 114052](https://github.com/user-attachments/assets/315fc8e8-c686-4521-bfc5-1241f3251a64) |

---

### **Screenshot 9️⃣**

| 📷 Test Case 9 - Play a non-existing song |
|------------------------|
| ![Screenshot 2025-03-17 114216](https://github.com/user-attachments/assets/7e7879e7-702c-4f82-a9ca-fa91d30b670a) |

---

### **Screenshot 🔟**

| 📷 Test Case 10 - Exit the application |
|------------------------|
| ![Screenshot 2025-03-17 114353](https://github.com/user-attachments/assets/e1332908-fcf6-4f51-a64e-4938fdffb57a)|

</details>

---

## 📋 Evaluation

