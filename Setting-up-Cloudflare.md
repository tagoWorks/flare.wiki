# How to Install Docker on Ubuntu

> Cloudflare Tunneling is a service provided by Cloudflare that enables users to securely expose resources within their private networks to the public internet. Unlike traditional methods like port forwarding or reverse proxies, Cloudflare Tunneling establishes a secure connection between the user's network and Cloudflare's global network, effectively extending the reach of the user's services without directly exposing them to potential security risks. First you will need to install Docker on your Ubuntu/Linux server

## Update Index and Install Dependencies
1. Before installing Docker, ensure that your package index is up-to-date:
   ```shell
   sudo apt update
   ```
2. Install the necessary packages to allow apt to use a repository over HTTPS:
   ```shell
   sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
   ```
## Download and Install Docker
1. Add Docker's official GPG key:
   ```shell
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   ```
2. Add the Docker repository to your APT sources:
   ```shell
   sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
   ```
3. Update the index, and install Docker CE
   ```shell
   sudo apt update
   sudo apt install -y docker-ce
   ```

# **Setting Up Cloudflare Tunneling for AKoDFlare**

## Prepare Domain & Server
1. Using AKoDFlare currently **requires you to have an active domain name** from a registrar like [SquareUp](https://squareup.com/us/en/online-store/domains), or [Namecheap](https://namecheap.com). If you have not done this yet, read [this page](https://github.com/tagoWorks/akod-flare/wiki/Getting-a-Domain)
2. Have your Ubuntu/Linux server online and ready to install Cloudflare Tunnel.

## Set up Domain Name and Cloudflare Account
1. Create a free account on [Cloudflare](https://cloudflare.com) and add your domain, Cloudflare will guide you through this process.
2. Wait for DNS propagation (Can take up to 24 hours sometimes)

## Create Cloudflare Tunnel
1. Navigate to the Cloudflare dashboard and access the Zero Trust section.
2. Select "Networks" and then "Tunnels", then complete the setup process.
3. Name your team and choose the free plan.
4. Proceed through the setup steps, including validating your email address and configuring payment information (the plan is free, payment is for verification).
5. Create your first tunnel, then select the Docker installation
6. Copy the provided code and execute it on your Ubuntu/Linux server. (add a -d after run for it to run in the background)

# Route Service through the Tunnel
1. After the tunnel is set up, navigate to the tunnel, and configure it
2. Specify the subdomain, service type (usually HTTP), and server IP address of the WebDAV Ubuntu/Linux server. If you do not know your server IP address, open the terminal and run the following command:
   ```shell
   ip a
   ```