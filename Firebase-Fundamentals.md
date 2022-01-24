## Get started with Firebase  
### Add Firebase to an app  
> **Web**  

Follow this guide to use the Firebase JavaScript SDK in your web app **or as a client for end-user access**, for example, in a Node.js desktop or IoT application.  

## **Step 1:** Create a Firebase project and register your app  

Before you can add Firebase to your app, you need to create a **Firebase project** and **register your app with that project**.  
When you register your app with Firebase, you'll get a `Firebase configuration object` that you'll use to connect your app with your Firebase project resources.  

## Create a Firebase project  

1. In the [Firebase console](https://console.firebase.google.com/u/0/), click **Add project**.

- To add Firebase resources to an existing Google Cloud project, enter its project name or select it from the dropdown menu.

- To create a new project, enter the desired project name. You can also optionally edit the project ID displayed below the project name.

> Firebase generates a unique ID for your Firebase project based upon the name you give it. If you want to edit this project ID, you must do it now as it cannot be altered after Firebase provisions resources for your project. Visit Understand Firebase Projects to learn about how Firebase uses the project ID.  

2. If prompted, review and accept the Firebase terms.

3. Click Continue.

4. (Optional) Set up Google Analytics for your project, which enables you to have an optimal experience using any of the following Firebase products:  

- Firebase Crashlytics
- Firebase Predictions
- Firebase Cloud Messaging
- Firebase In-App Messaging
- Firebase Remote Config
- Firebase A/B Testing  

If you create a new account, select your Analytics reporting location, then accept the data sharing settings and Google Analytics terms for your project.  

> You can always set up Google Analytics `later` in the Integrations tab of your settings Project settings.  

5. Click **Create project** (or **Add Firebase**, if you're using an existing Google Cloud project).

Firebase automatically provisions resources for your Firebase project. When the process completes, you'll be taken to the overview page for your Firebase project in the Firebase console.  

## Register your app  
After you have a Firebase project, you can register your web app with that project.

1. In the centre of the Firebase console's project overview page, click the Web icon (plat_web) to launch the setup workflow.
If you've already added an app to your Firebase project, click Add app to display the platform options.

2. Enter your app's nickname.
This nickname is an internal, convenience identifier and is only visible to you in the Firebase console.

3. Click Register app.
Follow the on-screen instructions to add and initialize the Firebase SDK in your app.
You can also find more detailed instructions for adding, initializing, and using the Firebase SDK in the next steps of this getting started page.

If you don't already have a JavaScript project and just want to try out a Firebase product, you can download one of our quickstart samples.  

## Step 2: Install the SDK and initialize Firebase  
Install Firebase using npm:  
```  
npm install firebase  
```  

## Setting up a Firebase project and registering apps  

PS C:\Users\User\Documents\Development\flutter\Project-App-GitHub\Flutter-Flashcards-Portrait-PWA\Flutter-Flashcards-Portrait-PWA.wiki> firebase
Usage: firebase [options] [command]

Options:
  -V, --version                                               output the version number                                      
  -h, --help                                                  output usage information

**The project name**
When you create a project, you provide a project name. This identifier is the internal-only name for a project in the Firebase console, the Google Cloud Console, and the Firebase CLI. The project name is not exposed in any publicly visible Firebase or Google Cloud product, service, or resource; it simply serves to help you more easily distinguish among multiple projects.

> **Note:** The project number and the project ID are the truly unique identifiers for a project across all of Firebase and Google Cloud.
You can edit a project name at any time in the settings Project settings of the Firebase console. The project name is displayed in the top pane.  



