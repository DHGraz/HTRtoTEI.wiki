## Prerequisites

1. Admin rights on PC
2. WSL
3. GIT/Ubuntu
4. Docker Desktop

## System Requirements:

* 16 GB RAM
* at least 8 cores CPU 
***

## How to install Prerequisites: 

### **1 To install WSL and Docker Desktop, you have to be the admin of the PC.**

***

### **2. Install WSL**

Open the Start Menu and type "Terminal"
Open "Terminal" App

Type "wsl" in the terminal - if not already on your PC, you will get a prompt, that by pressing any key, wsl will be downloaded

After installation, type `wsl --set-default-version 2`
and then `wsl --update`

Check if wsl is installed: 

type: `wsl --version`

You should get a list, with version information, e.g. <br/>

`WSL-Version: 2.4.13.0` <br/>
`Kernelversion: 5.15.167.4-1` <br/>
`WSLg-Version: 1.0.65` <br/>
`MSRDC-Version: 1.2.5716` <br/>
`Direct3D-Version: 1.611.1-81528511` <br/>
`DXCore-Version: 10.0.26100.1-240331-1435.ge-release` <br/>
`Windows-Version: 10.0.22631.5189` <br/>

***

### **3 Get GIT/Ubuntu**

in the Terminal type:

`wsl --install`  --> the latest version of Ubuntu is getting installed

`Choose a username:` <br/>
`Choose a password` (can be an easy one - attention in Ubuntu password insertion is not shown --- no dots, no signs, no nothing - just type your pwd and press enter) 


### Optional: use Ubuntu as default terminal

- Click on the downward arrow button next to the Terminal-tile and select "Settings"
- Choose Ubuntu as standard Profil (very first choice in the list)
- Save the changes
- Close and reopen terminal 

***

### 4. Install Docker Desktop

- Visit https://docs.docker.com/desktop/release-notes/ and download the latest docker desktop release
- install Docker desktop (no sign in required, just skip the field)
- Open Docker Desktop
- in "Settings" > "Resources" > "WSL integration" enable Ubuntu
- Apply and restart 

- check if you are in the docker user group
1. Run Computer Management as an administrator.
2. Navigate to Local Users and Groups > Groups > docker-users.
3. Right-click to add the user to the group.
4. Sign out and sign back in for the changes to take effect.

***

## Get eScriptorium

1. In Ubuntu Terminal type `git clone https://gitlab.com/scripta/escriptorium.git`
2. type `cd escriptorium && cp variables.env_example variables.env`
3. Start docker desktop, if it is down 
4. type `docker compose pull`
5. type `docker compose up -d`  

You should be able to reach the server now via localhost:8080 in your browser; if not, see [here](https://github.com/DHGraz/HTRtoTEI/wiki/eScriptorium-Docker-install-on-Windows#nginx-bugfix-for-docker-desktop-windows).

the credentials for escriptiorium are <br/>
User: Admin <br/>
Password: Admin

Stopp escriptorium: 
Open Docker Desktop 
Navigate to containers
Select all containers
click on stopp button 



## Nginx Bugfix for Docker Desktop windows: 
1. STEP:
- Get the [new] conf.d folder [here](https://github.com/DHGraz/HTRtoTEI/tree/main/Bugfix-Dockerinstall)
- While escriptorium is running/paused > Open Docker Desktop > Navigate to Nginx container > Select files > In the "etc Folder" navigate to nginx folder > right click on conf.d folder and delete > Right click on nginx folder > click on import > select downloaded conf.d folder .. this folder should now hold a nginx.conf file 

2. STEP: 
Change the docker-compose yaml file with this one [here](https://github.com/DHGraz/HTRtoTEI/tree/main/Bugfix-Dockerinstall)
 
Try `docker compose restart`; 
