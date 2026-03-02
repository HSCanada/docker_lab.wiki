Welcome to the docker_lab wiki!

# Setup Hardware

wget iso -> HERE

## Create VM
- 🏠  Hostname: docker-lab-qa
- 🚀  Creating a Debian 13.3 VM using the above advanced settings
- 🧠  CPU Cores: 2
- 🛠️  RAM Size: 2048
- 💾  Disk Size: 32G
- ✔️  Using local-lvm for Storage Location.
## setup networking
- DHCP, assign static ip, assume IP = `192.168.88.40`
- DNS Resolver, setup split dns, assume IP -> Domain = `lab-qa.tcrow.io`
- DNS Hosts:  `dockhand, forgejo, vw, it-tools, web-ui` 
- test above with ping / dig

## configure VM
1. setup [ssh](https://www.rosehosting.com/blog/how-to-enable-ssh-on-debian-13/)
    - do not allow root access
    - reboot
2. config users
    - assign root `passwd`
    - add [user](https://www.cyberciti.biz/faq/add-new-user-account-with-admin-access-on-linux/) accounts, assume `trevor`
3. fix locale
~~~
sudo apt install locales
sudo vi /etc/locale.gen
sudo locale-gen en_US.UTF-8
~~~

# Setup Apps
## install docker
1. ssh in as trevor
2. install [docker](https://docs.docker.com/engine/install/debian/#install-using-the-repository)
    - user specific version, assume `VERSION_STRING=5:29.2.1-1~debian.13~trixie`
    - setup non-root

## pull docker_lab repo
1. setup srv folder permission
~~~
cd /
sudo chmod 775 /srv/
sudo chown -R root:docker /srv/
~~~
2. setup ssh key, with passphrase `ssh-keygen -t ed25519 -C "trevor@lab-qa.tcrow.io"`
    - copy key to github `cat ~/.ssh/id_ed25519.pub`
3. pull repo
~~~
cd /srv
git clone git@github.com:HSCanada/docker_lab.git
~~~

## setup docker_lab
~~~
create network `source /srv/docker_lab/init_network.sh`
sudo apt install dnsutils wget curl
~~~


### stand up nginx proxy manager
1. pull image
```
cd /srv/docker_lab/stacks/nginx-proxy-mananager
docker compose pull
docker compose up -d 
curl localhost:81
curl lab-qa.tcrow.io:81
```
2. configure npm
- go to [admin](http://lab-qa.tcrow.io:81/)
- setup with user / email / pwd
3. setup wildcard cert
- Domain = `lab-qa.tcrow.io`


setup cert for [porkbun](https://github.com/acmesh-official/acme.sh/wiki/dnsapi2#dns_porkbun)
>Your cert is in:                /home/trevor/.acme.sh/lab-qa.tcrow.io_ecc/lab-qa.tcrow.io.cer
>Your cert key is in:            /home/trevor/.acme.sh/lab-qa.tcrow.io_ecc/lab-qa.tcrow.io.key
>The intermediate CA cert is in: /home/trevor/.acme.sh/lab-qa.tcrow.io_ecc/ca.cer
>
3. add Proxy Hosts

| Source | Destination | Config  |
| :--- | :--- | :--- |
| http://dockhand.lab-qa.tcrow.io | http://192.168.88.40:3000  | SSL, websocket=yes |
| http://forgejo.lab-qa.tcrow.io | http://192.168.88.40:3001  | SSL |
| http://vw.lab-qa.tcrow.io | http://192.168.88.40:11001 | SSL |


### vaultwarden

1. add new admin 
2. install browser app
    - config with URL to vw
3. add *brs* collection
4. setup / add admin npm login

### dockhand
1. add user:   trevor, etc (use vw to save pwd) 
2. configure settings
    - authentication=on
    - timezone=on
3. add Production environment
    - enable scanning, both
    - install Grype, Trivy 
4. adopt stacks


### forgejo
1. admin user trevor / trevor_crowley@hotmail.com / pwd from vw
    - update http -> https `/data/gitea/conf/app.ini`
2. add brs organization
3. setup github pull mirrors
    - [brs](https://github.com/HSCanada/BRS.git)
    - [BRPoSh](https://github.com/HSCanada/BRPoSh.git)
    - [br_ssas](https://github.com/HSCanada/br_ssas.git)
    - [docker_lab](https://github.com/HSCanada/docker_lab.git)
    - [br_docker](https://github.com/HSCanada/br_docker.git)
4. test clone https, git
    1. make new repo test_me
    2. clone iti
    3. edit, push
5. test docker registry
 docker tag hello-world:latest forgejo.lab-qa.tcrow.io/trevor/myhello
 docker push forgejo.lab-qa.tcrow.io/trevor/myhello
 docker pull forgejo.lab-qa.tcrow.io/trevor/myhello


- zetup public dnssd
docker image store


docker [migrate](https://oneuptime.com/blog/post/2026-02-08-how-to-migrate-docker-containers-from-one-server-to-another/view)
fix wiki logo
 $wgLogos = [
         '1x' => "$wgResourceBasePath/images/5/5e/Analytical_ICON-02-wiki2.png",
         'icon' => "$wgResourceBasePath/images/5/5e/Analytical_ICON-02-wiki2.png"
 ];

![alt text](test.excalidraw.svg)