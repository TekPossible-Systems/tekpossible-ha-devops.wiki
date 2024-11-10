# Software Repository Architecture
## Software Architecture and Design
At the moment, I have not designed any real software for this platform. My plan is to use the ports I opened for the following purposes:

Server Alpha:
* 22/tcp -> SSH
* 80/tcp -> HTTP to HTTPS upgrade
* 443/tcp -> HTTPS for controlling the cluster
* 8000/tcp -> Server Alpha External Queue Access 1
* 8001/tcp -> Server Alpha External Queue Access 2
* 8002/tcp -> Server Bravo External Queue Access 1
* 8003/tcp -> Server Bravo External Queue Access 2
* 9090/tcp -> Redhat Cockpit access for remote server management
* 10001/tcp -> Server Alpha Internal Status
* 10002/tcp -> Server Alpha Internal Queue

Server Bravo:
* 22/tcp -> SSH
* 80/tcp -> HTTP to HTTPS upgrade
* 443/tcp -> HTTPS for controlling the cluster
* 8000/tcp -> Server Alpha External Queue Access 1
* 8001/tcp -> Server Alpha External Queue Access 2
* 8002/tcp -> Server Bravo External Queue Access 1
* 8003/tcp -> Server Bravo External Queue Access 2
* 9090/tcp -> Redhat Cockpit access for remote server management
* 10003/tcp -> Server Bravo Internal Status
* 10004/tcp -> Server Bravo Internal Queue

My plan is to write a GUI to handle the status messages published on 8000-8003 as well as turn on/off the servers using 443. I have not done that yet, and have instead just opened the ports for my load balancer.

## Software Tooling and CI/CD Design
![Software Pipeline Design](./img/Software-ci-cd-pipeline.png)

Though the code for the CI/CD pipeline is in the devops repo, I wanted to discuss the pipeline here, where I can also go into detail about the tools that the software uses in conjunction with the pipeline. Below is the function that creates the software workflow:

```
function create_software_workflow(scope: Construct, region_name: string, config: any){
  // Step 1 - Create IAM Roles needed for the Bucket and Pipeline - The CodeBuild Container will need access to codecommit as well
  const software_codepipeline_iam_role = new iam.Role(scope, config.stack_name + '-SW-CodePipelineRole', {
    assumedBy: new iam.CompositePrincipal(
      new iam.ServicePrincipal("ec2.amazonaws.com"),
      new iam.ServicePrincipal("codebuild.amazonaws.com"),
      new iam.ServicePrincipal("codedeploy.amazonaws.com"), 
      new iam.ServicePrincipal("codecommit.amazonaws.com"),
      new iam.ServicePrincipal("cloudformation.amazonaws.com"),
      new iam.ServicePrincipal("sns.amazonaws.com"),
      new iam.ServicePrincipal("codepipeline.amazonaws.com"),
      new iam.ServicePrincipal("s3.amazonaws.com"),
      new iam.ServicePrincipal("ssm.amazonaws.com"),
    ),
    roleName: config.stack_name + '-SW-CodePipelineRole'

  });
  
  software_codepipeline_iam_role.addManagedPolicy(iam.ManagedPolicy.fromManagedPolicyArn(scope, config.stack_name + "-SW-CodePipelineMP1", "arn:aws:iam::aws:policy/service-role/AWSCodeStarServiceRole"));
  software_codepipeline_iam_role.addManagedPolicy(iam.ManagedPolicy.fromManagedPolicyArn(scope, config.stack_name + "-SW-CodePipelineMP2", "arn:aws:iam::aws:policy/AmazonS3FullAccess"));
  software_codepipeline_iam_role.addManagedPolicy(iam.ManagedPolicy.fromManagedPolicyArn(scope, config.stack_name + "-SW-CodePipelineMP3", "arn:aws:iam::aws:policy/AWSCodeCommitFullAccess"));
  software_codepipeline_iam_role.addManagedPolicy(iam.ManagedPolicy.fromManagedPolicyArn(scope, config.stack_name + "-SW-CodePipelineMP4", "arn:aws:iam::aws:policy/AmazonSSMFullAccess"));

  // Step 2 - Create codepipeline structures and the pipelines
  var software_pipelines = [] 

  var sns_email = "";
  config.repos.forEach(function(repo: any){
    if(repo.type == "software") {
      sns_email = repo.email_poc;
    }
  });

  const software_codepipeline_sns_topic = new sns.Topic(scope, config.stack_name + '-software-codepipeline-sns-topic', {
    topicName: config.stack_name + '-software-codepipeline-sns-topic',
    displayName: config.stack_name + "Software Codepipeline SNS Approval"
  });

  const software_codepipeline_sns_subscription = new sns.Subscription(scope, config.stack_name + "-software-codepipeline-sns-sub", {
    topic: software_codepipeline_sns_topic,
    protocol: sns.SubscriptionProtocol.EMAIL,
    endpoint: sns_email
  });

  config.infrastructure_site_branches.forEach(function(branch: string) {

    const codepipeline_s3_bucket =  new s3.Bucket(scope, config.stack_name + "-sw-pipeline-storage-" + branch, {
      versioned: true, 
      bucketName: config.stack_name.toLowerCase( ) + "-sw-pipeline-storage-" + branch,
      removalPolicy: cdk.RemovalPolicy.DESTROY,
      autoDeleteObjects: true
    });
  
    const software_codepipeline = new codepipeline.Pipeline(scope, config.stack_name + "-SW-Pipeline-" + branch, {
      pipelineName: config.stack_base_name + "-SW-Pipeline-" + branch,
      artifactBucket: codepipeline_s3_bucket,
      restartExecutionOnUpdate: false,
      role: software_codepipeline_iam_role
    });

    software_pipelines.push(software_codepipeline);

    const software_pipeline_artifact_src = new codepipeline.Artifact(config.stack_name + "-SW-PipelineArtifactSource-" + branch);
    const software_pipeline_artifact_out = new codepipeline.Artifact(config.stack_name + "-SW-PipelineArtifactOutput-" + branch);

    // Triggers on codecommit commit to the branch specified in the loop 
    const software_pipeline_src_action = new codepipeline_actions.CodeCommitSourceAction({
      repository: __software_repo,
      actionName: "SourceAction",
      output: software_pipeline_artifact_src,
      branch: branch,
      codeBuildCloneOutput: true
    });
  
    const infra_pipeline_src = software_codepipeline.addStage({
      stageName: "Source",
      actions: [software_pipeline_src_action]
    });

    const infra_pipeline_approval_action = new codepipeline_actions.ManualApprovalAction({
      actionName: "DeployApproval",
      notificationTopic: software_codepipeline_sns_topic
    });
  
    const infra_pipeline_approval_stage = software_codepipeline.addStage({
      stageName: "DeployApproval",
      actions: [infra_pipeline_approval_action]
    });

    const software_pipeline_codebuild_pre = new codepipeline_actions.CodeBuildAction({ // Codebuild will build the software code, make it into a tar, and then commit the git tag/tar file the image repo
      input: software_pipeline_artifact_src,
      actionName: "CodeBuild",
      project: new codebuild.PipelineProject(scope, config.stack_name + "-codebuild-sw-pre-" + branch, {
        environment: {
          buildImage: codebuild.LinuxBuildImage.AMAZON_LINUX_2_5,
          computeType: codebuild.ComputeType.SMALL,
          
        },
        role: software_codepipeline_iam_role
      }),
      outputs: [software_pipeline_artifact_out]
    });

    const software_pipeline_codebuild_pre_stage = software_codepipeline.addStage({
      stageName: "Build",
      actions: [software_pipeline_codebuild_pre]
    });

  });
 
}
```

