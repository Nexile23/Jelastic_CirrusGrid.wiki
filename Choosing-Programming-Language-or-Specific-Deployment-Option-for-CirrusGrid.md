After creating an environment, you need to select the deployment solution required for your project.

**1.** The most common and recommended choice is **certified containers**. These stacks are specifically configured and managed by CirrusGrid (e.g. version updates, security patches).

![](https://www.qloud.my/wp-content/uploads/2020/06/setup-cg-guide-3.jpg)

Click on the tab with the required programming language (_Java, PHP, Node.js, Python, Ruby, .NET_, or _Go_) to proceed with CirrusGrid certified containers.

**2.** The other deployment options are available via the _Docker_.

![](https://www.qloud.my/wp-content/uploads/2020/06/setup-cg-guide-4.jpg)

* **Custom Docker Containers** - any Docker image (based on the supported OS) deployed into the system container. Compared to the **managed containers**, this option provides access to a greater variety of solutions, search the entire Docker Hub registry or use your private repository. However, the software operability and compatibility with the platform cannot be guaranteed as the content is managed by respective image maintainers. It's recommended to build custom Docker images based on CirrusGrid certified images using FROM instruction.
* **Docker Engine** - a Docker Engine CE deployed into the system container. It provides access to all the Docker native functionality, including deployment, scaling, and management of multiple application containers inside.
* **Kubernetes Cluster** - ready-to-go Kubernetes cluster with a preconfigured master and worker nodes created based on the system containers. The deployment, scaling, and orchestration of the microservices inside are handled by Kubernetes control units, while CirrusGrid scales and manages master and worker nodes.

**3.** Also, it is recommended to select the preferred region (if available) before proceeding further.

![](https://www.qloud.my/wp-content/uploads/2020/06/setup-cg-guide-6.png)

If you need more information, you may contact support at https://www.qloud.my/contact-us/

Source: https://www.qloud.my/setting-up-environment-with-cirrusgrid-multi-cloud-paas/
