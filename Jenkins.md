# Jenkins
## Intro To Jenkins
### What is CI?
- Continuous Integration
- Merging Code
-Triggered By: Developers frequently pushing the code to a shared repo

- Tests are run automatically on the code before being integrated into the main code.

Benefits:
- Helps identify and resolve bugs
  - Reduces costs
- Helps to maintain a stable and functional software build
- 

### What is CD
Can mean:
- Continuous Delivery (Manual sign off/approval)
OR 
- Continuos Deployment (Automatically deploys code to production)

Continuous Delivery
- Ensure software is always in a deployable state (can be pushed to production at any time)
- Often involves producing a deployable artifact 
- Often requires manual approval for a release decision

Continuous Deployment
- Extends continuous delivery by automating the final step of deploying to production
- No manual intervention needed
- Double-edged sword:
  - Removes the human approval, relies entirely on automated processes
  - 363

## Pipelines

- Saves Money - Automating repetetive processes
- Faster time to market
- Reduced Risk - Manual Errors, Deployment Failiures
- Scalable
- Improved Quality - Catches bugs early through continuous feedback and improvement

## A Summary of our Data Pipeline

![alt text](Images/image-10.png)





## Setting up Job 1

A job is relatively easy to set up.

1. Select New Item, then name the job and select the type. We are using freestyle.
![alt text](Images/image.png)


2. You are then brought to the config page. Here, I have configured it to output the OS of the VM by adding an Execute Shell to the build steps.
![alt text](Images/image-1.png)


### Connecting a job to GitHub

1. Generate a Jenkins RSA SSH Key, if needed.

2. Navigate to the GitHub repo you'd like to connect.

- Repo
  - Settings
    - Deploy Keys
      - Add Key

![alt text](Images/image-2.png)

>Ensure you select *Allow write access*



3. Build + Configure the job
   
![alt text](Images/image-3.png)

- The Project URL should not contain any reference to `.git`.
- The source code management should the SSH link to the repo and the private key added to it.


4. Adding a new key to Jenkins

![alt text](Images/image-3.png)

5. Change branch from master


![alt text](Images/image-4.png)

1. Enable WebHook
   
**YOU DO NOT WANT TO DO THIS FOR ALL INSTANCES IN THE PIPELINE**
![alt text](Images/image-5.png)

7. Adding a webhook to your repo

Repo
-   Settings
    -   Webhooks


![alt text](Images/image-6.png)


## Setting up Job 2

Job 2 includes merging the development branch with the main branch after passing the tests.

### 1. Connect the job to the repository the same as Job 1, minus the webhook.


### 2. 
  #### a. Merging using the command line
Using the execute shell we can merge and push with 3 lines:

```
git checkout main
git merge origin/dev
git push origin main
```

#### b. Merging and Pushing using Github Publisher
Merging:
<br>

![alt text](Images/image-7.png)

Pushing:
<br>

![alt text](Images/image-8.png)

## Setting up Job 3

Job 3 included deploying the app on an EC2 instance detatched from Jenkins.


### 1. Connect job 1 to Github the same way as Job 2.


### 2. Add the AWS SSH Key and NodeJs

We need to SSH into the machine to run commands, so add the key used on AWS:
<br>

![alt text](Images/image-9.png)

### 3. Use the execute shell to SSH into the VM

``` bash
ssh-keyscan [PUBLIC IP] >> ~/.ssh/known_hosts #Adds VM as known host, no human intervention
scp -r app/ ubuntu@[PUBLIC IP]:~/ #Copy the app files into the users home directory

#Block of bash code to run on the 
ssh ubuntu@[PUBLIC IP] << 'EOF'

#Install Dependencies
cd ~/app/
npm install
sudo npm install -g pm2

#Clear previous deploys and run the app
pm2 delete all
pm2 start index.js --name "my-app" 
EOF
```

> Note: You -must- copy into the users home directory, they will not have permission to copy into the root directory directly



``` bash
ssh-keyscan 54.75.35.25 >> ~/.ssh/known_hosts
scp -r app/ ubuntu@54.75.35.25:~/
ssh ubuntu@54.75.35.25 << 'EOF'

cd ~/app/
npm install
sudo npm install -g pm2

pm2 delete all
pm2 start index.js --name "my-app" 
EOF
```

## Pipeline Result

![Deployed App 1](<Images/Screenshot 2026-05-27 at 10-40-44 Sparta App.png>) 


![Deployed App 2](<Images/Screenshot 2026-05-27 at 10-44-46 Sparta App.png>)
