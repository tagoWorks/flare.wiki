# **Setting Up Cloudflare Tunneling for Home Network Exposure**

## Prepare Domain & Server
1. Using AKoDFlare currently **requires you to have an active domain name** from a registrar like Google Domains, or Namecheap
2. Have your Ubuntu server online and ready to install Cloudflare Tunnel.

## Set up Domain Name and Cloudflare Account
1. Create a free account on Cloudflare and add your domain, Cloudflare will guide you through this process.
2. Wait for DNS propagation (Can take up to 24 hours sometimes)

## Create Cloudflare Tunnel
1. Navigate to the Cloudflare dashboard and access the Zero Trust section.
2. Select "Networks" and then "Tunnels", then complete the setup process.
3. Name your team and choose the free plan.
4. Proceed through the setup steps, including validating your email address and configuring payment information (the plan is free, payment is for verification).
5. Create your first tunnel, then select the Docker installation
6. Copy the provided code and execute it on your Ubuntu server. (add a -d after run for it to run in the background)

# Route Service through the Tunnel
1. After the tunnel is set up, navigate to the tunnel, and configure it
2. Specify the domain, service type (usually HTTP), and internal IP address of the WebDAV Ubuntu server. (like 192.168.0.123:80)