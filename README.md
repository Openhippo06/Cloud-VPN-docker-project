# Cloud-VPN-docker-project

This is my process to complete lab 3 and setup wireguard on my phone and laptop from digitaloceans droplet



step 1:

Docker installation

sudo apt-get update && sudo apt-get upgrade -y

sudo apt-get install -y ca-certificates curl gnupg lsb-release



Step 2:

docker GPG key and repository


sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \

sudo tee /etc/apt/sources.list.d/docker.list > /dev/null



Step 3:

Installing docker engine


sudo apt-get update

sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin



Step 4:

Wireguard setup


mkdir ~/wireguard

cd ~/wireguard

nano docker-compose.yml



Step 5:

Start container

docker compose up -d

docker ps


Step 6:

view logs and qr codes for wireguard setup


docker logs wireguard



step 7:

transfer config file to laptop


Powershell

scp root@ip_addr:~/wireguard/config/peerX/peerX.conf
