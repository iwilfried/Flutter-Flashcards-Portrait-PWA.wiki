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

Many common tasks performed using the CLI, such as deploying to a Firebase project, require a **project directory**. You establish a project directory using the `firebase init` command. A project directory is usually the same directory as your source control root, and after running `firebase init`, the directory contains a `firebase.json` configuration file.  

To initialize a new Firebase project, run the following command from within your app's directory:  

```  
firebase init  
```   

>**Note:** The firebase init command does not create a new directory. If you're starting a new app, you must first make a directory, then run firebase init from within that directory.
 

The `firebase init` command steps you through setting up your project directory and some Firebase products. During project initialization, the Firebase CLI asks you to complete the following tasks:

- Select desired Firebase products to set up in your Firebase project.  

This step prompts you to set configurations for specific files for the selected products. For more details on these configurations, refer to the specific product's documentation (for example, [Hosting](https://firebase.google.com/docs/hosting/quickstart#initialize). Note that you can always run `firebase init` later to set up more Firebase products.

- Select a default Firebase project.

This step associates the current project directory with a Firebase project so that project-specific commands (like `firebase deploy`) run against the appropriate Firebase project.

It's also possible to [associate multiple Firebase projects](https://firebase.google.com/docs/cli#project_aliases) (such as a staging project and a production project) with the same project directory.

At the end of initialization, Firebase automatically creates the following two files at the root of your local app directory:

- A [firebase.json](https://firebase.google.com/docs/cli#the_firebasejson_file) configuration file that lists your project configuration.

- A `.firebaserc` file that stores your project [aliases](https://firebase.google.com/docs/cli#project_aliases).  

### The firebase.json file
The [firebase init](https://firebase.google.com/docs/cli#initialize_a_firebase_project) command creates a `firebase.json` configuration file in the root of your project directory.

The `firebase.json` file is required to [deploy assets with the Firebase CLI](https://firebase.google.com/docs/cli#deployment) because it specifies which files and settings from your project directory are deployed to your Firebase project. Since some settings can be defined in either your project directory or the Firebase console, make sure that you resolve any potential [deployment conflicts](https://firebase.google.com/docs/cli#deployment_conflicts).

You can [configure most Firebase Hosting options](https://firebase.google.com/docs/hosting/full-config) directly in the firebase.json file. However, for other [Firebase services that can be deployed with the Firebase CLI](https://firebase.google.com/docs/cli#deployment), the `firebase init` command creates specific files where you can define settings for those services, such as an `index.js` file for Cloud Functions. You can also set up [predeploy or postdeploy hooks](https://firebase.google.com/docs/cli#hooks) in the `firebase.json` file.  

> **Note:** If you run firebase init again for any Firebase service, the command will overwrite the corresponding section of the firebase.json file back to the default configuration for that service.  

The following is an example firebase.json file with default settings if you select Firebase Hosting, Cloud Firestore, and Cloud Functions for Firebase during initialization.  

`{
  "hosting": {
    "public": "public",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ]
  },
  "firestore": {
    "rules": "firestore.rules",
    "indexes": "firestore.indexes.json"
  },
  "functions": {
    "predeploy": [
      "npm --prefix \"$RESOURCE_DIR\" run lint"
    ]
  }
}`
 

