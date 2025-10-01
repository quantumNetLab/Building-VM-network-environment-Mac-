This document records the process of setting up an Ubuntu 24.04 LTS virtual machine(VM) on Mac for networking and cybersecurity experiments.    


##Purpose##  

Prepare a reproducible environment for TCP/IP analysis, Scapy packet manipulation, Mininet topology experiments, and TLS/cryptography analysis.



## 1. Multipass Installation (MacOS)  

Install Multipass using Homebrew:

```bash
brew install --cask multipass
```

## 2. Creating Ubuntu 24.04 VM  

Create a new VM with assigned resources  

```bash
multipass launch 24.04 --name cyberlab --cpus 4 --mem 8G --disk 40G
```
VM name : cyberlab  
CPU : 4 cores  
RAM : 8GB  
Disk: 40GB  


## 3. Accessing the VM shell  

```bash
multipass shell cyberlab
```
Promt inside VM: ubuntu@cyberlab:~$       
!!All following commands should be excuted inside VM!!  


##4. Installing Essential Tools  

```bash
sudo apt update && sudo apt upgrade -y

# Development tools
sudo apt install -y build-essential git curl wget net-tools htop

# Networking and packet analysis tools
sudo apt install -y wireshark tcpdump traceroute nmap

# Python & packet manipulation libraries
sudo apt install -y python3 python3-pip
pip3 install scapy

# Mininet for network topology experiments
sudo apt install -y mininet

# Cryptography tools
sudo apt install -y openssl gpg
```

These packages cover development, network analysis, packet manipulation, network simulations, and cryptography experiments.





### Note  

-On M1 Pro(ARM64), some x86-specific packages may fail to install. Use Python pip or source builds when necessary.  
-Ubuntu 22.04 LTS version would be suitable for experiment and study, but its support period is limited. Therefore, Ubuntu 24.04 LTS has been adopted.  
