# 2. Create and set up a Firebase project
## Create a Firebase project
1. In the [Firebase console](https://console.firebase.google.com/u/0/), click **Add project**, then name the Firebase project **FriendlyEats**.

Remember the Project ID for your Firebase project.

2. Click Create project.
``
Important: Your Firebase project will be named FriendlyEats, but Firebase will automatically assign it a unique Project ID in the form friendlyeats-1234. This unique identifier is how your project is actually identified (including in the CLI), whereas FriendlyEats is simply a display name.
``
The application that we're going to build uses a few Firebase services available on the web:

Firebase Authentication to easily identify your users
Cloud Firestore to save structured data on the Cloud and get instant notification when the data is updated
Firebase Hosting to host and serve your static assets
For this specific codelab, we've already configured Firebase Hosting. However, for Firebase Auth and Cloud Firestore, we'll walk you through the configuration and enabling of the services using the Firebase console.

Enable Anonymous Auth
Although authentication isn't the focus of this codelab, it's important to have some form of authentication in our app. We'll use Anonymous login - meaning that the user will be silently signed in without being prompted.

You'll need to enable Anonymous login.

In the Firebase console, locate the Build section in the left nav.
Click Authentication, then click the Sign-in method tab (or click here to go directly there).
Enable the Anonymous Sign-in Provider, then click Save.
img7.png

This will allow the application to silently sign in your users when they access the web app. Feel free to read the Anonymous Authentication documentation to learn more.

Enable Cloud Firestore
The app uses Cloud Firestore to save and receive restaurant information and ratings.

You'll need to enable Cloud Firestore. In the Firebase console's Build section, click Firestore Database. Click Create database in the Cloud Firestore pane.

Access to data in Cloud Firestore is controlled by Security Rules. We'll talk more about rules later in this codelab but first we need to set some basic rules on our data to get started. In the Rules tab of the Firebase console add the following rules and then click Publish.


service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      //
      // WARNING: These rules are insecure! We will replace them with
      // more secure rules later in the codelab
      //
      allow read, write: if request.auth != null;
    }
  }
}
The rules above restrict data access to users who are signed in, which prevents unauthenticated users from reading or writing. This is better than allowing public access but is still far from secure, we will improve these rules later in the codelab.
















Welcome to the Flutter-Flashcards-Portrait-PWA wiki!

Before we build our first app, let’s get familiar with the core UI building blocks of Flutter. This tutorial is a quick introduction to the basic building blocks of Flutter that we’ll be using throughout the rest of the course. Play around with these code samples to get a feel for how UI design in Flutter works.

Main Function
Flutter will inflate the widget passed to runApp into the root widget of the application.

main.dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}
Stateless Widgets
Stateless Widgets are building blocks for the UI. They do not depend on any internal state or data. They have a build method that returns a widget - Flutter will call this method whenever the UI needs to be rendered.

main.dart
class MyApp extends StatelessWidget {
  const MyApp({ Key? key }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    // return a widget here
  }
}
Material App
The MaterialApp is the root of your Flutter app. It is required to work with many built-in widgets. It also allows you to configure global routes and themes.

MaterialApp(
  theme: ThemeData(),
  routes: myRoutes,
  home: const MyHomePage(),
)
Container
A Container is a is the most layout widget. It takes a single child and allows you to control alignment, padding, margin, width, height, and more.

Tip: Use widgets like SizedBox and Padding instead of a container to make your code more readable.

Container(
  margin: EdgeInsets.all(10),
  padding: EdgeInsets.all(10),
  width: 100,
  height: 100,
  decoration: BoxDecoration(
    color: Colors.red,
    border: Border.all(
      color: Colors.black,
      width: 5,
    ),
  ),
  child: Text('Hello World'),
)
Flex Layout
Flex layout allows you to arrange widgets in a Row or a Column. It’s very similar to CSS flexbox where the parent widget controls the flow of its children. You can control individual children using the Expanded and Flexible widgets.

Col(
    children: [
        Expanded(
            child: Container(
            color: Colors.red,
            height: 100,
            ),
        ),
        Expanded(
            child: Container(
            color: Colors.green,
            height: 100,
            ),
        ),
    ]
)
Stack
A Stack is a layout widget that allows you to position widgets on top of each other. The last item in the stack will be on top.

Stack(
    children: [
        Container(
            color: Colors.red,
            width: 100,
            height: 100,
        ),
        Icon(Icons.verified)
    ],
)
List View
A ListView is a widget that displays a list of children in a scrollable view. You can control the scroll direction, physics, and more.

Create a dynamic list of items using a ListView.builder, for example:

import 'dart:math';

randomColor() {
  return Color((Random().nextDouble() * 0xFFFFFF).toInt()).withOpacity(1.0);
}

/// ...

ListView.builder(
    itemBuilder: (_, index) {
        return Container(
            color: randomColor(),
            width: 500,
            height: 500,
        );
    },
),
Stateful Widgets
Stateful widgets provide widgets with state, which is just data that changes. Use the setState() method to update the state of a widget and it will be re-rendered with the latest data.

class MyApp extends StatefulWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  State<MyApp> createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  int count = 0;

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        floatingActionButton: FloatingActionButton(
          child: Icon(Icons.add),
          onPressed: () {
            setState(() {
              count++;
            });
          },
        ),
        body: Center(
          child: Text('$count'),
        ),
      ),
    );
  }
}
Basic Navigation
Use the Navigator to push and pop widgets on the navigation stack. The Scaffold class will automatically handle the back button for you.

class HomeScreen extends StatelessWidget {
  const HomeScreen({
    Key? key,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Colors.green,
        title: const Text('Flutter is Fun!'),
      ),
      body: ElevatedButton(
        child: Text('Navigate'),
        onPressed: () {
          Navigator.push(
            context,
            MaterialPageRoute(
              builder: (_) => AboutScreen(),
            ),
          );
        },
      ),
    );
  }
}

class AboutScreen extends StatelessWidget {
  const AboutScreen({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('about'),
      ),
    );
  }
}
