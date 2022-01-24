After installing the CLI, you must authenticate. Then you can confirm authentication by listing your Firebase projects.

1. Log into Firebase using your Google account by running the following command:  

```  
firebase login  
```  
This command connects your local machine to Firebase and grants you access to your Firebase projects.  

2. Test that the CLI is properly installed and accessing your account by listing your Firebase projects.  
Run the following command:  
```  
firebase projects:list  
````
The displayed list should be the same as the Firebase projects listed in the [Firebase console](https://console.firebase.google.com/u/0/).  

## Update to the latest CLI version  
Generally, you want to use the most up-to-date Firebase CLI version.  

> In many cases, new features and bug fixes are available only with the latest version of the Firebase CLI. It's a good practice to frequently update the CLI to its latest version.  

How you update the CLI version depends on your operating system and how you installed the CLI. 

**Windows**  

```  
npm install -g firebase-tools  
```  

## Initialize a Firebase project  

Many common tasks performed using the CLI, such as deploying to a Firebase project, require a **project directory**. You establish a project directory using the *firebase init* command. A project directory is usually the same directory as your source control root, and after running firebase init, the directory contains a firebase.json configuration file.  

To initialize a new Firebase project, run the following command from within your app's ```diff this text is highlighted in green``` directory:  

```diff this text is highlighted in green```  