The first thing that this function does is create an IAM role for codepipeline and codebuild to use when it creates its infrastructure. It uses the Codestar service role, and has full access to S3, codecommit and SSM. This is because the pipeline will need access to SSM parameters, it will pull, commit and push to a codecommit repo, and it will copy a TAR file to an s3 bucket. 

The next thing my CDK code does is create a list to hold all of the codepipelines that I create for software. This is because I create a separate codepipeline for each branch. I did it this way because in my architecture, each branch specified in config.json (devops repo) represents a different cloud infrastructure that was deployed and probably requires different approvals. See the picture of the created codepipelines below:

![CODEPIPELINE SOFTWARE LISTING](./img/software-codepipelines-list.png)

Next, we grab the email listed for the repo as the point of contact. This is because we create a SNS Topic for the software repo and Subscription for that email right below. At the moment, every branch on the software repo has the same poc email. I might change that down the road. 

Now its time to get loopy. I don't like duplicating code, especially when that code is the same except for the name of the objects I would create. That is why I loop over the `infrastructure_site_branches` structure. I create a unique pipeline for each branch. 
The following is done for each software pipeline:
* Create a s3 bucket for the pipeline. This is not the bucket that will hold the end results (TAR file with built code), but instead holds the source and outputs of the pipeline besides the TAR fie.
* Create a codecommit source hook for the pipeline. This will look at whatever branch is selected in the loop as its source branch. 
* Create a deploy approval step. This will wait for manual intervention (like a change management board for approval) to either approve or deny the continuation of the pipeline. If approved, the pipeline continues on. 
* The codebuild stage. This stage builds and deploys the code as the end product: the TAR file in the destination S3 bucket. There will be more information about this in the buildspec section.

At this point, the TAR file is deployed, and the CI/CD pipeline is completed. The buildspec contents then use git to trigger the next pipeline in the chain, the AMI pipeline.
Below is a picture of a deployed code pipeline: 

![CODEPIPELINE SOFTWARE STAGES](./img/codepipeline-software.png)

