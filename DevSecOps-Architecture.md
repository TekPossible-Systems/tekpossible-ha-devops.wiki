
# DevSecOps Architecture
## General Overview
The DevOps repo is where I create all of the resources needed to interlink my three repos (software, ami, infrastructure).

One of the most important things that the CDK does in my DevOps repo is this: it creates codecommit repos for the 3 repos I just mentioned. The reason for using codecommit is because it plays very nicely with both IAM Identity Center as well as EC2 Instance Profiles. Both play a critical role in my infrastructure and specifically the DevOps architecture I made.

Codepipeline and Codebuild are used to deploy all of the resources I need to either build the software, make an ami, or deploy my finalized infrastructure. 

The pipeline structure is simple and works a lots like falling dominoes: each pipeline finishes and creates an artifact so sort. The creation of that artifact then triggers the next pipeline. 
Here is a picture describing the overall architecture of what the devops repo creates, and how the pipelines interlink:

![DEVOPS WORKFLOW DIAGRAM](./img/DevOps-Workflow.png)
## Implementation Overview
### config.json specifications 
```
{
    "stack_base_name": "TekPossible-Stratagem",
    "stack_name": "TekPossible-Stratagem-DevOps",
    "region": "us-east-2",
    "infrastructure_site_branches": [
        "main",
        "qa",
        "production"
    ],
    "repos": [
       {
            "name": "tekpossible-gem-ami",
            "desc": "TekPossible STRATAGEM Image Repository",
            "type": "ami",
            "email_poc": "image-cm@tekpossible.com"
        },
        {
            "name": "tekpossible-gem-software",
            "desc": "TekPossible STRATAGEM Software Repository",
            "type": "software",
            "email_poc": "software-gem@tekpossible.com"
        },
        {
            "name": "tekpossible-gem-infrastructure",
            "desc": "TekPossible STRATAGEM Infrastructure Repository",
            "type": "infrastructure",
            "email_poc": "infrastructure-gem@tekpossible.com"
        },
        {
            "name": "tekpossible-gem-devops-infrastructure",
            "desc": "TekPossible STRATAGEM DevOps Infrastructure Repository",
            "type": "devops",
            "email_poc": "devops-gem@tekpossible.com"
        }
    ],
    "ami_source_image": "ami-078cbc4c2d057c244"
}
```
Above you is an example config.json file for the DevOps repo. There are many fields, and here is a list of each one and what it means to the DevOps CDK Stack:

* `stack_base_name` -> This is the CDK Stack base name. This field needs to be the across all of the CDK repo and their config.json in the tekpossible-ha project. This variable is the prefix that is the same across all of the CDK deployed stacks. The reason for this is so that I can guess the names of the deployed stacks, as well as create resources that might be created by one stack, but are not specific to just it.
 
* `stack_name` -> This is the name of your DevOps stack. It must include the `stack_base_name` and needs to be completely unique in your AWS account.

* `region` -> This is the region where you want to deploy the tekpossible ha project. At the moment, all of the components of tekpossible ha must be in the same region. That will hopefully change in the future, when I change my AMI automation.

* `infrastructure_site_branches` -> on the repos in the `repos` struct, these are the branches for which CI/CD pipelines are created. When I wrote this, I used main as my development environment, qa as my green (or test) environment, and production as my blue (or ops) environment. Only put branches in this list that you want to spin off a complete infrastructure from. Eventually, I hope to create user specific branches here too, but have not completed the development for that yet.

* `repos` -> A list of repos that you want to create in codecommit for the tekpossible-ha project. There are 4 types of repos that I created and the CDK automation I wrote depends on: 
     * 'software'  -> This is a software repo. This is for custom software that you want to build/deploy to your custom AMI
     * 'ami' -> This is the repo housing OS compliance and configuration information. Things such as bash and ansible should go here.
     * 'infrastructure' -> This is the repo housing the code to actually deploy EC2 instances and what is considered the real infrastructure that tekpossible ha deploys. It is a CDK repo that will include some bash scripts for instance startup.
     * 'devops' -> This is this repo. It mainly includes all of the pipeline code and miscellaneous components that hook it all together.
