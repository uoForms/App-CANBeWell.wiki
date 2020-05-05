This is a quick link to the official tutorial: 

https://firebase.google.com/docs/hosting/quickstart

And I record a video tutorial here: https://youtu.be/xqgMr091xhM

All the steps followed are based on you have already installed npm and Node.js

1. Firestore and hosting should be activated.
2. Build your web app on a local machine: "run npm run-script build" or "yarn build" in the path of the project folder.
3. Go to firebase - hosting to enable your firebase hosting function.
4. Run "npm install -g firebase-tools" to install the Firebase CLI
5. Run "firebase login" to login to your google account. Note: it is important to ensure your user account is the right account of your project, as chrome may log in your google account automatically, and this step can let you re-login your Google account.
6. Run a "firebase projects:list" to see if you are working on the right project. Your default project is the first project you have created on firebase, so it is possible that you are not in the right project. If you are not in the right project, you can run "firebase use <project_id>"  or edit firebase.json to switch to the right project. Also you may need to edit firebase.json to specify the hosting domain "site": "%site name%".
7. Run "firebase init" to initialize the hosting in your local machine, choose "Hosting Setup" by space and return. If you use the default setting, it is the public folder, but as the default setting of this project, please edit it as "build" folder 
8. Run "firebase deploy" to deploy the web application to firebase. All the files in the selected folder "build" will be uploaded. Wait several minutes, and the whole webapp will be deployed and updated.
9. Rollback function is offered in Firebase - Hosting, by using this, you can roll back to the previous version.
10. Permissions and rules might be changed automatically, it should be modified in the end.
11. This is for multi-site hosting issues:
    Firebase deploy using the configuration saved in firebase.json:
{
  "hosting": {
    "site": "%site name%",
    "public": "%folder name%",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ],
    "rewrites": [
      {
        "source": "**",
        "destination": "/index.html"
      }
    ]
  }
}

And the project info saved in .firebaserc
{
  "projects": {
    "default": "%project name%"
  }
}



