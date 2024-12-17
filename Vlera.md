# Week 1

I started learning swift fundamentals and for that I used this resource: https://docs.swift.org/swift-book/documentation/the-swift-programming-language/guidedtour that was listed under the options we could choose to learn swift fundamentals. I spent 4-5 hours learning and familiarizing myself with swift. The programming language I most familiar with is C++  and it was interesting to see the differences between these two languages.

For the homework "create a playground that produces text art, demonstrate use of variables, for-loops, and functions"

I started by trying out different ideas to practice and learn. I first made a function to print the letters "V" and "M" for my initials with "@" symbol. 

Then, I created a function to draw a diamond shape with "&" symbols by using loops to control spaces and symbols for each line. I had to figure out how to manage spaces and symbols for each line and I am happy with how it turned out. 

I also made a function to generate random emoji patterns by picking emojis randomly from a list.

All these helped me understand how to use loops, functions, variables and randomization in Swift. 


# Week 2
 
This week I wanted to change the resource for learning because I felt like it was not very interactive and there were some concepts I did not understand very well.  So I was looking for another resource that would be more interactive than the swift fundamentals documentation. I found the resource Hacking with Swift - https://www.hackingwithswift.com/review#start very helpful for that. After every topic there is a quiz to test my comprehension of the concepts explained and then after a few topics there are checkpoints like there is some coding challenges for us to solve and projects to build. So I started learning the concepts with this resource.

I did this checkpoint 2 challenge "create an array of strings, then write some code that prints the number of items in the array and also the number of unique items in the array."
here is my code for it:

var checkpoint2Array = ["ex 1", "ex 2", "ex 3", "ex 4", "ex 4"]

print(checkpoint2Array.count)

print(Set(checkpoint2Array).count)

I was not sure how to do the last one but then I reminded that I could use the Set properties. I don't know if this was the correct way to do this challenge but it did what was required so hopefully it's good!


Homework

hw1:
 "create an Xcode playground that creates an image using ascii text based on the techniques demonstrated in [02-Ascii-Play](https://github.com/molab-itp/02-Ascii-Play)

