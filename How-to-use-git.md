# Git Documentation # 
This will guide you on how to use **git** and **git flow** for better *Team collaboration*.   
In order to used **GIT** we must first understand *what is git for?* and *what is git flow?*

In this guideline, We are going to learn *Git Flow* and *Git Functions*.  

## GIT Installation (mac) ##
Download setup from https://git-scm.com/download/mac  

Easy way:   
1. Open terminal

2. Type git  

If you don't have git yet, it will prompt something like "install git now". Install.

**Configuring Git**  
To use git, you must have github account. If you don't, please check here https://github.com/ .  
In your github account, you used the specific email, and that email holds the bridge between *remote repository* and *local repository*.  

Then follow this steps :   
1. Open terminal

2. Set your git name using the command "$git config --global user.name[name]".
This will set the name to your commit transactions.  

3. The set the email using the command "$git config --global user.email [email address]" .  

**Now you're set!**.  
**Let's Begin**.  

## What is Git? #
First you must understand the difference between **Local Repository** and **Remote Repository**.  

*Local Repository* is exact copy of the project you want to be involve with, BUT it is place in you local directory.  

*Remote Repository* is the original link web-base form of repository. 
________
*Git* is an open source system that allows developer teams to collaborate with each other  
and share ideas for the project. Each member can modified the code and get output **without altering  
the original source code**.

*Git* is consist of series of steps.
And those steps are:
- Clone Repository
- Create Branch
- Add Commit
- Push Origin
- Make Pull Request
- Code Review
- Deploy
- Merge

Let's discuss all the steps!

## Clone Repository ##
**Clone Repository** function is self explanatory. For learning purposes, further explanations are provided.    
If one developer wants to contribute to a particular project, the developer must use **Clone Repository**.   
A **Repository** is a **github** element that holds all source code for a particular project.  
To learn more about *github* please read    **https://guides.github.com/activities/hello-world/**.  

By using "$git clone PATH" command, It will copy the particular repository and make a *Local Remote Repository*.    
**PATH** is the URL of the particular repository.    

Example Execution:  
1. Copy Path  
<img width="457" alt="screen shot 2017-07-25 at 7 03 50 pm" src="https://user-images.githubusercontent.com/28421290/28569374-18a91e54-716c-11e7-90dd-c2b44f1ace4a.png">    

2. Use $git clone PATH  
<img width="569" alt="screen shot 2017-07-25 at 7 01 17 pm" src="https://user-images.githubusercontent.com/28421290/28569532-bc3f4700-716c-11e7-905c-731bf691f8f1.png">    
  
  
- You can see your *cloned repository* or *cloned source code* in the directory where you copy it.  
<img width="272" alt="screen shot 2017-07-25 at 7 14 31 pm" src="https://user-images.githubusercontent.com/28421290/28569689-870305ee-716d-11e7-8356-6a0046078385.png">  
  
  
## Create Branch ##
First, you must change directory the repository that you cloned. In this sample case, it is "$cd sampleReact" . 

*Branch* is a github element. It is a exact copy of the repository, the source code and everything,  
and intended to be modify for a specific features. Branch names are needed to be specified to what  
the branch is for.  

Example you have a local repository named **master**. By using the command "$git branch [Branch_name]",  
you will have an exact copy of **master** is local repository. And in branch is where you revise the code  
for the feature the you have in mind. This modification only takes effect in the new branch and it will  
not affect the main branch or the **master**.  

You can check local branches by using the command "$git branch".

Sample Execution:
1. Check branches by using "$git branch"  
<img width="313" alt="screen shot 2017-07-25 at 8 19 46 pm" src="https://user-images.githubusercontent.com/28421290/28571700-b686937c-7176-11e7-9a2d-b9b0d43f53b9.png">
  
2. Create new branch "$git branch [Branch_name]"  
<img width="389" alt="screen shot 2017-07-25 at 8 22 11 pm" src="https://user-images.githubusercontent.com/28421290/28571835-394e1dfc-7177-11e7-8642-a791671bfae4.png">
  
3. Move to new branch using "$git checkout [Branch_name]"  
<img width="403" alt="screen shot 2017-07-25 at 8 27 13 pm" src="https://user-images.githubusercontent.com/28421290/28571950-ae942cc8-7177-11e7-9dc4-b398bed29a57.png">  

4. Check what branch are you on using "$git branch".  
<img width="321" alt="screen shot 2017-07-25 at 8 34 17 pm" src="https://user-images.githubusercontent.com/28421290/28572234-b38526a0-7178-11e7-9e57-b8b7b6366c72.png">
  
Now you can modify and start coding the new feature of the project in the new branch  
without altering the master branch.  

