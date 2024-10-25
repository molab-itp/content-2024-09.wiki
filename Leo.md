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

I continued working on how 

### Strong typing

I have always appreciated the strong typing brought by TypeScript, it makes you move fast and safely. Thankfully, Swift is designed to be a strongly typed language, which means you can be sure that the data you are working with is of the correct type.

### Optionals and error handling

Swift provides great syntax sugar for handling optionals and errors. I particularly like `try?` and `try!`, which allow you to convert errors into optionals. This makes your code more expressive and easier to read.

### Data Binding

Data binding is - although it could be dangerous - it can simplify how you build your UI (If you know what you are doing).

## What is it to not love about Swift?

### Language Server

The language server _sucks_, it's slow and crashes often.

### Previewablity

I know for a compiled language, Apple had tried hard to make SwiftUI previewable. But coming from a JavaScript background, I miss the hot module replacement and the ability to see the changes in real time.

### Decorators

Decorators are not a good idea...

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

## Ok, what's the conclusion

I think Swift is a very exciting language. Weirdly I think it has great potentials outside of iOS development as a high-performance & safe language. We are seeing its adoption in apps like Arc or Ladybird. And I think SwiftUI is a great step forward, but still has a lot of room for improvement.
