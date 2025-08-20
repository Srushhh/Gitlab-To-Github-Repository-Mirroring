## Gitlab To Github Repository Mirroring

# Introduction
Repository mirroring is the process of keeping one repository (source) automatically in sync with another repository (target). In the case of GitLab to GitHub mirroring, GitLab pushes changes from your GitLab repo to a GitHub repo whenever you update the source.

## What Is Mirroring
In DevOps, mirroring refers to the synchronization of a code repository, typically a Git repository, between two or more locations, such as different DevOps platforms or even within the same platform. This ensures that changes made in one repository are reflected in the mirrored repository

## Why Use Mirroring
Mirroring in DevOps is about reliability, speed, collaboration, and safety. It keeps everything available and synchronized across tools, regions, and teams.

## Objective
GitLab to GitHub mirroring is to keep a real-time or scheduled synchronized copy of your GitLab repository on GitHub.

## Tools Used
-Gitlab

GitLab is a web-based DevOps platform that provides a complete CI/CD toolchain for software development, all in a single application. It is widely used for source code management (SCM) using Git and includes powerful features for collaboration, automation, and deployment.

-Github

GitHub is a cloud-based platform for version control and collaboration, built around Git, the popular distributed version control system. It allows developers to store, manage, track, and collaborate on code for any project, from open source to enterprise software.

-Git (CLI)

Git is a distributed version control system that helps developers track changes in source code, collaborate with others, and manage different versions of their code efficiently.

-Personal Access Tokens (PAT) 

A Personal Access Token (PAT) is a secure alternative to using your password for authenticating with Git services like GitHub or GitLab, especially when using the command line or automation tools.

## Steps to Mirror GitLab to GitHub

### Step-1 : Craete Repository on Github:

* First open your gitHub account and create repository 

   * Right side corner-> click on add(+) -> New Repository 

* Configure section -
   * Repository Name - Mirror-Gitlab-Repo
   * Choose - Public
   * Initialize this repository with: check in the check box
   * click on - create repository

   ![project screenshot](./img/Github-Before-Creation%201.png)

   Here your Github repo is created

   ![project screenshot](./img/github-created-%20repo%202.png)

### Step 2 : Create Token(classic) On GitHub:


   - Click on Your Profile
   - Click on Setting - Scroll down - see last option 
   - Select Developer setting 
   - click on **"Persnol access token"**
   - From that select - Tokens(classic)
   -  click on **"Generate new token"** 
   - Select from drop down list - **"Generate new token(classic)"**
   - Give Note - Mirror-token
   - Expiration Date - 30-days
   - Select scopes - check in all boxes.
   - Generate Token

After That You have to copy the Token and Paste somewhere safely. Bcz it's a one time pop-up.

we need that token in GitLab Configuration.

![project screenshot](./img/Token%203.png)

### Step 3 : Create project on GitLab :

![project screenshot](./img/Gitlab-Interface%204.png)

   - click on New Project
   - select - create blank project
   - Project name - Mirror-Github-Repo
   - Project URL - click on drop-down menu - select users
   - Visibility Level - public
   - Project Configuration - Initialize repository with a 
                                    README
   - click on **"create project"**

Here is the sample configuration of GitLab Repo.

![project screenshot](./img/Gitlab-created-project%205.png)

Here is your GitLab Repo


### Step 4 : Set up mirroring in GitLab :

![project screenshot](./img/Screenshot%206.png)

   - First click on left-side-corner marked symbol
   - Then click on Project
   - After that click on created project name

Now you can click on mention section in above image step-by-step

![project screenshot](./img/Screenshot.png)


   - First click on **"Mirroring repositories"**.
   - Then click on **"Add New"**.

![project screenshot](./img/Screenshot%20(8).png)

You Can above image to have to do some setup for Repo-Mirroring

- In first section you have to give URL(path of GitHub Repo)
    - Go to GitHub
    - Click on created repo
    - click on Code
    - Copy the HTTPS(URL).
    
![project screenshot](./img/Screenshot%20(9).png) 

In second section give **"GitHub User Name"**
   - 3rd section give **"Token"** . copy and paste here token 
   - Mirror Repository.

Here is your Repo-Mirroring created.

### Step 5 : Test the mirroring
   - Clone your gitlab repository on your local machine 
   - create one file 
   - git add . (add the file)
   - git commit -m "msg" (commit )
   - git push (push the action on remote repo)
   - Now check on Github automatically that file present in    your github repository.

   ## Overview

This project demonstrates how to mirror a GitLab repository to GitHub, enabling seamless synchronization of code between both platforms. By setting up push mirroring in GitLab, every commit or change made to the GitLab repo is automatically pushed to GitHub. This setup is ideal for backups, cross-platform visibility. 






    


    

     

    







