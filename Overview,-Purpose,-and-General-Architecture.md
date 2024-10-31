# Purpose of Project

I have been a systems administrator for a few years now, and on my team, one of the hardest parts of our jobs is change management. Since we deal with a whole number of OS and software configurations, there are a lot of possible deltas. Our team decided to use tools like Ansible to manage our infrastructure. 

Ansible is great for configuration automation, but the responsibility is still on the end user not to make "hand pokes" or out of cycle changes without approvals. This causes a "it works on my machine" mentality. 

Normally, this could be solved by the shift to using Kubernetes manifests to manage infrastructure. However, this does require containerization. Even if you are containerize your workflows, if you have a compliance benchmark for your EKS cluster and use self-managed workers, this could still be useful to you. 

For this project, I wanted to see if I could deploy my own example software, and deploy the infrastructure in a configuration managed way. This means that every single action has a git commit somewhere, as opposed to how my team operates currently. See the Overview and other pages to learn about how I went about accomplishing this. 

# General Architecture Overview

In order to accomplish my goal mentioned above, I decided that doing it all in one repo would be a little messy and complicated. I therefore created one repo per component for a total of 4 repos. 

1. Infrastructure Repo - Houses the CDK Stack for the actual infrastructure (Think VPC, ASGs, ELB, etc.). To see this repo, go [here](https://github.com/TekPossible-Systems/tekpossible-ha-infrastructure)
2. AMI Repo - Houses shell scripts and ansible plays/roles to configure the image for the deployed infrastructure. To see this repo, go [here](https://github.com/TekPossible-Systems/tekpossible-ha-ami)
3. Software Repo - Contains my custom software as well as the install deploy, and eventually build scripts for it. To see this repo, go [here](https://github.com/TekPossible-Systems/tekpossible-ha-software)
4. DevOps Repo - Houses the CI/CD Pipelines and Repos (on the AWS side of the house) required to automatically deploy the above components. Think of this repo as the connector for the other 3 repos. The repo you are currently viewing is the DevOps repo.

If you look at my code, you might see references to STRATAGEM/GEM or HaPPY. These were both separate private repos and projects, until ~6 months ago I decided to merge them into one project. For the most part, I kept the names. HaPPY is my custom software that I plan to deploy, and STRATAGEM is the infrastructure configuration itself.
 