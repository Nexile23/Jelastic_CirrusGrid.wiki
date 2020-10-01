You can configure environment topology (layers structure) via the left part of the wizard. Here, the following blocks are available:

* **Load Balancers**- stacks that operate as an entry point for the environment to distribute incoming request and create even load on other nodes
* **Application Servers** (compute nodes) - web servers that run your application
* **Databases**(SQL & NoSQL) - database solutions to store and manage data
* **Cache Node** - a Memcached object caching system for speeding up web applications through alleviating database load
* **Shared Storage** - dedicated storage node with NFSv4 support, enlarged disk space, and optimized performance
* **Elastic VPS** - virtual private servers on top of the CentOS, Ubuntu, Debian, and Windows OS
* **Build Node** (SQL & NoSQL) - a build automation tool for Java projects
* **Extra** (custom layers) - any of the stacks mentioned above

**1.** CirrusGrid PaaS offers a number of the most popular options for each of these sections. Enable the blocks needed for your environment and select a suitable stack for the role.

![](https://www.qloud.my/wp-content/uploads/2020/06/setup-cg-guide-7.png)

_**Tip:** If you cannot find a required software solution, you can add it as a custom Docker container from Docker Hub or your private repository._

**2.** An **SSL** protection can be configured for your environment via the same-named section. Here, two options are available:

* **Built-In SSL** - enables an already trusted SSL certificate, avoiding any additional checks and saving your time on the certificate validation. However, it is applied to the default environment domain name only (i.e. with the hoster's domain at the end) and does not work if Public IP is attached to your servers.
* **Custom SSL** - shows the pre-conditions of using your custom SSL certificates for the environment. Click the Enable button to automatically fulfill the requirements (e.g. enable Public IP) and refer to the linked instruction for further guidance.
_**Tip:** Also, you can apply the **Let’s Encrypt SSL** add-on after the environment creation to automatically issue and integrate a free SSL certificate._

![](https://www.qloud.my/wp-content/uploads/2020/06/setup-cg-guide-9.png)

If you need more information, you may contact support at https://www.qloud.my/contact-us/

Source: https://www.qloud.my/setting-up-environment-with-cirrusgrid-multi-cloud-paas/
