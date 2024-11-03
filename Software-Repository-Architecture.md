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

Though the code for the CI/CD pipeline is in the devops repo, I wanted to discuss the pipeline here, where I can also go into detail about the tools that the software uses in conjunction with the pipeline. 

```
Software workflow code here
```