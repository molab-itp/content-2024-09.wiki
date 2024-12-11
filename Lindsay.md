# Week 14
Worked on final project

# Week 13
Continued to work on final project planning and figma file for the UI

# Week 12
Continued to work on final project planning and started a figma file for the UI

# Week 11
Continued to work on final project planning

# Week 10
Continued to work on final project planning

# Week 09
I started on planning my final project. I decided to focus on themes talked about in my Love Actually class

# Week 08
This week, I continued working on my colour picker, having it go into different pages, one for image, and one for video. For the image, the user can upload their own image, and it draws circles on it according to the size of the image. However, it works perfectly for the first image selected, but when going onto a second or third, it isn't as sensitive? How would I fix this? For the video, I originally wanted to use the camera, and have the opacity directly on top of the video the camera was capturing, but I didn't quite understand that so I just did a web player video for now instead. 

# Week 07
TBD: I will have stuff soon

# Week 06
This week, I continued to work on my image color picker thingy. I added 2 separate navigation pages, one for image, and one for colour. After picking a colour using the slider, the colour is saved and used in the two navigation sites. I didn't use JSON because I wasn't sure how it fit into this week's project. But I'll probably incorporate into next weeks!
# Week 05
This week, I decided to continue working on my previous assignment with the colour slider. I incorporated images into the background of the circle. If I were to expand upon this work, I would have made it into a game where the user can try and match the colour to the image or part of the image. I decided I wanted to use images because recently, I went out to take photos in the city and I really liked the results.

# Week 04
This week for the homework assignment, I decided to play with animal sound audios. I sourced all of my audio files from https://freesound.org/. I created a menu that allows the user to pick an animal and it linked to a page that lets the user click play audio or stop audio. A lot of my syntax and how I created this page, especially with using the audio files, I used apple's developer program and the swiftui teaching guy to help me create this. I also kept all the original wav file names because it credits the audio creators. I think that this would be functional if audio can also be created because I've been seeing on Chinese social media where people (mostly females) save audio recordings of men having a "conversation" with them to stay safe when riding on ubers or walking by themselves to give off the impression that someone else (a man in their life) has and knows their location

# Week 03
This week, I continued with the 100 days of learning SwiftUI, this time moving on to create a bill splitting program. Whenever there were things I didn't understand, I would reference to Apple's developer tools. It was a lot more intuitive to follow through this week because the logic and syntax previously learned was being put into actual use. I am definitely only comfortable with what was covered, such as creating sections, forms and such. Although not exactly alike, it has similar thought processes as html and css in a way?

For my homework, I did something fairly simple, in which the user can input a number from 0-255 for r g and b values that changes the colour of the circle drawn. After writing my code, I realised that instead of having an input number, it would make more sense for it to be a slider to see the gradient differences, so I think I might change it to a slider later on. I also named my folder weirdly, naming both my week 3 folder "week03" and also my swiftUI app folder "week03" which seems to be causing some troubles for Github 

# Week 02
This week, I continued to work on 100 days of swiftui days 8-14, however, the syntax and properties used are now different from the other languages that I've learned. I had a lot of trouble understanding tuples, struct vs class, access control, and static properties. However, when doing the checkpoints, I found it not as hard as doing the mini quizzes since swift would pop up with errors when my syntax was wrong. The logic of what should be done was not as difficult since I think the logic part of coding is more intuitive to me than the syntax and which specific func or struct or class to use. 

The homework, once I understood what was being asked, was really fun to play around. I chose the iconic Mickey Mouse and played around with the number of lines and characters in the drawing 
Resources: code given to us in class + apple developer sources

Ascii Art Source: https://www.asciiart.eu/cartoons/mickey-mouse

# Week 01

First Class!

import UIKit
//import Cocoa - why doesn't this work?

//checkpoint 1

let celsius = 15
var fahrenheit = celsius*9
fahrenheit/=5
fahrenheit += 32
print("The temperature is \(celsius)° Celsius and \(fahrenheit)° Fahrenheit")

//most language syntax is similar to what I learned in python so far!

//checkpoint 2

var items = ["Rembrandt", "Warhol", "Pollock", "Dali", "Picasso", "Michalangelo", "Picasso"]
items.count
var items2 = Set(["Rembrandt", "Warhol", "Pollock", "Dali", "Picasso", "Michalangelo", "Picasso"])

print(items2)

//the idea of sets is interesting and new to me, along with enums since they are both new concepts 

//checkpoint 3

for i in 1...100{
    if i.isMultiple(of: 3) && i.isMultiple(of: 5){
        print("Fizz Buzz")
    } else if i.isMultiple(of: 3){
        print("Fizz")
    } else if i.isMultiple(of: 5){
        print("Buzz")
    } else {
        print(i)
    }

}

//The idea of for loops, while loops, and if, else statements are familiar to intro to python course 
//that I took before, but the ternary operators and enums confuse me. I'm still trying to get familiar 
//with them but I do also agree that these built in functions make the coding process easier to read