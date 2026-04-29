# Social Hub – Mini Social Network

## Overview
Social Hub is a mobile application developed using Flutter. The application simulates a basic social network where users can register, log in, create posts, interact with content, and explore external data.

## Features
- User authentication using Firebase (registration, login, logout)
- Creation and display of posts
- Like functionality for posts
- Feed displaying posts sorted by creation date
- Explore section with external API integration
- Profile screen with user information
- Theme switching (light and dark mode)
- Multi-language support (English, Russian, Kazakh)
- Local storage of user preferences using SharedPreferences
- Basic UI animations for improved user experience

## Technologies Used
- Flutter SDK
- Firebase Authentication
- Cloud Firestore
- BLoC (Cubit) for state management
- Dio for API requests
- SharedPreferences for local storage
- Flutter Localization

## Project Structure
- cubits/ – state management logic
- models/ – data models
- screens/ – UI screens
- main.dart – application entry point

## How to Run
1. Install Flutter SDK
2. Clone the repository
3. Run the following commands:
   flutter pub get  
   flutter run  

## Functional Description
Users can create an account and log into the system. Once authenticated, they can create posts that are stored in Cloud Firestore. The feed screen displays posts from all users, including content, username, and like count. Users can interact with posts by liking them.

The Explore section retrieves data from a public API using Dio and displays it in a list format.

The Profile screen allows users to view their information, change application language, switch between light and dark themes, and log out.

## Conclusion
The application demonstrates integration of Firebase services, state management using BLoC, API communication, and user interface development in Flutter.