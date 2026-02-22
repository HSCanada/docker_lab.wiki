Welcome to the docker_lab wiki!

https://eu.onetimesecret.com/secret/22bwg10ph15t9f35krvi1jsf7e11upi

Setup lab
* network
* 172.16.44.17 -> br.hsa.ca

docker image store
 docker login  forgejo.dev.tcrow.io
 docker tag hello-world:latest forgejo.dev.tcrow.io/trevor/myhello
 docker push forgejo.dev.tcrow.io/trevor/myhello
 docker pull forgejo.dev.tcrow.io/trevor/myhello


docker [migrate](https://oneuptime.com/blog/post/2026-02-08-how-to-migrate-docker-containers-from-one-server-to-another/view)
fix wiki logo
 $wgLogos = [
         '1x' => "$wgResourceBasePath/images/5/5e/Analytical_ICON-02-wiki2.png",
         'icon' => "$wgResourceBasePath/images/5/5e/Analytical_ICON-02-wiki2.png"
 ];

