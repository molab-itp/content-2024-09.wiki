journal

# WEEK 1 
What I learned from Week 1

I learned the following about Swift from this project:
I can generate random numbers using Int.random(in: 1...100). 2. I used a for loop to allow multiple guessing attempts. 3. I implemented if-else statements for feedback on guesses. 4. I defined a function (startGuessingGame) to organize my code. 5. I simulated user input for testing purposes.
I declared and initialized variables like var isGuessedCorrectly and let maxAttempts.
I utilized string interpolation for dynamic messages.
This project enhanced my understanding of basic Swift programming concepts.


# WEEK 2
In this project, I gained a comprehensive understanding of key Swift programming concepts through the creation of an ASCII art animal management system. Here are the specific learning outcomes I achieved:

Understanding Object Types: I explored the three primary object types in Swift: enum, struct, and class. I learned the differences between these types, including the value semantics of structs and enums versus the reference semantics of classes.

Implementing Protocols: I utilized protocols to define common behaviors for different animal types. This experience taught me how to create and adopt protocols, ensuring a consistent interface across various implementations.

Utilizing Structs: By using structs to encapsulate animal properties, I grasped how to define and manage data structures in Swift. I understood the importance of stored properties and how to initialize them effectively.

Creating Classes: I gained experience in defining classes that implement protocols, allowing for more complex behaviors and interactions. I learned about initializers, methods, and how to manage state within class instances.
Using Extensions: By extending the functionality of classes, I learned how to add new methods and properties without modifying the original class definition. This promoted code organization and modularity.

Incorporating ASCII Art: The integration of ASCII art added a creative element to my project, allowing me to visualize my data structures. 


//Here is the reference to the Youtube tutorial :
// https://www.youtube.com/watch?v=X3wxs3iQVek
// A useful textbook i used is iOS 15 Programming Fundamentals with Swift by Matt Neuburg.
# WEEK 3

In Week 3, I worked on developing a SwiftUI application called "LineArt," which focuses on generating random shapes and patterns on the screen. Through this project, I learned how to effectively use SwiftUI's declarative syntax to create dynamic user interfaces. I gained hands-on experience with state management using @State variables, allowing me to control the app's behavior based on user interactions, such as tapping the screen to regenerate shapes. Additionally, I explored the use of ZStack for layering views and ForEach for iterating over collections, which enhanced my understanding of SwiftUI's layout system. This project also reinforced my skills in random number generation and color manipulation.
# WEEK 4
In week 4 of my Swift learning journey, I delved into the development of a simple yet functional iOS application using SwiftUI. Through this project, I gained hands-on experience with state management by utilizing `@State` properties to handle user input and control the app's behavior. I learned how to create a user interface with SwiftUI components such as `Text`, `TextField`, and `Button`, and how to style them using modifiers for a polished look. Additionally, I explored the integration of system features like timers and audio playback, using `Timer` to implement a countdown mechanism and `AVAudioPlayer` to play sound alerts. This project also introduced me to handling user interactions and presenting alerts, enhancing my understanding of user experience design.

# WEEK 5

In Week 5, I delved deeper into the intricacies of SwiftUI and its application in building dynamic and responsive user interfaces. One of the key learning outcomes was understanding how to effectively use SwiftUI's declarative syntax to create complex UI components. I explored the use of `NavigationView` and `NavigationLink` to build seamless navigation flows within an app, which is crucial for enhancing user experience. Additionally, I learned how to leverage `VStack` and `HStack` to organize UI elements vertically and horizontally, respectively, allowing for a clean and structured layout. This week also emphasized the importance of state management in SwiftUI, where I practiced using `@State` and `@StateObject` to manage and update UI states dynamically, ensuring that the app responds to user interactions in real-time.

Another significant learning outcome was the integration of data models and view models to create a robust architecture for SwiftUI applications. I gained insights into the Model-View-ViewModel (MVVM) pattern, which helps in separating the UI logic from the business logic, making the codebase more maintainable and scalable. By implementing view models, I was able to handle data fetching and processing outside the view, which simplified the UI code and improved performance. Furthermore, I explored the use of `@Published` properties to automatically update the UI when the underlying data changes, providing a reactive programming approach. This week solidified my understanding of SwiftUI's capabilities and prepared me to tackle more complex app development challenges in the future.

# WEEK6
This week, I learned about the differences between SwiftUI and UIKit. SwiftUI is a modern, declarative framework that allows me to describe what the UI should look like and how it should behave, making it more intuitive and concise. It also offers built-in state management and cross-platform capabilities, which is great for developing apps that work across all Apple devices.

