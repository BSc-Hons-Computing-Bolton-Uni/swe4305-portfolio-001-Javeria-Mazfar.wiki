# 🔍  **Review –** (5%) 

This task requires a detailed reflective analysis of the portfolio assessment. This involves evaluating the challenges encountered during the completion of weekly exercises, projects and research components, identifying areas of strength and aspects for future improvement.

--- 

&nbsp;

The logbook exercises were usually straightforward but at the end there was an extension task that was difficult because I didn’t know how to separate marks into their own class instead of storing them inside student objects. I also struggled with linking marks correctly to both students and modules without breaking the data structure. After looking at examples, I noticed that I needed a dedicated ModuleMark class that better structured the system. After some failed attempts, I got it working.

When I started testing Project A (Playlist Application), I realized I had forgotten to add validation for negative play counts and handling empty playlists in unit testing and blackbox testing. The system accepted negative values which made no sense and when the playlist was empty, it just returned nothing without a proper message. To fix this, I added checks to prevent negative inputs and ensured a clear message was displayed when no songs were available for a user-friendly system.

Project B was much more complex than Project A because it had multiple connected objects like students, modules, grades and statistics. One of the earliest challenges I faced was while creating the Use-Case Diagram for the Student Performance System. At first, I put View Module Statistics inside Manage Modules because I thought they belonged together. Later, I realized that statistics are about analysis not management, so I moved it separately. This made the system clearer and easier to use. One major challenge I faced was that the system wasn’t properly updating student marks. When I tried modifying a student’s grade for a module, the program accepted the input without errors but upon checking, the marks didn’t update. After debugging, I realized that the input was not being processed so to fix this, I changed how the program retrieved and updated student data. 
 
Not having comments in the code made debugging much harder because I couldn’t quickly tell which part needed adjustments to fix errors. Whenever something broke, I had to manually trace through each section trying to figure out where the issue was. This was especially frustrating in longer functions where I was unable to see their purpose. To fix this, I started adding clear comments in key sections to identify problems quickly. 

Documenting the video on GitHub Wiki was much harder than recording it. I couldn’t upload the file directly because it was too large for GitHub, so I tried embedding it from Google Drive with public access multiple times but it never worked. After several failed attempts, I realized I had to use a video-hosting platform instead. I decided to upload it to Vimeo first then embed it into the Wiki, which finally worked. 

During research on OOP principles in practical software development, I found that there was very limited information available online. Most sources only covered basic definitions or theoretical explanations but there wasn’t much on how these principles are implemented in real-world projects. So, I couldn’t compare different perspectives.

Completing this portfolio has significantly improved my programming skills and I am confident in applying OOP principles effectively. Going forward, I would check platform limitations earlier to avoid unnecessary trial and error, so that embedding external content is less complicated. Additionally, I’ll document my code properly from the start to avoid wasting time searching for bugs. 

<p align="right">
    <img src="https://github.com/user-attachments/assets/121ff635-05a9-44ac-9c13-0520b9f8f1f3" width="100">
</p>

