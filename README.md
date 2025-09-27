Hello dears, let me intrdouce you my latest project.
this is a simple 3-tier web app to practices google cloud, it has a sevral service and this is a console based not throguh terraform

### Let's begin with the architecture:
<img width="3089" height="2149" alt="Blank diagram (1)" src="https://github.com/user-attachments/assets/dfb3ec84-351c-40ba-8c2d-d9e6ffe50fe0" />


### Explaination:

- First we have 3-tier application, first layer is for web servers and proxies it consist of two or more different AZs have nginx servers hosting the application in a public subnet fronted by HTTPs Load Balancer to distrbute and loads and traffic
- Second layer is for application code on VMs in two or more different Azs fronted by internal Load Balancer to distrbute traffic on the VMs in private subnet.
- This layer is private so any updates needed they cannot reach the internet, so thanks to Google NAT and Google router they can reach the internet smoothly without beign exposed to public.
- Third layer is for database CloudSQL Postgress engine that is compatible with Django framework and it has its failover in another AZ for High Availability.
- Cloud Storage is an object storage in google cloud, it has sevral use case:
  - first case: Bucket for static web error page if the application failed.
   - second case: Another bucket for media content for the application.
- Cloud CDN is a google cloud content delivery network, it is responsible for caching the frequent response to the application which speeds up loading times and reduces latency.
- For admins to access the Vms and configure it through SSH it is better to use IAP Identity Aware Proxy than open port 22 in VMs, it use its intenral netwrok to get access and authenticate the admins before let them enter.

   so this is the whole architecture explaintion.

  ### Error Faced:
  While working on this project, I faced a lot of issues: sometimes the VMs couldn’t see each other because the firewall rules and network tags weren’t configured properly. Other times, the app itself wasn’t running because the Gunicorn config was missing. I also ran into a 500 error caused by a missing template in Django. On top of that, the proxy setup between Nginx and the App VM gave me errors like 502 Bad Gateway when Nginx couldn’t reach the app, or 504 Gateway Timeout when the request was taking too long.

  #### Troubleshooting Steps:
  I started troubleshooting step by step:
  - first, I checked if the app was running by using curl inside the App VM.
  - Then, I looked at the Nginx logs to see the upstream connection.
  - After that, I checked Django/Gunicorn logs and found issues in the code and configuration.
  - Finally, I adjusted the firewall rules so the private IPs could talk to each other.
    <img width="827" height="431" alt="welcome page" src="https://github.com/user-attachments/assets/48a8b3f9-5de8-4fa9-87db-37e3d7581b80" />