On the other hand, UIKit is an older, imperative framework that provides fine-grained control over UI components. It's mature and feature-rich, with a large community and extensive documentation. UIKit supports older iOS versions, making it suitable for projects that need backward compatibility. It also allows for the use of Interface Builder with storyboards and XIB files, which can be helpful for visual layout design.
Understanding these differences has helped me decide which framework to use based on the specific needs of my projects. For new projects where I want to leverage modern Swift features and create cross-platform apps quickly, SwiftUI is the way to go. However, for projects that require more control or need to support older iOS versions, UIKit remains a strong choice.


# WEEK7

 This Week's Learning: ImageResizer App

This week, I created a SwiftUI app called ImageResizer. Here's a breakdown of what I did:

 Project Setup

I started by setting up the main entry point of the app using the `@main` attribute. This is where I defined the `ImageResizerApp` struct, which conforms to the `App` protocol. The `body` property returns a `Scene`, specifically a `WindowGroup`, which contains the `ContentView`.

 SwiftUI Basics

I explored SwiftUI's declarative syntax, which allows me to build user interfaces by describing the view hierarchy. I used `VStack` and `NavigationStack` to organize the layout and navigation of the app.

 Image Processing

I delved into Core Image to handle image processing tasks. I learned how to:

- Use `CIImage` to represent images for processing.
- Apply filters with `CIFilter`, specifically adjusting brightness.
- Render processed images using `CIContext`.

 User Interaction

I implemented user interaction features using:

- **PhotosPicker**: To allow users to select images from their photo library.
- **Sliders**: To adjust image properties like brightness, width, and height dynamically.

Sharing Functionality

I added a sharing feature using `ShareLink`, which lets users share the processed image. I learned how to convert a `UIImage` to PNG data for sharing.

 State Management

I used `@State` properties to manage the app's state, such as the selected image and filter settings. This helped me understand how SwiftUI updates the UI in response to state changes.


# Week 8

 Initial Setup and Core Features

 Overview
During Week 8, I focused on setting up the foundational elements of the "Favorites" app. This involved creating the basic structure of the app using Swift and SwiftUI, and implementing core features such as map integration and location management.

 Key Activities
1. **Project Initialization:**
   - Set up the Xcode project and configured the necessary dependencies.
   - Initialized the `FavoritesApp` with a `MainView` and an `AppModel` to manage the app's state.

2. **Map Integration:**
   - Utilized `MapKit` to display a map view in the app.
   - Configured the map to focus on a specific region using `MKCoordinateRegion`.

3. **Location Management:**
   - Created a `Location` struct to represent places with attributes like name, coordinates, notes, and images.
   - Implemented methods in `AppModel` to add and remove locations from a list.

 Learnings
- **MapKit Integration:** Acquired skills in integrating maps into iOS apps and handling map-related data.

# Week 9
 Enhancements and Additional Features

 Overview
In Week 9, I focused on enhancing the app by adding more interactive features and refining the user experience. This included implementing user interactions, refining the UI, and preparing for future backend integration.

 Key Activities
1. **User Interaction:**
   - Added gesture recognizers to the map view to allow users to interact with map annotations.
   - Implemented tap gestures to select and display details of specific locations.

2. **UI Refinements:**
   - Improved the UI by adding navigation titles and buttons for toggling between different views.
   - Enhanced the visual presentation of location details using SwiftUI components.

3. **Preparation for Backend Integration:**
   - Planned the integration of a backend service (e.g., Firebase) for storing and retrieving location data.
   - Considered user authentication and real-time data updates as future enhancements.

 Learnings
- **Gesture Handling:** Developed skills in handling user gestures and interactions within SwiftUI.
- **UI/UX Design:** Improved understanding of designing intuitive and visually appealing user interfaces.
- **Project Planning:** Learned the importance of planning for future features and backend integration to ensure scalability.

# Final Project Proposal
Final Project Proposal: Community Map App

 Project Overview

The Community Map App is a streamlined extension of the "Favorites" app, designed to enable users to create and explore community-driven maps. This app will focus on allowing users to share and discover locations of interest, such as "Best Dog Parks" or "Local Farmers Markets," with a simplified feature set to fit a 4-week development timeline.

 Objectives

- To provide a platform for users to create and share maps of interest.
- To enable users to discover popular locations within their community.
- To foster community interaction through shared mapping experiences.

 Key Features

 1. Community Maps

- **Create and Share Maps:** Users can create maps based on themes or interests, such as "Best Hiking Trails" or "Local Art Galleries." These maps can be shared with the community for collaborative contributions.
- **Map Annotations:** Users can add annotations to maps, including descriptions and images, to provide more context about each location.

 2. User Profiles

- **Basic User Profiles:** Users can create a profile to manage their map contributions and view their favorite locations.

 3. Simplified Social Features

