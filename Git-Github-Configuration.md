## Using Git/Github

If you have never worked with Github/Git before, [use this helpful guide to get comfortable with a variety of commands](https://docs.github.com/en/get-started/quickstart/git-and-github-learning-resources)

## SSH Clone

To get started with the Princeton RaceCar Package, click the button on the upper right corner of the home page to "fork" the repository. The purpose of a fork is to make an identical copy of our package within your own private repository to save changes without affecting this repository. 

Once you create a package, you should save a local copy of your new repository on your machine. We are going to utilize the "ssh" clone feature rather than cloning through an HTTP link. To do so, follow the instructions first [at this link](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to generate a unique SSH key and then [at this link](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account?tool=webui) to add it to your github account. Once that's done, you can clone the package on your local machine using this command:

`git clone --recurse-submodules [your ssh key here]`

With that, you should be able to see the Princeton RaceCar package on your own device!  

## Finish Setup
_This step is only necessary if you forgot to include the parameter `--recurse-submodules`_ while cloning your fork.  

To fully set up, also run the submodule command. This will install a few additional packages so that you don't face any errors later on. 
`./update_submodule.sh`. The package is now fully set up! Next, learn to install ROS to start running a robot!