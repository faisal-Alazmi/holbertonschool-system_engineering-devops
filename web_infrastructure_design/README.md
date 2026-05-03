# holbertonschool-system_engineering-devops

## Web Infrastructure Design

This project covers the design of web infrastructure, from a simple single-server setup to more complex, secured, and monitored architectures.

## Projects

### 0. Simple web stack
A one-server LAMP infrastructure hosting `www.foobar.com`.
- 1 server (IP: 8.8.8.8)
- 1 web server (Nginx)
- 1 application server
- 1 application codebase
- 1 database (MySQL)
- Domain: `foobar.com` with `www` A record pointing to `8.8.8.8`


  ### 1. Distributed web infrastructure
A three-server infrastructure hosting `www.foobar.com`.
- 1 load balancer (HAProxy) — Round Robin, Active-Active
- 2 servers each containing: Nginx, application server, codebase
- MySQL Primary-Replica cluster (Server 1 = Primary, Server 2 = Replica)

  ### 2. Secured and monitored web infrastructure
Three-server infrastructure with security and monitoring.
- 3 firewalls (one per server + one on LB)
- SSL certificate on HAProxy (HTTPS)
- 3 monitoring clients reporting to Sumo Logic

### 3. Scale up
Fully split and scaled infrastructure.
- HAProxy cluster (2 load balancers, Active-Active) — eliminates LB SPOF
- Dedicated web server (Nginx)
- Dedicated application server
- Dedicated database server (MySQL)
