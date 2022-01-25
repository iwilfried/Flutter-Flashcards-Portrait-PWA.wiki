Firebase Hosting provides fast and secure hosting for your web app, static and dynamic content, and microservices. 

[Firebase Console](https://console.firebase.google.com/)  

![](https://res.cloudinary.com/iicamp/image/upload/v1643132470/Learn11_zcnuz5.png)

![](https://res.cloudinary.com/iicamp/image/upload/v1643053390/Learn06_bcrkmz.png)  
[Learn more](https://firebase.google.com/docs/projects/learn-more?authuser=1)   
[View docs](https://firebase.google.com/docs?authuser=1)  
 

Firebase > Firebase Documentation > **Build** ... *Hosting*

# Firebase Hosting
  
[Firebase Hosting](https://firebase.google.com/docs/hosting) is production-grade web content hosting for developers. With a single command, you can quickly deploy web apps and serve both static and dynamic content to a global CDN (content delivery network).  

## [Get started](https://firebase.google.com/docs/hosting/quickstart) with Firebase Hosting 

Firebase Hosting gives you a fast, secure, and reliable way to host your app's static assets (HTML, CSS, JavaScript, media files, etc.) as well as to serve dynamic content and host microservices.

Our production-grade hosting is backed by a global content delivery network (CDN). Hosting serves your content over SSL, by default, and can be used with your own custom domain or on your project's subdomains at no cost on web.app and firebaseapp.com. 

[Hosting](https://firebase.google.com/docs/hosting)
 
## Step 1: Create a Firebase project  

**Before you begin** to set up `Firebase Hosting`, you need to create a [Firebase project](https://firebase.google.com/docs/web/setup).  

In the [Firebase console](https://console.firebase.google.com/), click **Add project**.

To create a new project, enter the desired project name.

> Firebase generates a unique ID for your Firebase project based upon the name you give it. If you want to edit this project ID, you must do it now as it cannot be altered after Firebase provisions resources for your project. Visit [Understand Firebase Projects](https://firebase.google.com/docs/projects/learn-more) to learn about how Firebase uses the project ID.  

If prompted, review and accept the `Firebase terms`.

Click **Continue**

Click **Create project**

Firebase automatically provisions resources for your Firebase project. When the process completes, you'll be taken to the overview page for your Firebase project in the Firebase console.  

[Hosting](https://firebase.google.com/docs/hosting)  


## Step 2: Install the SDK and initialize Firebase  

**Windows**

Install Firebase using npm:

```
npm install firebase  
```  

> What is CLI firebase?
The Firebase CLI is a utility used to administer Firebase projects and perform tasks such as Realtime Database management tasks from the command-line of a terminal or command-prompt window. The Firebase CLI is also the method by which Firebase Cloud Functions are deployed and managed.  

> Can you deploy a website using firebase hosting without using firebase CLI?
A Gmail Account, which will be required to sign-in to firebase. Node JS, is required to install Firebase-CLI (command-line interface) which will deploy or website to the servers. You must be ready with a static website.26.11.2020  

> Is Firebase an SDK or API?
Firebase is an app development platform that provides integrated tools to help you build, grow and monetize your apps. The Firebase SDK enables access to the Firebase services in an intuitive and idiomatic manner on several platforms.  

https://firebase.google.com/docs/hosting/use-cases  

To use npm (the Node Package Manager) to install the Firebase CLI, follow these steps:

Install Node.js using nvm (the Node Version Manager).
Installing Node.js automatically installs the npm command tools.

Note: The Firebase CLI requires Node.js v10.13.0 or later. Some Firebase features might require specific versions of Node.js, so check each Firebase product's getting started page for any specific Node.js requirements.  

Install the Firebase CLI via npm by running the following command:

```
npm install -g firebase-tools  
```  
```  
firebase init hosting  
```  
![](https://res.cloudinary.com/iicamp/image/upload/v1643136152/Learn13_ijrp4a.png)


This command enables the globally available firebase command.

The firebase NPM package contains the Firebase SDK for client-side JavaScript, so that you can use Firebase inside your app.
The firebase-tools NPM package contains the Firebase command-line interface, so that you can call commands like firebase deploy or use the Firebase emulator suite on your machine.
The firebase-admin NPM package contains the Firebase SDK for Node.js on trusted environments (such as your development machine, a server you control, or Cloud Functions). This allows you to run Node.js scripts that access you Firebase project with administrative privileges.  


## What can you do with Firebase Hosting?  

### What is Firebase Hosting?  

Host your single-page web apps, marketing websites, and static and dynamic assets

````Benefit from Firebase Hosting's unique optimization for serving single-page web apps and static websites. Delivery of static assets (HTML, CSS, JavaScript, fonts, etc.) is powered by our SSD backend storage and a global CDN with edge locations across all major locations in the world. You can even cache your dynamic content on the global CDN. All sites hosted by Firebase also get an SSL certificate at no cost, so your content is always delivered securely.  
```  