hw2:
OR: create an Xcode playground that makes an 1024x1024 image based on the techniques demonstrated in [01-UIRender-playground](https://github.com/molab-itp/01-UIRender-playground)"

In the first homework, I created an Xcode Playground to display ASCII art based on the techniques shown in class. I used the same source provided by the professor (asciiart.website) to select three unique art pieces: a moon, saturn, and earth planet. I saved these as .txt files, added them to the project, and used Swift to load and print them. I learned how to load resource files using Bundle.main, read their content with String(contentsOfFile:), and display the results in the console.

I wanted to practice more so I did the second option too, I created a 1024x1024 image in another Xcode Playground using UIGraphicsImageRenderer. The image had a light gray background, two blue circles near the top (resembling eyes), a green rectangle in the center (a horizontal bar), and a black border around the canvas. I also learned to save the generated image as a PNG file to the local system using FileManager. Working with the coordinate system and positioning shapes took a bit of practice but became clearer as I progressed. Both parts were fun and rewarding, I enjoyed seeing the results come to life.

# Week 3

For this week's homework, I created a single-view SwiftUI app with a moon and stars. The app generates a scene with a moon that changes color when I press a button and stars that are randomized in size, position, and rotation.

To make the moon, I used two overlapping circles. The first circle is the main body of the moon, filled with a color that changes based on the @State variable currentMoonColor. The second circle is smaller and slightly offset to the side, giving the moon a crescent look. I used the .fill modifier to apply colors and .offset to shift the position of the smaller circle. Through this I learned how to combine simple shapes and modifiers to create something more complex. I was happy with how the moon turned out because it looks unique and fits the scene well.

For the stars, at first tried making custom-shaped stars using the Shape protocol, but it didn’t look nice. So I thought of using the star emoji instead. Switching to the star emoji allowed me to focus on randomizing the stars’ size, position, and rotation. 

I also missed adding import SwiftUI at first, which caused errors, but I fixed it quickly. I learned how to use arrays to store color options and random numbers to make the stars and scene look unique each time. I worked with modifiers like offset to position elements and rotationEffect to rotate the stars. Seeing everything come together was satisfying, and I feel more confident working with SwiftUI now.

I also continued learning from "hacking with swift" and for each topic I took the review tests to reflect on what I have learned for the topics: constants, sets, type annotations, enumarations, combining conditions, loops. I also did Checkpoint 3: "Your goal is to loop from 1 through 100, and for each number:

If it’s a multiple of 3, print “Fizz”
If it’s a multiple of 5, print “Buzz”
If it’s a multiple of 3 and 5, print “FizzBuzz”
Otherwise, just print the number."

My solution:
 
<img width="571" alt="1111" src="https://github.com/user-attachments/assets/ed23f704-8539-4317-97a2-adedde7f45ec" />


# Week 4 

This week, I created a Sleep Scheduler app with two pages. The first page lets the user choose a wake-up time and see the sleep duration calculated from the current time. The second page shows a countdown timer for the set sleep duration.

The app calculates sleep duration in real time as the user adjusts the wake-up time with a time picker. I also added a button to "Set This Sleep Duration." When the button is clicked, it locks the duration and starts the countdown on the second page. The button’s label changes to "Update Sleep Duration" if the user wants to modify the time later. A message saying "Duration was set!" appears as confirmation.

The second page shows the countdown for the set sleep duration. The countdown starts as soon as the duration is set and remains unaffected by unless the user updates it by clicking the update button.

I referred to Hacking with Swift for examples on working with Timer in SwiftUI and how to handle navigation between pages. These resources were very helpful. One challenge I faced was ensuring the countdown on the second page didn’t change when the wake-up time was adjusted on the first page. I solved this by storing the set sleep duration in a separate variable, so the countdown updates only when the user clicks the button.

I learned how to use a DatePicker for time selection and calculate the difference between the current time and the selected time. I used Timer to update the current time live and show how the sleep duration changes dynamically. I also learned how to make state changes, like updating the button label and showing a confirmation message, to improve the app’s usability.

I also continued learning from "hacking with swift" watching the videos and did the review tests. I went through closures, passing functions into functions, structs and classes. For the review tests it took me quite some time since the questions were quite tricky but I am glad I did not rush and went through each question carefully and along this process learned a lot, the explanations provided after responding to each are very useful to clarify any doubts.






# Week 5
This week, I updated my Sleep Scheduler app to save the sleep duration and countdown timer even after the app is closed and reopened. I used @AppStorage to store the wake-up time and countdown start time. This makes sure the countdown doesn’t reset when I close the app. If there’s still time left on the countdown when I reopen, I can see the “View Sleep Duration Countdown” link and go check the remaining time.

At first, I wasn’t sure how to save the countdown data or check if the countdown was still running when I reopened the app. It took some trial and error to make the countdown pick up from where it left off.

Through updating this app, I learned how to use @AppStorage to save data when I close the app and how to work with dates and time to calculate the remaining time for the countdown. I also learned how to show or hide a button depending on whether the countdown is running or not.

For the swift fundamentals I had a few topics left which were: inheritance, optionals, protocols, extensions and nil coalescing, I went through these topics, did some review tests, and now I am focusing on learning through building projects.

Also, when I wanted to push this week's homework I came across this error:
<img width="957" alt="githubPushError" src="https://github.com/user-attachments/assets/eaa363fc-6335-406d-81ec-4f67db0a8574">

I learned from the professor that the way to fix is to go to the folder (Github repo - Reveal in Finder) do list view and press: command shift period and delete the git hidden file that was created. 
I also learned that the reason this error appeared was because when a new project is created I should make sure to unselect Github repository.  Also when creating a new project I learned that there is no need to create tests so I should unselect that too because it's unnecessary code. 

# Week 6

This week, I added a "Sleeping Log" feature to my Sleep Scheduler app. When the countdown finishes or when I manually stop it early through a button(in case I wake up before the countdown ends), the app now logs how much I have slept. I used a JSON file to save these logs. The app also has a new "View Sleeping Log" page, where I can see a list of all the sleep logs, including the date and duration. Through this assignment I learned how to use JSON to store data, update it, and display it in a list. This made the app more useful for tracking sleeping habits over time.

I also learned how to check when the countdown reaches zero and trigger the same actions as when the "Stop Countdown" button is pressed. I made sure the countdown stops completely and takes me back to the main page when the time runs out, hiding the "View Sleep Duration Countdown" link unless I set a new sleep duration. Getting this to work wasn’t easy. At first the countdown didn’t stop completely, and the sleep duration wasn’t being logged when it ended on its own. I had to try different ways to detect when the countdown reached zero. I used print statements to debug the logic and see if the timer was actually running out. This helped me figure out what was going wrong and fix it so the app works as expected.

I referred to lecture notes and hacking with swift examples: https://www.hackingwithswift.com/example-code/language/how-to-use-codable-to-load-and-save-custom-data-types?utm_source=chatgpt.com





# Week 7

This week, I added a feature to my Sleep Scheduler app that lets users set a background image for the countdown page. Users can pick any photo from their gallery. While working on this, I learned how to use PhotosUI to access the photo picker. I also worked on improving the user interface by making the countdown timer more readable, even with different background images. I wrapped the timer and title in a dark semi-transparent frame and adjusted the text size and placement. This was a good lesson in balancing design and functionality. 

I faced some challenges with saving the background image and keeping the photo picker button always visible. Even though the feature isn't fully functional yet, it was a good learning experience in integrating photo access and managing UI elements effectively.





# Week 8 

This week I worked on the video manipulation homework and practiced diffrent exrtensions of the app that was pressentend in class "Filter the World". The project had a working setup for the live camera feed and a set of filters (like Mono, Comic, etc.). I carefully went through the code to see how the filters were applied and how the UI controlled them. Then I started modifying the code and added four new filters:

* Sepia - vintage look.
* Pixellate - a pixelated effect.
* Sketch - a black and white hand-drawn effect.
* Vignette - darkened edges and a cinematic style.

I learned how to use Core Image filters like CISepiaTone, CIPixellate, CIEdgeWork, and CIVignette. For the drawing filter, I combined CIEdgeWork and CIPhotoEffectMono to create a black and white sketch effect. I also adjusted parameters like intensity and radius for the vignette and sepia filters to make them look better. I practiced using @Binding and @StateObject to manage the state of the filters in the UI and connect it to the logic in the ContentViewModel. I initially overcomplicated the implementation, which broke the app. After reworking my approach, the filters started working well. 


# Week 9 

I chose to work on the first option for the homework:  
"setup a firebase project and build one of the firebase tutorial apps:
FireCards
MakeItSo"

I worked with the MakeItSo app and followed [this tutorial](https://peterfriese.github.io/MakeItSo/tutorials/makeitso/01-adding-firebase-to-your-project/) to set up Firebase. I started by creating a Firebase account and set up a Firebase project. I downloaded the GoogleService-Info.plist file and since the project already included a plist file, I deleted it and replaced it with mine to make sure Firebase was connected to my account. The Firebase libraries and initialization code were already included in the project, so I just double-checked them and ran the app, which worked fine.

The app only lets you add and edit reminders, and the design and experience isn't that good, so I wanted to add a delete feature and improve the UI. I added a trash icon next to each reminder. When the trash icon is clicked, a message asks, “Are you sure you want to delete [reminder name]?” If yes, the reminder is deleted both in the app and in the Firebase database, and a message shows up saying “[reminder name] deleted successfully.” While doing this, I faced some problems where clicking the trash icon opened the edit screen instead of deleting the reminder. I fixed this after a lot of trial and error and learned how to handle multiple actions in SwiftUI. I made this so that when you click on the reminder title it lets you edit it and when you click on the tab/trash icon you can delete it. 

I also changed the UI to make it easier to use. Before, completed reminders were shown in red so I updated instead of the red circle to show a green checkmark with a green strikethrough of the reminder name to make it clear that the reminder is done.





# Week 10


** Final Project Proposal**

**Sign Language to Speech App**
Project Description
My idea is to develop an app that uses the camera to recognize sign language gestures and turn them into spoken words. For example, when a user signs “Hello,” the app says “Hello” out loud. This app is for people who are mute or have difficulty speaking and use sign language to communicate, so this app is intended to help them communicate with people who don’t know sign language.

Main Features
Gesture Detection - the app will recognize some hand gesture .. describe more
Speech Output - when the app detects the gesture, it will say the word out loud.
Choose preffered voice - female or male voice options

Goals
-Develop that can recognize and translate five sign language gestures into speech.
-Over time add more words and gestures to expand the app's vocabulary

Timeline
Week 11: Research and set up the app with a camera view.
Week 12: Add gesture detection for three simple words.
Week 13: Add speech output to say the word when the gesture is recognized.
Week 14: Add more words, test the app, fix any issues, and prepare for the presentation.


# Week 11

This week I worked on the User Interface and set up the camera view where I modified the sample code from this documentation:
https://developer.apple.com/documentation/createml/detecting_human_actions_in_a_live_video_feed
and so I am planning the UI to be very straightforward and intuitive since this is mainly going to be used for the purpose of communicating and so I thought it shows the live camera view directly when the app opens and I put an info button at the top to give instructions on how to use it and another button if they want to flip the camera. At the bottom there is the prediction confidence value which I am going to keep for testing purposes only and will remove afterwards. This is what I have so far for the user interface:

 
![C0863B7D-6DFB-46DE-921A-441D79BE647A](https://github.com/user-attachments/assets/bfd561ec-d43e-4a46-b0ff-a48205d4c188)


I did not know how to build the UI from that environement so I learned how to do it and it was very frustrating at times but I reached a UI that I am satisfied with for now as it is intuitive I believe for users on how to use the app so I will now focus on the rest and if I have time at the end I can upgrade this UI more. 

Also I came across this issue when I ran the app on my device:
<img width="462" alt="Screenshot 2024-11-21 at 11 07 21 PM" src="https://github.com/user-attachments/assets/0f1344e7-d190-4b89-8a2d-d21e75473849">

and to solve it I tried deleting some of the apps I had in my phone that I had ran for class exercises and it worked after that.

Also when I tried to push the changes  in the github I got an error and I am planning to ask the professor about it. 




# Week 12

This week I started doing research on finding a pre-trained model for sign language gesture detection and I reviewed these:

https://arxiv.org/abs/2405.04164

https://github.com/topics/sign-language-recognition-system

https://github.com/salarMokhtariL/American-Sign-Language-MNIST-Gesture-Recognition-CNN

https://github.com/salarMokhtariL/American-Sign-Language-MNIST-Gesture-Recognition-CNN/tree/main/Dataset

https://arxiv.org/abs/2110.05877


But unfortunately nothing useful came out. So I wanted to train the model on my own and I researched on how to train a model with videos and I found this resource very helpful: https://developer.apple.com/videos/play/wwdc2021/10039

These were some key points I need to keep in mind when I start executing which I am putting here for reference:

"While a static image represents a hand pose, videos are used to capture and represent hand actions. So to train a Hand Action Classifier, you use short videos, where each video represents hand action. These videos can be organized into folders, where each folder name represents an action class.

And remember to include a Background class containing videos with action dissimilar than the action you want the classifier to recognize.

As alternative representation, you can add all your example video files in a single folder.

Then, you add an annotation file, using either a CSV or JSON format.

Each entry in the annotation file represents the name of the video file, the associated class, the starting and ending times of the hand action.

Also, in this case, remember to include a Background class.

Remember, you train the model with videos of the same length, more or less. Indeed, you provide the action duration as a training parameter and then Create ML randomly samples a consecutive number of frames according to the value you provide. You can also provide video frame rate and training iterations. In addition to that, the app offers different types of data augmentation that will help the model to generalize better and increase its accuracy. In particular, Time Interpolate and Frame Drop are the two augmentations added to Hand Action Classification to provide video variation closer to real use cases."

To get the gesture videos I was planning to download youtube videos however I could not easily find a link as it seems here in the U.S. this is restricted. I found this link: https://publer.io/tools/youtube-downloader that finally worked and I started downloading, editing, and collecting videos. However since this project requires a lot of backstage work and the time is limited I wanted to start another app that I could present next week. Sometimes I get caught up working inside a building  so it will be called 'nature along' people can work/relax hearing rain, ocean waves, or birds chirping sounds and I also want to have other pages like tracking the time spent in nature.
 
# Week 13

This week I started working on the new app and I intensively worked on it to complete the main features by next week for the presentation. I did 4 pages: 
Home - Summary Dashboard includes the total time spent in nature that day and the toggle to switch between a dark mode or a light mode, deafult is the black mode as it's better for accessibility since the contrast is higher. 
Nature Sounds - It includes navigation to three different sound pages: rain, birds chirping, ocean waves.
Time Tracker - it tracks the time spent at a specific current time that you start - so when one goes out in nature you press the button to start tracking and when you are going inside you press to stop the tracking and this will be logged and displayed in the home page.
Nature Journal - When the person is nature they can jot down their oberservations like a unique flower pattern or bird color where they go what did they see and so on.


1. **Dark and Light Mode**:  
   I used @AppStorage to toggle between dark mode and light mode, making the app more accessible and user-friendly. I applied .preferredColorScheme() and created a dynamic system where the background color and accent colors change based on the mode. This was challenging at first because some colors (like blue) were hardcoded in the navigation links, which caused conflicts. I fixed this by applying custom colors globally using .accentColor() and making adjustments for dark mode.

2. **Navigation Links and Buttons**:  
   On the Nature Sounds page, I added navigation links to take users to specific pages (Rain, Birds Chirping, Ocean Waves). Initially, there was an issue where the buttons stopped working because of the way I applied the .foregroundColor modifier. I fixed this by organizing the modifiers and ensuring the buttons remained clickable. I also made sure the text color adapts dynamically based on the app theme.

3. **State Management and Data Storage**:  
   For the **Time Tracker** page, I implemented a timer using Timer and stored logs using @AppStorage and JSON encoding/decoding. I  use reduce() to calculate the total time spent in nature on a specific day and display it on the Home Dashboard for the current day. This was difficult because I had to correctly decode and load the data each time the app started. I also improved the format of time display to show "0 hr 0 min 0 s" instead of the default numeric format.

4. **Global UI Customization**:  
I learned how to apply custom colors and use the **Assets catalog** to create reusable colors like  **Dark Green**. I applied this color to the navigation bar, background, and buttons, making the app look more polished. I also made sure the navigation bar text and icons appear clearly in both themes.


# Week 14 - Final Project Documentation 

**Nature Along** 

In today's world many of us spend too much time indoors (including me), disconnected from the natural world. The Nature Along app helps users reconnect with nature, even during their daily routines and encourages them to step outside to observe the unique colors of birds, patterns of flowers, and the serenity that nature provides. For those moments when stepping outside isn’t possible, the app offers calming nature sounds, allowing you to work or relax while listening to nature sounds.

### Features:
1. **Home Dashboard**  
   - Shows the **total time spent in nature** that current today, with hours and minutes (seconds part of the testing).  
   - Has a **"View Details"** page to check logs for each day in detail. You can see all sessions for that day like when they started and how long they lasted.  
   - Includes a toggle for **dark mode and light mode**, with dark mode on by default because it is easier to read.

2. **View Details Page**  
   - A log page where users can see all sessions for that day like when they started and how long they lasted.  
   - Users can swipe to see logs for other days.
   - Graphs representation of the time in nature during that day to show the progress visually.

3. **Time Tracker**  
   - Users can press a button to **start tracking** their time in nature and then press **stop** when they are done.  
   - The tracker saves logs of the exact start and stop times for that day. These logs are shown on the **Home Dashboard** and the **"View Details"** page.  

4. **Nature Sounds**  
   - Lets users work/relax with sounds like **Rain**, **Birds Chirping**, and **Ocean Waves**.  
   - Each sound has its own page with a background image and a **button** to turn it on/off.

5. **Nature Journal**  
   - A space where users can write their thoughts or describe what they saw in nature.  


---

### Planned Next Steps:
1. Create a **checklist/goals page for outdoor activities** (like spending 30 mins in a park).  
2. Allow users to **save Nature Journal notes by date** so they can look back at their entries.  
3. Improve the **graph view** in the logs for a better way to see trends over time.  