## BUILDSPEC Design
Here is my buildspec file:
```
version: 0.2
phases:
  install:
    commands:
      - yum install -y git python3-pip
      - pip3 install git-remote-codecommit
      - echo "Bundling up the software"
      - tar -cvf tekpossible-ha.tar ./*
      - export CDK_STACK_BASE_NAME_LOWER="tekpossible-stratagem"
      - export CI_CD_USERNAME="CI/CD TekPossible GEM"
      - export CI_CD_EMAIL="ci-cd@tekpossible.com"
      - export CURRENT_BRANCH=$(git branch --show-current)
      - export SOFTWARE_COMMIT_SHORT=$(git log | git rev-parse --short=12 HEAD)
      - export SOFTWARE_HASH=$(sha256sum ./tekpossible-ha.tar)
      - export BUCKET_NAME=$(aws ssm get-parameter --name $CDK_STACK_BASE_NAME_LOWER-s3-bucket --query 'Parameter.Value' | sed 's/"//g')
      - export IMAGE_REPO_URL=$(aws ssm get-parameter --name $CDK_STACK_BASE_NAME_LOWER-image-repo --query 'Parameter.Value' | sed 's/"//g')
      - aws s3 cp ./tekpossible-ha.tar s3://$BUCKET_NAME/tekpossible-ha-$SOFTWARE_COMMIT_SHORT.tar
      - cd /tmp
      - git config --global credential.helper '!aws codecommit credential-helper $@'
      - git config --global credential.UseHttpPath true
      - git clone $IMAGE_REPO_URL
      - cd /tmp/*ami*
      - git checkout $CURRENT_BRANCH                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   
      - python3 ./ansible_set.py software_s3_bucket s3://$BUCKET_NAME/tekpossible-ha-$SOFTWARE_COMMIT_SHORT.tar
      - python3 ./ansible_set.py software_tar_hash $SOFTWARE_HASH
      - git config --global user.email "$CI_CD_EMAIL"
      - git config --global user.name "$CI_CD_USERNAME"
      - git commit -am "Automated CI/CD Commit from Software Repo. Added updated software TAR file location and hash to the AMI repo"
      - git push
```

The first thing I do is prep work such as installing dependencies. I need python3-pip and some codecommit GRC dependencies in order for my buildspec to work. Next, I TAR up the code and take a hash of the TAR file. When I have code that is built, I will build the code prior to TARing it up. I then export some variables. `CDK_STACK_BASE_NAME_LOWER` is the base name of the stack. For my environment, that would be "tekpossible-stratagem", but it can/will be set differently if you deploy my code. The `CI_CD_USERNAME` and `CI_CD_EMAIL` are used to set the committer information for the AMI repo that we will push to. `SOFTWARE_COMMIT_SHORT` and `SOFTWARE_HASH` are the current software commit hash and the current TAR file hash. These will be used to commit a unique location of the TAR to the AMI repo, and check the integrity of that TAR file. Finally, I grab some variables from SSM Parameter Store. `BUCKET_NAME` stores the URL for the s3 bucket where we will store the TAR file. The `IMAGE_REPO_URL` stores the GRC codecommit url where we will pull/push from for the AMI repo.

The reason I decided to use codecommit GRC is because I can authenticate to it with instance profiles, which really saves me some time of generating a SSH key and requiring that SSH key be assigned to an IAM user prior to deploying my code. I wanted to minimize external steps to just making an admin user, and codecommit GRC helped me do that. 

At this point, we start to kick off the next pipeline, the AMI pipeline, by copying the TAR file to the s3 bucket in `BUCKET_NAME`, and clone down the AMI repo. I commit the TAR file location and its hash to my ansible inventory, so that the ansible automation I wrote in the ami repo can stage the software correctly. This is done using the ansible_set.py program in the ami repo. An important thing to note, is that I make sure to commit the TAR file location and the hash to the same branch as the software branch was pushed to. This means that if I am on the main branch on software, the commit will be to the main branch on the ami repo. This is because every branch represents an unique environment and infrastructure deployment.

## Software Staging and Install Programs
In addition to the CI/CD pipeline, there are 2 tools that are used to either stage the software on the AMI image or install the software when the AMI is deployed as an EC2 instance (ran via the instance's `UserData` field).

The staging.sh script (see the software repo) does the following things:
* Creates the /opt/staging directory on the local disk. This is so that I can store the software in the AMI image
* Installs dependencies: python3-pip httpd and mod_ssl as rpms, and flask and pandas as wheel packages. 
* Creates the tekpossible-ha.service that runs the python3 software I wrote.
* Creates a /etc/tekpossible-ha-release file that includes the version of the software that was staged.
* copies the software into the staging folder.

The install.sh script builds off of the staging.sh script, but installs the software completely on the system. Here are the steps it takes:
* Grabs the latest software version from /etc/tekpossible-ha-release
* Creates the /software/tekp-ha and /opt/tekp-ha directories
* Copies all of the software in /opt/staging that was deployed by staging.sh into the /software/tekp-ha directory
* Unlinks and relinks /opt/tekp-ha/current to point to the current software version under /software/tekp-ha
* Prints out the current link to show the currently running software version
* Restarts the tekpossible-ha.service and enables it for automatic start.

Note: The reason that /software/tekp-ha is used as the location for install is because /software is an EFS share that is mounted on all of the servers. I wanted a way that I could easily save off previous versions of software, and switch between them, and EFS seemed like the easiest way to do that live. For production software rollbacks, a git revert on the correct branch (and therefore use of the CI/CD pipelines) would be the longer term way to do that. 