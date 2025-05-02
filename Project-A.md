# 🎶 **Project A – Playlist** (25%)   

This project involves building a **Java console application** that functions like a **basic music streaming service.** It allows users to manage a list of songs, enabling them to **add, remove, display or filter** them based on how often they've been played.  
 

| 🎯 **Learning Outcome** | 🖊️ **Description** |  
|----------------------|-----------------|  
| ✅ **LO2** | Construct logically and syntactically correct programs by utilizing appropriate programming constructs, notations and conventions. |  
| ✅ **LO3** | Demonstrate systematic testing of programmed solutions to identify and correct syntax, semantic and logical errors. |  
| ✅ **LO4** | Present effective use of modeling standards to represent system structure, behavior and interaction. |  

---

## 🎨 Design  

The design section provides a **visual overview** of the playlist application, including **use-case interactions** and **system structure** using UML diagrams.  

---

<details>
<summary><b>📌 🎭 Use-Case Diagram 🔽</b></summary>  

&nbsp;  

The **Use-Case Diagram** visually represents how users interact with the playlist application. It **illustrates key functionalities** such as adding songs, removing songs, viewing playlists and filtering by play count.  

| 📷 **Use-Case Diagram** |
|------------------------|
| ![projectA drawio](https://github.com/user-attachments/assets/ab6bae74-b2b9-469b-8fc5-afcd2e9bfcba) |

</details>  

---

<details>
<summary><b>📌 📝 Use-Case Descriptions 🔽</b></summary>  

&nbsp;  

Below is a **detailed breakdown** of each use case, describing **what happens in different user interactions** with the playlist.  

| 🎯 **Use Case Name**          | 👤 **Primary Actor** | 📖 **Brief Description**                                            | 🔄 **Preconditions**                     | ✅ **Postconditions**                                                                 |
|------------------------------|------------------|--------------------------------------------------------------|--------------------------------------|----------------------------------------------------------------------------------|
| **➕ Add New Song**           | User             | Allows the user to add a new song by providing title, artist and play count. | The playlist is initialized.        | 🎵 The new song is successfully added to the playlist.                             |
| **❌ Remove A Song**         | User             | Enables the user to remove a song by providing the title.       | The playlist contains at least one song. | 🎶 The song is removed or a message indicates it was not found.                   |
| **📜 Print All Songs**        | User             | Displays all songs stored in the playlist.                      | The playlist is initialized.        | 📃 A list of songs is shown or a message indicates an empty playlist.             |
| **📊 Filter Songs by Play Count** | User             | Filters and displays songs with a play count above a given threshold. | The playlist contains at least one song. | 🎧 A list of matching songs is displayed or a message indicates no results.        |
| **🚪 Exit Application**       | User             | Terminates the playlist program.                                | The application is running.         | ❎ The application is closed and all resources are released.                       |

</details>  

---

<details>
<summary><b>📌 🏗️ UML-Class Diagram 🔽</b></summary>  

&nbsp;  

The **UML-Class Diagram** provides a **structural view** of the playlist system. It **shows the relationships** between classes like Song, Playlist and their interactions.  

| 📷 **UML-Class Diagram** |
|------------------------|
| ![projectA-uml](https://github.com/user-attachments/assets/44fff9ac-2cfc-4697-a9bf-31ecc17d706b) |

</details>  

---



## 🖥 Development  

The development section provides an **implementation overview** of the playlist application, demonstrating its **functionality** through videos and screenshots that showcase key features and system behavior.

---
<details>

<summary><b>📌  Video 🔽</b></summary>

https://drive.google.com/file/d/1nshDUjgz7x9FpWyZKbu_-5HOSf7PGgXg/view?usp=drive_link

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
| **6** | Filter songs by play count (matching songs) | **Play Count:** 3,500,000,000 | Songs with play count above threshold displayed. | ✅ Works as expected | Refer to Screenshot 6 | Filtering logic confirmed. |
| **7** | Filter songs by play count (no matches) | **Play Count:** 10,000,000,000 | Message: "No songs found with more than X plays." | ✅ Works as expected | Refer to Screenshot 7 | Correctly identifies no matches. |
| **8** | Play an existing song | **Title:** "Yellow" | Message: "Playing: Yellow by Coldplay"; play count incremented by 1. | ✅ Works as expected | Refer to Screenshot 8 | Play count increments successfully. |
| **9** | Play a non-existing song | **Title:** "Die With A Smile" | Message: "Song not found in the playlist." | ✅ Works as expected | Refer to Screenshot 9 | Graceful handling of invalid input. |
| **10** | Exit the application | **Choice:** 6 | Message: "Exiting the application. Goodbye!" | ✅ Works as expected | Refer to Screenshot 10 | Application exits safely. |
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

---

| 📷 **Test Case 5 - Print all songs when playlist is empty** |
|------------------------|  
| ![Screenshot 2025-03-17 113334](https://github.com/user-attachments/assets/3266d1a4-9ece-4453-b519-fc879c3249c1) |  

---

| 📷 **Test Case 6 - Filter songs by play count (matching songs)** |
|------------------------|  
| ![Screenshot 2025-04-22 151956](https://github.com/user-attachments/assets/bb0740c2-3281-4dea-9239-9db8a43c34af) | 
 
---

| 📷 **Test Case 7 - Filter songs by play count (no matches)** |
|------------------------|  
| ![Screenshot 2025-04-22 152428](https://github.com/user-attachments/assets/9926c05b-48a9-47b3-9a35-d064e7853389) |  

---

| 📷 **Test Case 8 - Play an existing song** |
|------------------------|  
| ![Screenshot 2025-04-22 152746](https://github.com/user-attachments/assets/25468eb5-a6e6-4ba2-a231-802ed9f90e18) |  

---

| 📷 **Test Case 9 - Play a non-existing song** |
|------------------------|  
| ![Screenshot 2025-04-22 153015](https://github.com/user-attachments/assets/1133c975-d438-4e10-8bdb-e7d4785bb4ab) |  

---
| 📷 **Test Case 10 - Exit the application** |
|------------------------|  
| ![Screenshot 2025-04-22 153217](https://github.com/user-attachments/assets/668d69d5-a5a7-4a66-bfc6-38a24c25363c) |  

</details>  

---

## 📋 Evaluation

The evaluation section explores **potential limitations** of the playlist application and suggests **useful extensions**, providing **justifications** for their importance to the user experience.  

---
<details>  
<summary><b>📌 Discussion 🔽</b></summary>  

<br>  

 🔸 Right now, when a user plays a song, it only increases the play count like it doesn't actually play any music. A good improvement would be to add real music playback by linking short audio files to each song because this would make the app feel much closer to a real music player instead of just clicking a button that changes a number.

 🔸 If there’s a long list of songs, it becomes hard to manually scroll and find the one you want. A simple search feature like song title or artist name would make it much easier for users to quickly find what they’re looking for and saves a lot of time.

 🔸 Currently, songs have to be added one by one which can get annoying fast. So, by allowing the user to add multiple songs at once, maybe by entering them separated by commas would make the app feel less tedious to use.

 🔸 Right now, a song only stores the artist, title and play count. There's no extra information like genre or year. So, by adding fields for genre and year would make the app feel more detailed and it would help users sort and filter their music better.

 🔸 If you make a mistake when adding a song there’s no way to fix it like you’d have to delete it and re-add it. Therefore, an option to edit song details would make the app much more user-friendly and save users from unnecessary extra steps.

 🔸 Another useful extension could be to allow users to mark their favourite songs and then have an option to only view "liked" songs. It’s a small change but it would make the app feel a lot more personal and modern like real music apps do.

</details>