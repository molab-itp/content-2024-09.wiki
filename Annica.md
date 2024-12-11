# Week 01

I decided to go with option 2 for learning Swift programming. I've totaled around 4 hours of studying Days 1 - 7. Some topics, like variables, constants, and loops, were ones I had already learned about with my previous coding experience. However, I noticed that the syntax is a little bit different than what I am used to. For example, for loops are written as **for x in y** or **for x in 1...12** rather than the recognized **for(i=0;i<12;i++)**. It'll take me a little bit of adjusting in order to get to a point where I can naturally code things out in Swift. For now, it feels like I am learning a new language, despite my knowledge of other similar programming languages.

Note: Not sure why it's in a zip format. I committed the changes to main from Git.

# Week 02

I continued with days 7-14. I've not finished yet as the material is a bit more complex and less easy to digest. This is the point where things are starting to get a little bit difficult (and dare I say boring).
**As for the ASCII project, I kept getting this error in the output when I ran the code:**

Execution was interrupted, reason: EXC_BREAKPOINT (code=1, subcode=0x1062ccd38).

**And this error next to line 6:**

__lldb_expr_23/ascii figures.xcplaygroundpage:6: Fatal error: Unexpectedly found nil while unwrapping an Optional value

I tried to debug it for 15 minutes, got nowhere, and suddenly the code started working and I saw the ASCII characters in the output. Not sure if it was by luck or not, but I need an explanation for why there was an error at first and now there isn't.

This is the photo to ASCII website link:

https://www.asciiart.eu/image-to-ascii

# Week 03

I am still trying to familiarize myself with SwiftUI principles, occasionally testing the sample code given in _100 Days of SwiftUI_ in XCode. I am frustrated with its extremely slow run-time, which makes studying SwiftUI tedious and borderline laborious. I am so used to the instant results I get when I run a p5.js sketch or the code for a website (all it takes is a simple refresh), that I expect that same efficiency in XCode. I still can't get over the fact that this is the standard software that Apple developers use--you would expect it to be faster given the positive reputation that Apple UI gets. 

As for the learning itself-- to be honest, I was getting tired of learning Swift by reading and then implementing the code samples into XCode. Also, Swift's principles weren't really sticking with me as much as other languages have in the past, so I began to despise it (which is really weird because I actually enjoy coding so theoretically I should enjoy coding with Swift). This week is the week where I've switched up my method of learning. I'm about 30 minutes into Paul Hudson's [Learn the Essentials of Swift in one hour](https://www.youtube.com/watch?v=n5X_V81OYnQ) and the concepts are piecing together way better than they did before. 

# Week 04

I like how similar creating apps is to creating a website. I found that creating files within the app folder was much like creating files within a project folder—you create the app's/website's pages and call them in a designated "nav" or "content view" folder to be viewed, except the syntax is a little different. I do prefer Swift's syntax more; it was refreshing to see no <> operators in the syntax, which allowed for the code to be much more tidy and easy to read.

Now onto the app creating part-- I tried to open up an app project in XCode, which was successful until I was hit with many of these things:

<img width="953" alt="Screenshot 2024-10-03 at 6 31 50 PM" src="https://github.com/user-attachments/assets/33d985c4-88cb-479f-a894-6ea7fc60fff2">

For some reason, my laptop doesn't like XCode as there have been too many strange mishaps that have happened by coincidence...but I digress...I ended up duplicating the AboutMe app files and moving them to my Week04 folder, because every time I tried to log in to those codesign keychain logins, another one popped up on my screen. The weird thing is that the same popup appeared when I ran the AboutMe project, but it worked after I typed in the password?? I made SURE I typed the right password in either instance, however, problems occurred only when I tried to make a new app project file...

I renamed all the files and came across this error...

<img width="273" alt="Screenshot 2024-10-03 at 7 24 56 PM" src="https://github.com/user-attachments/assets/c3f58ed6-2999-4e34-ad20-b61eebc50feb">

...and fixed it, as displayed through the following screenshots...

<img width="574" alt="Screenshot 2024-10-03 at 7 25 01 PM" src="https://github.com/user-attachments/assets/2e757529-effa-453d-98a1-30f49a1cf4ee">
<img width="574" alt="Screenshot 2024-10-03 at 7 25 12 PM" src="https://github.com/user-attachments/assets/e973d08f-3310-4e00-be21-94ee4964f65c">
<img width="574" alt="Screenshot 2024-10-03 at 7 25 18 PM" src="https://github.com/user-attachments/assets/42c4be0a-c71a-4d1a-b43a-1deedc07dc59">

...that, dare I say...I'm very proud of troubleshooting.

This error (albeit very minor) made it 10000x easier to troubleshoot the future errors I had. 

# Week 05

This week, we were tasked with building on one of the class demos. I wasn't sure what "navigation app" meant in the assignment description, so I decided to build upon the app we created for Week 04.

I used the AppStorage demo to create an upvote system akin to Reddit's. The only minor difference is that you can upvote/downvote something as many times as you want. I integrated this with the Week04 app, so users can upvote/downvote a chapter if they wish to. There is a different vote storage for each chapter:

