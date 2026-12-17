# Bare metal server

this is configuration and helper with instalation for small home server on
Intel NUC7JY Mini(Intel NUC7JY Mini ( Intel Celeron J4005 2.7 GHz , 8 GB DDR4 , 128 ГБ SSD, bluetooth 5.1 , WiFi-6)

## OS

It is uses Ubuntu server OS. 

It can be downloaded from https://ubuntu.com/download/server

## SSH access configuration 

### Install and enable OpenSSH Server

1. Update packages and install: 
~~~
sudo apt update && sudo apt install openssh-server -y 
~~~

2. Enable the service at boot and start the SSH daemon immediately.
~~~
sudo systemctl enable --now ssh 
~~~

3. Verify it is running and confirm the status displays active (running) or active (listening).
~~~
sudo systemctl status ssh
~~~

### Set up SSH key authentication on Client Personal machine

1. Generate a key pair on your client computer with pathphrase(first@name).
~~~
ssh-keygen -o -a 200 -t ed25519 -f "$env:USERPROFILE\.ssh\server_access_id_ed25519" -C "<email>" 
~~~

2. Copy your public key to server
got ssh directory and run(using Git bush) 
~~~
ssh-copy-id -i server_access_id_ed25519.pub ivan@192.168.0.100 
~~~

3. Use ssh client to access server for example MobaXterm

## Kube cluster

### Install and configure microk8s

1. Install microk8s
~~~ 
sudo snap install microk8s --classic
~~~

2. Add user into microk8s group to skip sudo for run commands
~~~
sudo usermod -a -G microk8s $USER
~~~
re-enter
~~~
su - $USER
~~~
3. Check the status while Kubernetes starts
~~~
microk8s status --wait-ready
~~~

3. Turn on/off the services
off ha-cluster it is needed only for multy nodes configuration
~~~
microk8s disable ha-cluster --force
~~~
on needed services
~~~
microk8s enable dns &&
microk8s enable registry && 
microk8s enable hostpath-storage && 
microk8s enable metallb:192.168.0.100-192.168.0.100 &&
microk8s enable metrics-server
~~~

4. Ensure standard kubeconfig exists
mkdir -p ~/.kube &&
microk8s config > ~/.kube/config &&
chmod 600 ~/.kube/config

### Install infrastructure with Helmfile

Helm pluggins required PowerShel7
to instal run
~~~
winget install --id Microsoft.PowerShell --source winget
~~~

For now I chose install Helmfile on windows
so firstly need to install Scoop https://scoop.sh/#/

run in powershell
~~~
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
~~~

then install helmfile
~~~
scoop install helmfile
~~~

reopen terminal and init Helmfile (install required packages if needed)
~~~
helmfile init
~~~

go to helmfile project directory helmfile\kube-infratructure aand run
~~~
helmfile diff
~~~
to check what will be changed

if everything is OK apply with the follwoing command 

~~~
helmfile apply
~~~

to destory service 
~~~
helmfile destroy
~~~































### Install Docker on Server

1. Install Docker Engine on Ubuntu
~~~
# Add Docker's official GPG key and repository
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://docker.com -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://docker.com \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine and CLI
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io

# Allow your user to run Docker without sudo
sudo usermod -aG docker "$USER"
newgrp docker
~~~

### Install Git on Server

1. Install Git
~~~
sudo apt update && sudo apt install -y git
~~~

2. Verify and set your identity
~~~
git --version &&
git config --global user.name "Build Server" &&
git config --global user.email "build.server@192.168.100"
~~~

3. Generate an SSH key on Server

~~~
ssh-keygen -t ed25519 -f ~/.ssh/github_id_ed25519 -C "build.server@192.168.100"
~~~

4. Add the key to ~/.ssh/config
Open (or create) the SSH config file:
~~~
nano ~/.ssh/config
~~~
Add the following block
~~~
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/github_id_ed25519
  IdentitiesOnly yes
~~~
Save and exit nano (press Ctrl + O, then Enter, then Ctrl + X)

Set strict permissions on the config file (SSH will ignore it if permissions are too open)
~~~
chmod 600 ~/.ssh/config
~~~

5. Copy your public key and configure it as deployment key on GitHub

~~~
cat ~/.ssh/github_id_ed25519.pub
~~~

### Clone configuration repo

1. Go to home user directory 
~~~
cd /home/ivan
~~~

2. Create repos directory
~~~
 mkdir repos
~~~

3. Clone configuration repo
~~~
git clone git@github.com:ivan-shalimov/bare-metal-server.git
~~~

### Install 

### Install Helmfile 
https://helmfile.readthedocs.io/en/latest/

1. Install standalone helm
~~~
sudo snap install helm --classic
~~~

1. Go to cloned repo and make script executable 
~~~
chmod +x ./scripts/installHelmfile.sh
~~~
2. run it to Download and install the Helmfile binary
~~~
sudo ./scripts/installHelmfile.sh
~~~