- **Like and Comment:** Users can like and comment on locations to engage with the community and provide feedback.

Technologies

- **Swift and SwiftUI:** For building the user interface and handling user interactions.
- **MapKit and Core Location:** For map integration and location services.
- **Firebase:** For backend services, including Firestore for real-time database capabilities and Firebase Authentication for user management.

 Expected Outcomes

- A functional iOS app that allows users to create and explore community maps.
- Basic community engagement through map sharing and social interactions.
- A scalable platform that can be expanded with additional features in the future.

 Timeline

- **Week 1:** Set up the project foundation and integrate Firebase for backend services.
- **Week 2:** Implement community map creation and sharing features.
- **Week 3:** Develop basic user profiles and social interaction functionalities.
- **Week 4:** Test and refine.

# Week 10
Project Setup and Planning
- Set up the Xcode project and created the basic structure for the MapJournal app.
- Defined the app's features, user interface, and data models.
- Researched and selected the necessary frameworks and libraries, such as SwiftUI, MapKit, CoreLocation, and Firebase.
- Created a project repository on GitHub to track progress

# Week 11
 User Interface Development
- Designed and implemented the main views of the app using SwiftUI.
- Created the Welcome View with a sign-in button and a brief description of the app.
- Developed the Main View with a tab view containing the Maps, Starred, and Profile tabs.
- Implemented the Map View with an interactive map using MapKit and the ability to add new locations.
- Created the Starred List View to display the user's starred locations.
- Designed the Profile View to show user information and provide options to edit the profile and sign out.
- Implemented navigation between views using SwiftUI's navigation system.
- Challenges faced:
  - Deciding on the overall layout and user flow of the app.
  - Ensuring a consistent and visually appealing design across all views.
  - Integrating MapKit and handling user interactions with the map view.
- Creative decisions:
  - Opted for a clean and minimalistic design to focus on the app's core functionality.
  - Used a tab view for easy navigation between the main sections of the app.
  - Implemented a floating action button on the map view to allow users to quickly add new locations.
- Relevant code:
  - [ContentView.swift](https://github.com/EnockMagara/molab-2024-09-Enock/blob/main/WEEK10/communityMaps/ContentView.swift)

# Week 12
 Data Management and Authentication
- Integrated Firebase into the app for data storage and user authentication.
- Set up Firestore to store starred locations and event data.
- Implemented the `AppModel` class to manage data operations and updates.
- Created the `StarredLocation` and `Event` data models to represent the app's data.
- Implemented functions to fetch, add, and remove starred locations and events.
- Integrated Google Sign-In for user authentication using the `GoogleSignIn` framework.
- Developed the `SignInWithGoogleHelper` class to handle the sign-in process and retrieve user profile information.
- Challenges faced:
  - Designing the data models to efficiently store and retrieve data from Firestore.
  - Handling asynchronous data operations and updating the user interface accordingly.
  - Implementing a secure and user-friendly authentication flow with Google Sign-In.
- Creative decisions:
  - Chose Firebase for its ease of use, real-time data synchronization, and built-in authentication support.
  - Decided to use Google Sign-In for a seamless and familiar authentication experience for users.
  - Structured the data models to allow for efficient querying and updating of starred locations and events.
- Relevant code:
  - [AppModel.swift](https://github.com/EnockMagara/molab-2024-09-Enock/blob/main/WEEK10/communityMaps/AppModel.swift)

# Week 13
 Location Services and Sharing
- Implemented location services using CoreLocation to access the user's current location.
- Developed the `LocationManager` class to handle location updates and region monitoring.
- Added the ability for users to center the map on their current location.
- Implemented geocoding functionality to convert coordinates to human-readable addresses.
- Created the sharing feature to allow users to share their starred locations with others.
- Integrated the `UIActivityViewController` to present sharing options to the user.
- Challenges faced:
  - Ensuring proper handling of location permissions and user privacy.
  - Accurately converting coordinates to addresses using geocoding.
  - Designing a user-friendly sharing flow that supports multiple sharing options.
- Creative decisions:
  - Decided to use CoreLocation for its simplicity and native integration with iOS.
  - Implemented a custom `LocationManager` class to encapsulate location-related functionality.
  - Chose to support multiple sharing options, such as messaging, email, and social media, to provide flexibility to users.
- Relevant code:
  - [LocationManager.swift](https://github.com/EnockMagara/molab-2024-09-Enock/blob/main/WEEK10/communityMaps/LocationManager.swift)

# Final Project Documentation

The complete final project documentation [can be found here](https://github.com/EnockMagara/molab-2024-09-Enock/blob/main/WEEK10/DOCUMENTATION.md)