**NOTE:** *master* branch should not be revise cause it holds the original source code.  
Create a branch for every features or modifications.  
  
## Add Commit ##
Once the branch is created, you now make changes. Every changes, either, add, edit, delete a file,  
is called **Commit**. By adding *commits* to your branch, you can keep track on all of your progress.  
All commits must come with side messages, this messages is denoted by the command "-m".  
For you to commit, you must add the, edited, added or deleted file using the command "$git add [fileName]"  
and then commit using the command "$git commit -m "commit message here"".  

Sample Execution:  
1. Modify the file.  
<img width="439" alt="screen shot 2017-07-25 at 8 55 16 pm" src="https://user-images.githubusercontent.com/28421290/28572990-a1098ed2-717b-11e7-8dcd-c4f31867043b.png">

  
2. Check the what files have been modified by using "$git status" command  
<img width="550" alt="screen shot 2017-07-25 at 8 56 19 pm" src="https://user-images.githubusercontent.com/28421290/28573038-c72ac86a-717b-11e7-8f3e-89a30c1f4b61.png">
  
3. add the file using "$git add [fileName]" command. Then Check again using "$git status".  
<img width="509" alt="screen shot 2017-07-25 at 9 00 03 pm" src="https://user-images.githubusercontent.com/28421290/28573430-3b913b98-717d-11e7-89b3-530f60b62d8d.png">  

4. Make commit with side message "-m" using "$git commit -m"message"" command.  
<img width="543" alt="screen shot 2017-07-25 at 9 04 13 pm" src="https://user-images.githubusercontent.com/28421290/28573340-ef1dd712-717c-11e7-92cc-08adec1a576d.png">
  
**NOTE:** commit messages should be the definition of what you add, edit, or delete. As shown in the example, the commit message was "add new content" because it was the change that have been made.

## Push Origin ##
**Push Origin** is the command to push your modified branch to the original repository. By pushing, your remote branch becomes an extend branch in original repository where it can be viewed by other people.  
To push a specific branch, you must use the command "$git push origin [branch_name]". 
You then can check it in the original repository in github.  

Sample Execution: 
1. Push origin via "$git push origin [branch_name]".  
<img width="493" alt="screen shot 2017-07-25 at 9 23 47 pm" src="https://user-images.githubusercontent.com/28421290/28574143-953f48cc-717f-11e7-91ee-31f27cbf03d9.png">
  
2. Check it in the original repository.
<img width="444" alt="screen shot 2017-07-25 at 9 25 09 pm" src="https://user-images.githubusercontent.com/28421290/28574189-c81f9d96-717f-11e7-9255-0ea820c60122.png">
  

## Open Pull Request ##
Opening pull request needs to be done manually. Doing a remote pull request is possible **BUT** it is too complicated and impractical. By doing it manually you can save time and get the same result.

**Pull Request** is a request that you send to the original author. Through **Pull Request**, you're asking the author to review your code and check if the alterations are correct. **Pull Request** also indicates that, you want your code, or branch to be merge with the original repository.  

Sample Execution: 
1. In the branch list drop down. Select the branch that you want to **Pull Request**   
<img width="330" alt="screen shot 2017-07-25 at 9 41 32 pm" src="https://user-images.githubusercontent.com/28421290/28574983-24b249e4-7182-11e7-8099-bccabee4e39b.png">
  
2. Click the button New Pull Request.  
<img width="325" alt="screen shot 2017-07-25 at 9 44 10 pm" src="https://user-images.githubusercontent.com/28421290/28575089-7620974a-7182-11e7-876d-8e5495427eea.png">
  
3. Compare ** Master** branch to your branch.  
<img width="843" alt="screen shot 2017-07-25 at 9 46 50 pm" src="https://user-images.githubusercontent.com/28421290/28575200-d45624f6-7182-11e7-91d3-c76c4774d2e8.png">

- Upon comparing, you can see the difference between the two branched on the lower part of the page.  
<img width="1238" alt="screen shot 2017-07-25 at 9 48 35 pm" src="https://user-images.githubusercontent.com/28421290/28575274-0dc86f82-7183-11e7-9425-c61baab05d81.png">
  
4. Click Create Pull Request to Proceed.  
<img width="189" alt="screen shot 2017-07-25 at 9 50 36 pm" src="https://user-images.githubusercontent.com/28421290/28575376-51b5f034-7183-11e7-8e01-e11c5280db49.png">
  

**NOTE:** You can specify a person to review your code by clicking request reviewer.  
<img width="320" alt="screen shot 2017-07-26 at 7 36 39 pm" src="https://user-images.githubusercontent.com/28421290/28619207-d9ffb400-7239-11e7-8fe3-d43877b816f4.png">


