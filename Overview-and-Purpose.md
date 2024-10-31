# Purpose of Project

I have been a systems administrator for a few years now, and on my team, one of the hardest parts of our jobs is change management. Since we deal with a whole number of OS and software configurations, there are a lot of possible deltas. Our team decided to use tools like Ansible to manage our infrastructure. 

Ansible is great for configuration automation, but the responsibility is still on the end user not to make "hand pokes" or out of cycle changes without approvals. This causes a "it works on my machine" mentality. 

Normally, this could be solved by the shift to using Kubernetes manifests to manage infrastructure. However, this does require containerization. Even if you are containerize your workflows, if you have a compliance benchmark for your EKS cluster and use self-managed workers, this could still be useful to you.

For this project, I wanted to see if I could deploy my own example software, and deploy the infrastructure in a configuration managed way. This means that every single action has a git commit somewhere, as opposed to how my team operates currently. See the Overview and other pages to learn about how I went about accomplishing this.