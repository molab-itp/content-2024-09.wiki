## Week 01

_Hi_

I read through Swift's doc, learned about the basics, like variables, function, control flow. And also learned how closures works in Swift. There are a lot of difference between Swift and TypeScript, but I think I am starting to get the hang of it.

## Week 02

I worked on a piece of code that generates image consisting randomized characters from a Chinese poem. It uses sin and cos function to emulate a flowing and twisting effect.

### Swift Language Features

- The type casting is very literal, and you need to manually cast the type often. E.g. `5 / 100` is `0` unless you do `Double(5) / Double(100)`.

- The language server is kinda slow.

## Week 03

I was building an app that extends that idea of last week and made so that user can refresh the generated image.

### State management for Swift UI

The State management in Swift is intuitive, it handles data binding automatically unlike in React

## Week 04

I started working on a to-do app (as people do when starting to learn a new way of building software. I got the basic adding & deleting function done. Now I have a better understanding of how state management in Swift works.

Before I learned Web Dev, I dabbled in iOS development for a little bit of time. The reason It didn't click for me was how UIKit is a pain to work with. Switching to doing React & other Web frameworks was a much better experience, they are declarative and fun to work with. Now SwiftUI brought a lot of the benefits of the declarative approach to iOS development.

## Week 05

I continued working on the to-do app and incorporated the app storage which is really convenient.

### Strong typing

I have always appreciated the strong typing brought by TypeScript, it makes you move fast and safely. Thankfully, Swift is designed to be a strongly typed language, which means you can be sure that the data you are working with is of the correct type.

### Optionals and error handling

Swift provides great syntax sugar for handling optionals and errors. I particularly like `try?` and `try!`, which allow you to convert errors into optionals. This makes your code more expressive and easier to read.

## Week 06

This time I incorporated a little note-pad thing into the todo app and revamped the app so that it uses a more extensible document structure. Also, I tried to make the app look prettier.

### Decorators

In Swift UI, you use decorators for things like `#ObservableObject` or `#PublishedObject`. I gotta say I'm not the biggest fan. It really makes what something does unclear sometimes.

### Data Binding

Data binding is - although it could be dangerous - it can simplify how you build your UI (If you know what you are doing). Unlike in JS frameworks where they try to enforce a immutability across everything.

### Styling

There are a lot of hidden styling in SwiftUI, and the ways you can style things are not very consistent or intuitive.

e.g. When you use a `List`

Doing this:

```swift
List {
}
.background(.red)
```

Does not work, but this does:

```swift
List {
}
.scrollContentBackground(.red)
```

## Week 07

I incorporated the image blend example and tried to make an app where you can select a picture of yourself and a series of background photos and the app will generated photos where you appear on the series of background photos.

### Previewablity

I know for a compiled language, Apple had tried hard to make SwiftUI previewable. But coming from a JavaScript background, I miss the hot module replacement and the ability to see the changes in real time.

## Week 08

I made a simple app incorporating the filter example to simulate effects of different animal's visions, using the CG Image Filters.

### iOS Development Documentation

The number of iOS standard libraries is huge, and it's hard to find the right documentation for the one you need.

## Week 09

I trained an ML model to recognize if a picture contains a pigeon for my idea of a dating app for pigeons. I trained my model using CreateML and the model was trained on a dataset of images of pigeons.

CreateML is really simple to use, and the model result can be directly used in SwiftUI. Some quirky APIs are required to use the model, but overall it's a great tool.

## Week 10

### Final Project Proposal - PIGEON

PIGEON is a dating app for pigeons. The app will have a simple UI, and the user (pigeon) can select a picture of themselves and see other pigeons. The app will use the model trained in the previous week to predict if the picture contains a pigeon or not.

The frontend will be built with SwiftUI, the backend will be an express.js server and using Supabase for user authentication and database.

Features to implement:

- [x] Use the model to predict if the picture contains a pigeon or not
- [x] Authenticate the user using Supabase
- [ ] User can upload a picture and description of themselves
- [x] User can browse profiles of other pigeons
- [x] User can like other pigeons
- [ ] User can comment on other pigeons

## Week 11

Using supabase I'm able to build a sign in page for the app. After signing in, the user can upload their information and it's going to be stored in the database.

## Week 12

I built a card-swiping view (kinda like tinder). I followed a tutorial to build the view and am able to use the `DragGesture` to detect the swipe gesture.

## Week 13

I restyled the app and made the pages more colorful. `Spacer` is a really useful view that can help you add space between views. I went for a cute and rounded style for the app, added a cute background and making the buttons big and chunky.

## Week 14

I implemented the like feature. The user can like a profile and the profile will be added to the like table in the database. The user can also see the liked profiles in the like page.