## Code Review ###
**Code Review** is checking or reviewing codes. It is usually used by authors to check their members code.  
When you open a pull request, your team or the author can review your code. That then opens a discussion about your teams coding rules. Either you need to fix the codes spacing or some format needs to follow by the team.  

During the review, there might be some corrections and needed alterations in your code. If that happens, you can just modify you code and then do the **Add Commit** and **Push Origin** steps again. It will automatically regenerate the new commit in the pull request you opened. No need to Open another pull request.  

You can see the difference between the two compiled source at the bottom part. "+" sign indicate *added lines* and "-" sign indicates *removed lines*.  
<img width="1238" alt="screen shot 2017-07-25 at 9 48 35 pm" src="https://user-images.githubusercontent.com/28421290/28610396-c7cb9e08-721a-11e7-9323-ecb1210c8a0e.png">
  
During code reviews, reviewers can leave comment on the specific line to tell the developer what modification should be taken in action. To do it, you just need to hover the house into the line number and press the "+" button.  
<img width="642" alt="screen shot 2017-07-26 at 4 00 11 pm" src="https://user-images.githubusercontent.com/28421290/28610654-a60cbf62-721b-11e7-8687-0101445bec49.png">
  

## Deploy ##
**Deploy** is the process where after the author reviews your code (or possibly you review other people's code).  
If the code has been approved by the author, he can now the deploy the code as a *ready to merge material* to the original branch.  

Upon deploying it will verify the code merging to the two *branches*. The possibility of issue(s) that will occur is inevitable. If there is an issue(s) or conflict between the two branches, you can step back and check *what is the conflict* and *why it occurs*.  

Sample Execution:  
1. Approved the code.  
<img width="417" alt="screen shot 2017-07-26 at 8 44 44 pm" src="https://user-images.githubusercontent.com/28421290/28621386-529cb0a8-7243-11e7-8ff0-423b7b0c5b3e.png">
 

2. Check for issue(s) and conflict(s)  
<img width="798" alt="screen shot 2017-07-26 at 8 47 20 pm" src="https://user-images.githubusercontent.com/28421290/28621539-dfeeddfa-7243-11e7-9411-847a778ab91c.png">


## Merging ##
**Merging** is the final step of the flow. This is the step where the two branches will be merge. In other words this is the part where you feature will be mixed in the original project. But before merging, you man ensure that no conflict(s) exist and no issue(s) between the two branches.  

Sample Execution:  
1. Ensure that there are no conflict(s) exist.  
<img width="792" alt="screen shot 2017-07-26 at 7 30 54 pm" src="https://user-images.githubusercontent.com/28421290/28619020-27aa24a2-7239-11e7-9831-e466ba0fc4ba.png">


2. Click Button merge branch.  
<img width="789" alt="screen shot 2017-07-26 at 7 31 18 pm" src="https://user-images.githubusercontent.com/28421290/28619049-434ba686-7239-11e7-9c4c-b0cbe3a791e8.png">

 
3. Confirm merging.  
<img width="819" alt="screen shot 2017-07-26 at 7 31 34 pm" src="https://user-images.githubusercontent.com/28421290/28619095-693ce454-7239-11e7-8829-3b4f348e2fae.png">
**NOTE:** Leave message or title of merging

4. Delete the branch that has been merge. (Example: After merging the *newBranch* to the *Master* branch, you must delete the *newBranch*. If not deleted, it will only make mess on the repository cause that branch is useless upon merging it to the base branch).  
<img width="805" alt="screen shot 2017-07-26 at 7 31 53 pm" src="https://user-images.githubusercontent.com/28421290/28619135-919d5e92-7239-11e7-82cf-588ab75eed43.png">
 


______________________   
For more information about **Git Flow** : https://guides.github.com/introduction/flow/

# Git Command Lines and Functions #

- **$git clone PATH**   
This clones the repository of the path you inputed. (Remember: PATH is the URL of the repository you want to clone).  
  
- **$git branch**  
To check for your local branches. And what branch you're on.

- **$git branch [Branch_name]**  
Create Branch.  

- **$git status**  
See what changes (Edit, Delete, Add) you have done in what branch. And what 

- **$git add [filename]**  
Adds the new file is git branch stage.  

- **$git add .**  
Adds all files.  

- **$git commit -m "[commit message]"**  
Commits the changes of the files with side message.  
**REMEMBER**: commit messages should be specify to what particular changes you have made.  

- **$git push origin [branch_name]**  
Pushes the local branch to the repository path or link.

- **$git branch -d [branch_name]**  
Deletes particular branch.  

- **$git checkout [branch_name]**  
Switches to the specified branch.  

- **$git pull origin [branch_name]**  
This pulls specified branch from remote repository.
 