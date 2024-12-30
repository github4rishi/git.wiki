1. How to rebase/refresh the feature branch?

             a. First, checkout to the master branch and pull all the latest changes to the master.

             >git checkout master

             >git pull

             b. Checkout to the feature branch          

             >git checkout <<feature-branch>        

             c. Confirm that you are in the feature branch

             >git branch          

             d. Merge changes of the master branch to the feature branch

             >git merge origin master

             e.  Push the refreshed feature branch to Cloudlab. 

             >git push

             f. Verify in the Cloudlab that the changes to the feature branch were pushed successfully.



2.       Tip:  We can use the GIT command from the VS code. 

          Ctrl + tilde key (~) = press both these keys to open a command line interface to execute any GIT commands.

    

          

3.  Create a branch and push that branch to remote.
   common workflow: 
                     - create a branch 
                    - add features 
                    - add and commit branch
                    - push to remote repo
                    - developers/system engineers will get the changes done in the new branch and approve the branch
                    - once approved, we need to merge the branch with the master branch
                    - checkout to the master branch
                    - pull changes from the remote master branch to the local master branch
                    - merge changes to the master branch
                    - push the master branch to the remote repo
                    - delete local and remote branches.
          

  a. create a branch for a desired feature.
                     git branch   <branch_name>
                     git checkout <branch_name>
                     git branch 
                     
   b. work on that branch, add features etc.
            
   c. add and commit the changes made to the branch.
               git status
               git add -A
               git commit -m "<message>"               
                               
   d. push the branch to the remote repository
               git push -u origin <branch-name>
                
       All the tests run well and we are all set to merge the branch to the master.
                     
   e. checkout to the master branch
               git checkout master
               git pull origin master 
     
   f. merge your branch to the master branch.
               git branch --merged: shows all the branches that are merged so far. 
               git merge <branch_name>: merge changes to the master branch.
                   
   g. push local master branch to remote master branch.
               git push origin master 
               
  h. delete local and remote branches
               git branch --merged -> to see that the branch is merged
               git branch -d <branch-name>
               git branch -a
               git push origin --delete <branch_name>       
                      



 4.  First-time setup, set basic configuration values.
    yum install git
    git --version
    
    set config values:
    To know who is checking in/checking out?
    
    git config --global [user.name] "<<firstname lastname>>"
    git config --global user.email "<<email-id>>"

   For instance,

   git config --global user.name "Rishi Kapoor"

   git config --global user.email "rishi.r.kapoor@oracle.com"

    check values set:
    git config --list
    check values set:
    git config --list



5. Need help?
  git help <verb> or git <verb> --help
  git config --help



6.  Git - Three-stage architecture 
      
   1. Working area: untracked files.
   2. Staging area: we organise files that we want to commit, (basically make files ready to be committed)
   3. Committed area: the files which are finally committed to be used for the project.



7. Tip:  After the GIT install, the clone feature will be enabled in VS code.

     Install git on Windows. 

    [ https://git-scm.com](https://git-scm.com/)
   

8.  Track existing projects locally or remotely
   local code base you need to start tracking using git
   
   cd <to the project directory>
   git init 
   
   rm -rf .git -> in case to stop tracking any of our projects.
   
   git status 

   Let's say want to ignore tracking of some file(s)
   touch .gitignore 
   add the files to ignore(not to be tracked) in the file ".gitignore"
   you can also use wildcards 

  

9.  Add files to the staging area:
   git add -A: to add files in the project to the staging area
   git add <filename>: to add specific files to the staging area
      
   Remove files from the staging area:
   git reset <filename>
   
   In case you want to remove everything from the staging area:
   git reset

10. commit files:
    git add -A
    git commit -m "Initial commit"
   
    git log: to see the details of the commit we just made.
































































































































































