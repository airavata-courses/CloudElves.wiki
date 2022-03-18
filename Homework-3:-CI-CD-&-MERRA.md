# CI/CD setup for existing project

# Addition of MERRA data pane


## Deploying Kubernetes on XSEDE Jetstream 👍 
- https://www.xsede.org/documents/10165/2374841/kubernetes.pdf/3e1f0d0e-9bb4-422b-a0de-d72770931d28


---

## Installing Jenkins on XSEDE Jetstream Ubuntu 20.04 👍 (Amol Sangar)
### HOW TO INSTALL
- https://linuxize.com/post/how-to-install-jenkins-on-ubuntu-20-04/

```
sudo apt update
sudo apt install openjdk-11-jdk
```

```
wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
```
```
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
```
```
sudo apt update
sudo apt install jenkins
```

- Check Jenkins status
```
systemctl status jenkins
```
- Open port
```
sudo ufw allow 8080
```

- The user jenkins needs to be added to the group docker to successfully run docker commands:
```
sudo usermod -a -G docker jenkins
```

- Check if user is added to the group
```
grep docker /etc/group
```

- Restart Jenkins
```
sudo systemctl restart jenkins 
```

---

#### Dependent software (To execute shell commands)
- **NodeJS 14 or above:**
- https://computingforgeeks.com/install-node-js-14-on-ubuntu-debian-linux/

```
sudo apt update
curl -sL https://deb.nodesource.com/setup_14.x | sudo bash -
cat /etc/apt/sources.list.d/nodesource.list
sudo apt -y install nodejs
node  -v
```

- **NPM:** ```sudo apt install npm```

- **Python:** already present on jetstream

---

### OPTIONS TO CONNECT TO KUBERNETES THROUGH JENKINS
1. Use Jenkins Kubernetes
2. Use Ansible playbook
3. Use Helm charts
4. Handle shell scripts manually

2,3,4 requires ssh ing into the K8s master 

### References -
- https://faun.pub/ci-cd-pipeline-using-jenkins-to-deploy-on-kubernetes-cf2fd5e185b8
- https://www.magalix.com/blog/create-a-ci/cd-pipeline-with-kubernetes-and-jenkins
- https://www.jenkins.io/doc/book/pipeline/docker/