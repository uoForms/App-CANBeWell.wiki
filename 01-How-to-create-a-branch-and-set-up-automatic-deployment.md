1. Start working on the branch code that fits the new branch. As we don't want to interfere with the analytics tracking code in src/landingpage.js, the src/firebase/firebase.js(contains the realtime database configuration), the .firebaserc and firebase.json which contains the web hosting information. We may need to create a branch from a test branch

2. Rename the local git branch name with: "git branch -m transgender". (The transgender is the branch name that you may need to replace it with an expected one). 

3. Set up the upstream branch with the local branch, command: "git push origin -u transgender", push it to the origin(The remote GitHub branch)

4. Modify the .travis.yml to setup auto-deployment in the new branch. Add the new branch name under the deploy: on : branch: - transgrender