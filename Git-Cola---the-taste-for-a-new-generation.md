So - this document will examine how to install and configure git cola to work with GitHub.
## Assumptions
* You have a [GitHub](https://github.com/) account.  Creating an account is really easy so if you don't have one, why not create one now
* Create an ubuntu desktop (virtual machine)
  * This machine was a 15.04 desktop running under VirtualBox 5.02

### Installing - Linux
* Install Git Cola : Here's how to install it:
  * From a command prompt issue the command 
  
        sudo apt-get install git-cola - 
  * Install using Software Centre - search for git-cola
  * if you're running ubuntu you can click on this link to [Install git-cola](apt:git-cola)
      * This will actually install git-DAG, but the dependancy is git-cola.
  
### Configuring
When launching git-cola for the first time, typically we are going to clone the git repository from github.  
* Click on Clone 
* Paste the URL of the Github repository - for scargo this is https://github.com/computamike/scargo 
* Select a folder to clone into.

Once this is complete, the project can be modified through explorer.  Staging your changes tells git what you want to apply to the repository.

Once you have changes stage you can commit.  This will add a commit record to your local repository.  At this stage Git-cola may present the following error : 
![git-cola is not aware of who you are.](https://raw.githubusercontent.com/wiki/computamike/scargo/git-cola1.png)

----
* do this
* then this
* then this


### Installing - Windows
**Windows Required Python to be installed before git-cola will work.**

