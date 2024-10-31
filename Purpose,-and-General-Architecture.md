# Purpose of Project

I have been a systems administrator for a few years now, and on my team, one of the hardest parts of our jobs is change management. Since we deal with a whole number of OS and software configurations, there are a lot of possible deltas. Our team decided to use tools like Ansible to manage our infrastructure. 

Ansible is great for configuration automation, but the responsibility is still on the end user not to make "hand pokes" or out of cycle changes without approvals. This causes a "it works on my machine" mentality. 

Normally, this could be solved by the shift to using Kubernetes manifests to manage infrastructure. However, this does require containerization. Even if you are containerize your workflows, if you have a compliance benchmark for your EKS cluster and use self-managed workers, this could still be useful to you. 

For this project, I wanted to see if I could deploy my own example software, and deploy the infrastructure in a configuration managed way. This means that every single action has a git commit somewhere, as opposed to how my team operates currently. See the Overview and other pages to learn about how I went about accomplishing this. 

# General Architecture

In order to accomplish my goal mentioned above, I decided that doing it all in one repo would be a little messy and complicated. I therefore created one repo per component for a total of 4 repos. 

1. Infrastructure Repo - Houses the CDK Stack for the actual infrastructure (Think VPC, ASGs, ELB, etc.). To see this repo, go [here](https://github.com/TekPossible-Systems/tekpossible-ha-infrastructure)
2. AMI Repo - Houses shell scripts and ansible plays/roles to configure the image for the deployed infrastructure. To see this repo, go [here](https://github.com/TekPossible-Systems/tekpossible-ha-ami)
3. Software Repo - Contains my custom software as well as the install deploy, and eventually build scripts for it. To see this repo, go [here](https://github.com/TekPossible-Systems/tekpossible-ha-software)
4. DevOps Repo - Houses the CI/CD Pipelines and Repos (on the AWS side of the house) required to automatically deploy the above components. Think of this repo as the connector for the other 3 repos. The repo you are currently viewing is the DevOps repo.

Note: If you look at my code, you might see references to STRATAGEM/GEM or HaPPY. These were both separate private  projects, until ~6 months ago I decided to merge them into one combined project. For the most part, I kept the names. HaPPY is my custom software that I plan to deploy, and STRATAGEM is the infrastructure configuration that I will deploy to/with.

## Technical Configuration Details

Both the DevOps repo, and the Infrastructure repo have some important non CDK native configuration files that I made to help manage config changes in automated pipelines. If you look at those repos, you will see a config folder. Underneath that, you will see a config.json file. 

The config.json file is where most of my non CDK specific configuration changes will go. For example, Let's say I want to the email that my SNS notifications go to for a specific repo/ci pipeline. You can do that in my config.json file instead of having to modify the CDK code in lib/

This becomes especially useful in those automated pipelines I mentioned. One of my pipelines needs to commit a custom AMI ID to the new repo. Instead of changing it in multiple locations, I can write something to change it in one location, the config.json file. 
The parameters that are in each CDK repo's config,json will be discussed in detail on each repo's specific Wiki entry.  


 