<img width="416" alt="Screenshot 2024-10-10 at 1 43 37 PM" src="https://github.com/user-attachments/assets/5945eb2f-e8db-46c0-8fbe-74fe012dd2a8">
<img width="416" alt="Screenshot 2024-10-10 at 1 43 51 PM" src="https://github.com/user-attachments/assets/23e46add-e636-48b2-9de1-35a1482d000e">
<img width="416" alt="Screenshot 2024-10-10 at 1 44 04 PM" src="https://github.com/user-attachments/assets/645cabca-90a6-4c0f-8fc2-394b8dbd3a2f">

...and so a different vote count is displayed for each chapter. I found this demo to be extremely easy to understand. The only thing I want to know is how you can limit a user from voting more than once.

#Week 07

I spent a little time experimenting with the AR stuff and was able to figure out how to replace one of the assets to create this creepy filter:

<img width="422" alt="Screenshot 2024-10-31 at 9 40 36 PM" src="https://github.com/user-attachments/assets/39a55c72-1013-4029-950d-a228c142f1e7">

Courtesy of Apple's demo. I just replaced the rainbow grid texture with a phantom of the opera mask. The mask didn't overlay the face correctly, but I decided I liked the mistake better than how it should've come out because it looks creepier and cooler--fitting for Halloween.

I also played around with the Face Mesh demo by having a message popup if someone was frowning or winking. The intention was to combine these two so that someone had a creepy face filter on while these messages popped up, but I couldn't figure out what was happening that made it not work. Unfortunately I somehow deleted the screenshots that I took of those errors and I can't retrieve the file where I attempted to mesh the two code files together.

After doing this, I took a look at the assignment directions again and realized that I had made a mistake. I had neglected the fact that we were supposed use a demo to warp images. I decided to download the demos about images but encountered several mistakes.

For one, I encountered this error when running one of the demos:

<img width="1275" alt="Screenshot 2024-10-31 at 10 18 36 PM" src="https://github.com/user-attachments/assets/669ed3b6-e553-49d7-94b3-36cf1aef8b20">

For two, when I tried to download the other one I ran out of disk space:

<img width="428" alt="Screenshot 2024-10-31 at 10 11 21 PM" src="https://github.com/user-attachments/assets/e5c0f53b-6dc9-405b-9353-8ab9fb703d94">

I feel upset that I wasn't able to do the assignment as intended, but at least I learned a little more about the AR stuff.

# Week 06

# Week 07

# Week 08

# Week 09

# Week 10: Final Project Proposal

For my final project, I will convert one of my past Figma designs into a fully working app. Here are all the interactions I would love to build out if I had the time and was well-versed in Swift enough to do so:

<img width="945" alt="Screenshot 2024-11-08 at 11 20 52 AM" src="https://github.com/user-attachments/assets/f0e8e109-9064-4809-a29f-7dd03227c735">

Given the circumstances, however, I instead will focus on majorly on the profile creation/saving part of this app. Here is a video of how the whole flow should look when I build it in Swift.

Part 1:

https://github.com/user-attachments/assets/e1603b26-65b1-41f0-a90b-1c5667dcbf49

Part 2:

https://github.com/user-attachments/assets/c021c471-2799-4d76-b01c-b0b014bdd73a

The app is a social networking platform for people at concerts who would like to connect with other people around them. The connection is possible via Bluetooth, and the app has three features, 1, a home page that displays nearby devices, 2, a light editor page that displays controls to adjust the light brightness/speed/other settings of the LED light fanny pack they are wearing that is enabled via Bluetooth (so on the home page the 'nearby devices' would be the nearby fanny packs), and 3, a message portal that opens up when a user is connected to another user. I can't implement all of these pages, but I will try my best to at least implement the UI for it. The profile setup is what I am going to be focusing on for the final project. I hope that the Figma file to Swift file converter works well, but given what I've been reading on Reddit and some other developer forums, it seems as if plugins such as builder.io aren't that effective. Therefore, I think it is best that I attempt to hardcode everything for the final project. I will attempt to integrate data storage into my app to save people's data.

# Week 11

I will be saving my project on files stored on my computer, then uploading everything to the repo at the end. It might be better to upload it to my repo as I go,however.

Progress - I've successfully converted my Figma prototype to code and edited some of the code to fix the front end. The conversion wasn't terrible but it looks like a Walmart version of what my prototype looks like, so I will need to spend the bulk of my time modifying the code.

Problems (that can't be fixed with this class) - Builder.io caps the amount of prototypes I can convert at a minimum of 200 I think. So I have to be really particular about what I convert otherwise I might let the 200 attempts go to waste. Also, some of my keys broke off.

Plans - Continue working on the front end for now. By next week I hope to have a workable app. Get my laptop fixed.

Questions - none for now.

# Week 14

https://docs.google.com/presentation/d/1KNpl7KUi7K4c7SdxLA3sBGZScOv3aDmST_wyVWb3184/edit?usp=sharing

