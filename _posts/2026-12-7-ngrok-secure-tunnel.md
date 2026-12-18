---
layout: post
title: "Ngrok Tunnel"
author: pratyush
categories: [ Tutorial ]
image: assets/images/ngrok.png
description: "Expose Your Localhost to the Internet Using Ngrok Tunnels"
comments: true
---

Ngrok is a popular tool that allows developers to expose applications running on their local machines to the public internet through secure tunnels.

Normally, applications running on localhost are accessible only from the local machine or internal network. Ngrok solves this problem by providing a publicly accessible URL that forwards incoming traffic to a locally running application.

### How Ngrok Works
Ngrok establishes an outbound connection from your local machine to its cloud infrastructure. It then provides a public endpoint that securely forwards incoming requests to your local application.

The basic workflow is:
1. A developer starts an application on their local machine, for example, port 8080.
2. The Ngrok agent establishes a secure outbound tunnel.
3. Ngrok generates a publicly accessible URL.
4. External users access the public URL.
5. Ngrok forwards the requests through the tunnel to the local application.
6. The local application processes the request and returns the response.

![Ngrok Tunnel](/assets/images/ngrok-tunnel.png)

> No public IP address, router port forwarding or firewall inbound rule is required on the developer's machine.

### 1. Installing Ngrok in Macbook
```
brew install ngrok
```

### 2. Generate Authentication Token
1. Goto `https://login.ngrok.com/` and create an account.
2. Goto `https://dashboard.ngrok.com/authtokens` and create an Auth Token.
3. Goto `https://dashboard.ngrok.com/get-started/share-localhost` and follow the steps.
4. In the terminal add your token `ngrok config add-authtoken YOUR_AUTH_TOKEN`

### 3. Start the Ngrok Tunnel
```
ngrok http 8080 --url https://<your_endpoint>.ngrok-free.dev
```
![Ngrok App](/assets/images/ngrok-app.jpg)

### 4. Access the public URL
```
https://<your_endpoint>.ngrok-free.dev/
```

![Ngrok URL](/assets/images/ngrok-url.png)

### Ngrok Web Interface and Request Inspection
Ngrok provides a local web interface that allows developers to inspect HTTP requests passing through the tunnel.
```
http://127.0.0.1:4040
```

The inspection interface allows you to:
- View incoming HTTP requests.
- Inspect request headers and payloads.
- Examine server responses.
- Debug webhook integrations.
- Replay HTTP requests for troubleshooting.

Ngrok is a simple yet powerful tool for developers, DevOps engineers and cloud engineers who need to expose locally running applications to the internet. It eliminates the need for public IP addresses, domain names, complex firewall configurations and temporary cloud deployments when testing applications and integrations.