# IntroCGExam
I have done the wrong one out of the three options. I read the thing wrong and instead of adding the last two digits as 1 + 6 I combined them to make 16 and then + 1 to make 17 for some reason in my mind. By the time I realized this there was no time to switch and redo stuff for the actual one I was supposed to do. I don't know what I was thinking

Ice Reflection
Texture used online


<img width="713" height="379" alt="image" src="https://github.com/user-attachments/assets/84c29e06-e699-4417-b4a6-867e7d61fc13" />
<img width="517" height="313" alt="image" src="https://github.com/user-attachments/assets/77cb9a72-058a-4221-9b8c-b156452c6507" />


This is just the basic world reflection shader that allows the ice to be reflective. This gives the reflectiveness of the ice so it looks more wet. I added a float for shininess that makes the ice more shiny as it was just flooded right before a hockey game



Transparency



<img width="690" height="150" alt="image" src="https://github.com/user-attachments/assets/2577ba1c-6b01-4219-96d4-d6fd6bb90f5c" />
<img width="830" height="130" alt="image" src="https://github.com/user-attachments/assets/f4fc674e-53ae-4a57-8e73-2b4a3fc75fab" />
<img width="509" height="382" alt="image" src="https://github.com/user-attachments/assets/f7146d58-8121-4487-9b4c-c0288834e4a2" />





To find a good working glass texture was hard to find and none of them worked like I wanted it to that I found. For this I just did what we did in class but then added a time multiplied by speed into a sine node that went from 0-1, then multiplied that by the ending of what we were giving in with the class shader to make it turn from clear to clear with blackness 



**Additional shaders**

First Half

<img width="348" height="224" alt="image" src="https://github.com/user-attachments/assets/21972fd1-3393-42f4-a33b-05cffcda9b19" />
<img width="444" height="308" alt="image" src="https://github.com/user-attachments/assets/c0d7a2a1-94bd-4607-8643-2deb4a8d8388" />



For the jumbotron screen will be using multi uvs from first half of class. This allows it to have a the screen of ice and what is happening. This allows people who are spectating to be able to watch the game more closely and know exactly what is play by play. Added a little scroll speed to it so it moves and follows along what is happening

Second Half 


<img width="158" height="117" alt="Screenshot 2026-12-16 130513" src="https://github.com/user-attachments/assets/92e1c964-7c75-4afc-a5b6-bca143242791" />
<img width="229" height="188" alt="Screenshot 2026-12-16 130510" src="https://github.com/user-attachments/assets/0af79d78-a381-41e7-9aba-16c7a53fbe50" />
<img width="496" height="326" alt="image" src="https://github.com/user-attachments/assets/1af3bb51-7663-4930-8625-0de070141cbf" />



For the puck I used a rim lighting shader so the puck is more visible for players to be able to see it. I took the base from the lectures but added a time node that is being multiplied by speed that makes the puck change color from black to white as well as have the rim lighting to it. This makes the puck more visible for the players to see and know where it is at all times
