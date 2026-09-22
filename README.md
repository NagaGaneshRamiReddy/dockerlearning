#complete docker learning path and understanding docker working process.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 1. What is Docker?

Docker is a **containerization platform** used to package an application along with its libraries, dependencies, configuration, and runtime environment so that the application can run consistently across different systems. For example, if your application works on your laptop but fails on another server because of a different environment, Docker packages the required environment into a container and reduces these environment-related problems. In simple words, **Docker packages an application and its dependencies into a portable unit called a container**.

---

### 2. What is a Container?

A container is an **isolated runtime environment in which an application runs**. It contains the application and the dependencies required by that application, while sharing the host operating system's kernel. Containers are lightweight compared with virtual machines because they don't normally require a complete guest operating system. For example, you can run an Nginx container, MySQL container, and Java application container on the same Docker host. You create and start a container using `docker run nginx`.

---

### 3. What is a Docker Image?

A Docker image is a **read-only template used to create containers**. It contains the application code, libraries, dependencies, configuration, and filesystem required to run the application. One image can be used to create many containers, so an image is similar to a blueprint and a container is the running instance created from that blueprint. You can download an image using `docker pull nginx` and see local images using `docker images`.

---

### 4. Image vs Container

The easiest way to understand the difference is that an **image is a template and a container is a running instance of that template**. For example, `nginx` is an image, and when you execute `docker run nginx`, Docker creates a container from that image. An image itself is not normally the running application; the container is the runtime environment where the application actually executes. You can create multiple containers from the same image, just like multiple objects can be created from the same class in programming.

---

### 5. Docker Engine

Docker Engine is the core technology responsible for **building, running, and managing Docker containers, images, networks, and volumes**. When you execute a command such as `docker run nginx`, the Docker CLI communicates with the Docker Engine, and the Engine performs the required operation. You can check whether Docker Engine is available using `docker version`, while `docker info` provides more detailed information about the Docker environment.

---

### 6. Docker CLI

Docker CLI stands for **Docker Command-Line Interface**, and it is the tool through which you communicate with Docker Engine. When you type commands such as `docker ps`, `docker pull nginx`, or `docker run nginx`, the CLI sends those requests to Docker Engine. In simple terms, **Docker CLI is how you give instructions to Docker**. The command `docker --help` can be used to see available Docker commands.

---

### 7. Docker Hub / Container Registry

A container registry is a service used to **store and distribute container images**, and Docker Hub is a commonly used public registry. You can download public images such as Nginx, Ubuntu, Python, Node.js, and MySQL from a registry using commands such as `docker pull nginx`. Organizations can also use private registries such as Amazon ECR, Azure Container Registry, or GitHub Container Registry to store their application images securely.

---

### 8. `docker pull`

The `docker pull` command downloads an image from a container registry to your local Docker environment. For example, `docker pull nginx` downloads the Nginx image, while `docker pull nginx:1.29` requests a particular tag/version. Docker first checks whether the requested image is already available locally and obtains it from the registry when needed. Remember: **pull = download image**.

---

### 9. Docker Image Tag

A tag is used to identify a particular version or variant of an image. For example, in `nginx:1.29`, `nginx` is the image name and `1.29` is the tag, while `nginx:latest` uses the `latest` tag. You can download a tagged image with `docker pull nginx:1.29`. Tags are important because they allow teams to identify and deploy specific image versions instead of relying on an unspecified version.

---

### 10. `docker images`

The `docker images` command displays the Docker images currently stored on your local system. It normally shows information such as repository name, tag, image ID, creation information, and image size. For example, after running `docker pull nginx`, executing `docker images` should show the Nginx image. The newer equivalent command is `docker image ls`.

---

### 11. `docker run`

The `docker run` command is one of the most important Docker commands because it **creates a new container from an image and starts it**. For example, `docker run nginx` creates and starts a new Nginx container. If the image is not already available locally, Docker may pull it from a registry first. Remember: **`docker run` = create new container + start it**.

---

### 12. Detached Mode `-d`

The `-d` option runs a container in **detached mode**, meaning the container continues running in the background while your terminal remains available for other commands. For example, `docker run -d nginx` starts Nginx in the background. Detached mode is commonly used for servers and long-running applications because you normally don't want your terminal attached to their output continuously.

---

### 13. Container Name `--name`

The `--name` option allows you to give a container a meaningful name instead of allowing Docker to generate a random name. For example, `docker run -d --name my-nginx nginx` creates an Nginx container called `my-nginx`. After giving it a name, you can easily use commands such as `docker stop my-nginx`, `docker start my-nginx`, and `docker logs my-nginx`. This makes container management easier.

---

### 14. Port Mapping `-p`

Port mapping connects a **port on your host machine to a port inside the container**. For example, `docker run -d -p 8080:80 nginx` maps host port `8080` to container port `80`, so when you open `http://localhost:8080`, the request reaches Nginx running on port 80 inside the container. The format is always **`-p HOST_PORT:CONTAINER_PORT`**. Remember: `8080:80` means host 8080 → container 80.

---

### 15. `docker ps`

The `docker ps` command displays the **currently running containers**. It normally shows the container ID, image, command, creation information, status, ports, and container name. For example, after running `docker run -d --name my-nginx nginx`, you can execute `docker ps` to verify that the container is running. Remember: **`docker ps` = running containers**.

---

### 16. `docker ps -a`

The `docker ps -a` command displays **all containers**, including running, stopped, and exited containers. This is very useful when a container has stopped and you want to investigate what happened. For example, if `docker ps` doesn't show your application, use `docker ps -a` because the container may exist but be stopped. Remember: **`-a` = all containers**.

---

### 17. `docker start`

The `docker start` command starts an **existing stopped container**. For example, if you previously created `my-nginx` and stopped it with `docker stop my-nginx`, you can start the same container again using `docker start my-nginx`. Unlike `docker run`, this does not create a new container. Remember: **`start` = start existing container**.

---

### 18. `docker stop`

The `docker stop` command gracefully stops a running container. For example, `docker stop my-nginx` asks the application inside the container to shut down cleanly before Docker forcibly terminates it if necessary. This is normally preferred over immediately killing a container because applications may need time to close files, finish requests, or release resources properly.

---

### 19. `docker restart`

The `docker restart` command restarts an existing container by stopping it and starting it again. For example, `docker restart my-nginx` can be useful when an application needs to be restarted after a configuration change or temporary problem. It operates on an existing container rather than creating a new one.

---

### 20. `docker kill`

The `docker kill` command immediately terminates the main process of a container without waiting for a graceful shutdown period. For example, `docker kill my-nginx` can be useful when a container is stuck and does not respond normally to `docker stop`. The key difference is **`docker stop` attempts graceful shutdown, while `docker kill` is forceful/immediate**.

---

### 21. `docker rm`

The `docker rm` command removes an existing container. For example, `docker rm my-nginx` deletes the `my-nginx` container after it has stopped. Removing a container does not normally remove the Docker image from which the container was created. If the container is still running, you can use `docker rm -f my-nginx` to force its removal.

---

### 22. `docker logs`

The `docker logs` command displays the logs produced by a container's main process. For example, `docker logs my-nginx` allows you to investigate what the application has printed to its standard output and error streams. This is one of the first commands you should use when troubleshooting a container that has crashed or is behaving unexpectedly. `docker logs -f my-nginx` continuously follows new log output.

---

### 23. `docker exec`

The `docker exec` command allows you to **execute a command inside an already-running container**. For example, `docker exec -it my-nginx sh` opens a shell inside the Nginx container, allowing you to inspect files, environment information, processes, or configuration. Here `-i` means interactive and `-t` provides a terminal. Remember: **`exec` = execute inside running container**.

---

### 24. `docker inspect`

The `docker inspect` command provides detailed low-level information about a Docker object such as a container, image, network, or volume. For example, `docker inspect my-nginx` can show configuration, networking information, mounts, environment variables, and container state. It is especially useful during troubleshooting when you need information that is not visible in `docker ps`.

---

### 25. Dockerfile

A Dockerfile is a **text file containing instructions that Docker uses to build an image**. For example, a simple Dockerfile could contain `FROM nginx:latest`, `COPY index.html /usr/share/nginx/html/`, and `EXPOSE 80`. When you execute `docker build -t my-nginx .`, Docker reads these instructions and creates an image. Think of the Dockerfile as the **recipe for building a Docker image**.

---

### 26. `FROM`

`FROM` specifies the **base image** from which your new image starts. For example, `FROM ubuntu:24.04` starts from Ubuntu, while `FROM python:3.12` starts from a Python environment. Almost every normal Dockerfile begins with a `FROM` instruction because Docker needs to know the starting filesystem and environment for building the image. Remember: **`FROM` = starting/base image**.

---

### 27. `RUN`

`RUN` executes a command **during the Docker image build process** and normally creates a new image layer containing the result. For example, `RUN apt-get update && apt-get install -y curl` installs packages while the image is being built. It is important to distinguish this from `CMD`: **`RUN` happens during image creation, while `CMD` is used when the container starts**.

---

### 28. `COPY`

`COPY` copies files or directories from the Docker build context into the image. For example, `COPY app.jar /app/app.jar` copies `app.jar` from your project directory into `/app/app.jar` inside the image. It is commonly used to copy application source code, compiled files, configuration files, or static resources into the image.

---

### 29. `WORKDIR`

`WORKDIR` sets the working directory inside the image and for subsequent Dockerfile instructions. For example, `WORKDIR /app` means subsequent commands such as `COPY . .` operate relative to `/app`. It also becomes the default working directory when a container starts unless changed by another configuration. Remember: **`WORKDIR` = working directory inside container/image**.

---

### 30. `ENV`

`ENV` defines environment variables inside the image/container. For example, `ENV APP_PORT=8080` creates an environment variable named `APP_PORT` with the value `8080`. Applications can read environment variables for configuration such as ports, application modes, or service URLs. Sensitive secrets should generally not be hard-coded into Dockerfiles.

---

### 31. `EXPOSE`

`EXPOSE` documents the port on which an application inside the container is expected to listen. For example, `EXPOSE 8080` indicates that the application uses port 8080 inside the container. However, **`EXPOSE` does not publish the port to your host**. To make it accessible from the host, you normally use `docker run -p 8080:8080`.

---

### 32. `CMD`

`CMD` specifies the **default command or default arguments used when a container starts**. For example, `CMD ["java", "-jar", "app.jar"]` tells Docker to run the Java application when the container starts. A Dockerfile can have only one effective `CMD`, and a command supplied through `docker run` can replace the default CMD. Remember: **CMD = default runtime command**.

---

### 33. `ENTRYPOINT`

`ENTRYPOINT` defines the main executable that the container is intended to run. For example, `ENTRYPOINT ["java", "-jar"]` can establish Java as the main executable, while `CMD ["app.jar"]` can provide a default argument. The common interview distinction is that **ENTRYPOINT is used to define the main executable, while CMD commonly provides defaults that can be overridden more easily**.

---

### 34. Docker Image Layers

Docker images are constructed from **multiple layers**, with many Dockerfile instructions creating filesystem layers. For example, a base Ubuntu image can form one part of the image, package installation another, and application files another. Docker caches and reuses unchanged layers during builds, which can make subsequent builds faster. This is why arranging Dockerfile instructions intelligently can improve build performance.

---

### 35. Docker Volume

A Docker volume provides **persistent storage outside the container's writable layer**. This is important for stateful applications such as MySQL because container data can otherwise disappear when the container is removed. You can create a volume using `docker volume create mydata` and mount it with `docker run -v mydata:/var/lib/mysql mysql`. Remember: **Volume = persistent data**.

---

### 36. Docker Network

A Docker network allows containers to **communicate with each other and with external networks** in a controlled way. You can create a custom network using `docker network create mynetwork` and attach containers to it using `--network mynetwork`. Containers on the same user-defined network can commonly communicate using container/service names, which is useful for applications such as backend → database communication.

---

### 37. Docker Compose

Docker Compose is used to **define and manage multi-container applications** using a YAML configuration file. Instead of manually running separate commands for a frontend, backend, database, and Redis container, you can define all services in a Compose file and start them with `docker compose up -d`. You can stop and remove the Compose-managed application resources with `docker compose down`.

---

### 38. Docker Registry

A Docker registry is a location where container images are **stored, versioned, and distributed**. Docker Hub is a public registry, while organizations commonly use private registries such as Amazon ECR or Azure Container Registry. After building an image, you can authenticate with `docker login`, assign a registry tag using `docker tag`, and upload it using `docker push`.

---

### 39. `docker build`

The `docker build` command creates a Docker image from a Dockerfile and build context. For example, `docker build -t myapp:1.0 .` tells Docker to read the Dockerfile from the current directory, build the image, and give it the name `myapp` with tag `1.0`. Here `-t` means tag/name and `.` means the current directory is the build context.

---

### 40. `docker tag`

The `docker tag` command creates another name/tag reference for an existing image. For example, `docker tag myapp:1.0 username/myapp:1.0` prepares the image with a registry-compatible name so that it can be pushed to a registry. Tagging does not normally create a completely separate copy of the image; it creates another reference to the same underlying image content.

---

### 41. `docker push`

The `docker push` command uploads a locally available image to a container registry. For example, after authentication and tagging, `docker push username/myapp:1.0` sends the image layers to the registry. This allows another server, Kubernetes cluster, or deployment system to pull the same image later. Remember: **pull = download, push = upload**.

---

### 42. Docker `stats`

The `docker stats` command provides live resource usage information for running containers, including CPU usage, memory usage, network I/O, and block I/O. For example, if your application is consuming too much memory, `docker stats` can help identify the container responsible. This is useful for basic Docker performance monitoring and troubleshooting.

---

### 43. Docker Cleanup

Docker can accumulate stopped containers, unused networks, dangling images, and other unused resources. Commands such as `docker container prune`, `docker image prune`, and `docker system prune` can remove unused resources. You should use cleanup commands carefully because they can delete resources you may still want, especially broader commands such as `docker system prune -a`.

---

# 🔥 Final Interview Flow

If the interviewer asks **"Explain Docker end-to-end"**, remember this paragraph:

> **Docker is a containerization platform used to package applications and their dependencies into portable images and run those images as isolated containers. We define the image using a Dockerfile, build it using `docker build`, and run it using `docker run`. We use port mapping with `-p` to expose applications, volumes for persistent data, and networks for container communication. We can monitor containers using `docker ps`, `docker logs`, `docker inspect`, and `docker stats`. For multiple services we can use Docker Compose, and for sharing images we push them to a container registry such as Docker Hub or Amazon ECR. In a DevOps pipeline, source code is built and tested, a Docker image is created, pushed to a registry, and then deployed to an environment such as Kubernetes, ECS, or a VM.**
------------------------------------------------------------------------------------------------------------------------------------------------------

Docker Commands — Example + Paragraph Explanation
1. docker --version
docker --version

This command displays the installed Docker CLI version on your computer. For example, if it returns Docker version 29.6.1, it means Docker CLI version 29.6.1 is installed. This command is useful as a first check after installing Docker because it confirms that the Docker command is available in your terminal. Interview point: docker --version mainly gives the Docker version, while docker version provides more detailed client and server/engine information.

2. docker version
docker version

This command displays detailed information about both the Docker Client and Docker Server/Engine. For example, when you execute docker version, you may see a Client section and a Server section containing their respective versions. If the Server section cannot be reached, Docker Engine/Desktop may not be running or accessible. This command is useful for checking whether your Docker CLI can communicate with the Docker Engine.

3. docker info
docker info

The docker info command displays detailed information about your Docker environment, including the number of containers, images, storage driver, Docker Engine configuration, CPU information, and memory information. For example, if you run docker info after starting Docker Desktop, you can see how many containers and images currently exist. Remember: docker version is mainly version information, while docker info gives broader Docker environment information.

📦 IMAGE COMMANDS
4. docker pull
docker pull nginx

The docker pull command downloads an image from a container registry such as Docker Hub to your local computer. For example, when you execute docker pull nginx, Docker searches for the nginx image in the configured registry, downloads its required image layers, and stores the image locally. After that, you can create containers from the image using docker run nginx. Memory: pull = download image.

5. docker pull with tag
docker pull nginx:1.29

This command downloads a specific tagged version of the Nginx image instead of relying on a generic tag. In nginx:1.29, nginx is the repository/image name and 1.29 is the tag. For example, a production team may want to use a known image version instead of changing versions unexpectedly. Memory: image:tag identifies a particular image version/variant.

6. docker images
docker images

The docker images command lists Docker images currently stored on your local machine. For example, after executing docker pull nginx, you can run docker images and see the Nginx repository, tag, image ID, creation information, and size. This helps you verify whether an image is available locally before running a container.

7. docker image ls
docker image ls

This command performs essentially the same image-listing operation as docker images. For example, if you have downloaded Nginx and Ubuntu, docker image ls displays both images. docker image ls follows Docker's newer command structure, where image operations are grouped under docker image.

8. docker image inspect
docker image inspect nginx

This command displays detailed metadata and configuration information about a Docker image. For example, docker image inspect nginx can show the image's architecture, environment variables, entrypoint, command, layers, and configuration. It is useful when you need detailed information about an image rather than just its name and size.

9. docker rmi
docker rmi nginx

The docker rmi command removes a Docker image from your local machine. For example, if you downloaded nginx for testing and no longer need it, docker rmi nginx removes the local image. Docker may refuse to remove an image if containers still depend on it, so you may need to remove those containers first.

🚀 CONTAINER COMMANDS
10. docker run
docker run nginx

The docker run command creates a new container from an image and starts it. For example, docker run nginx tells Docker to create a container from the Nginx image and start the Nginx process. If the image doesn't already exist locally, Docker may pull it first. Interview memory: docker run = create + start.

11. docker run -d
docker run -d nginx

The -d option means detached mode, so the container runs in the background instead of keeping your terminal attached to its output. For example, docker run -d nginx starts an Nginx container and immediately returns control of the terminal to you. This is commonly used for web servers, databases, APIs, and other long-running services.

12. docker run --name
docker run -d --name my-nginx nginx

The --name option gives the new container a custom name. In this example, Docker creates an Nginx container called my-nginx, allowing you to use an easy-to-remember name in later commands such as docker stop my-nginx, docker logs my-nginx, and docker start my-nginx. Without --name, Docker automatically generates a container name.

13. docker run -p
docker run -d -p 8080:80 nginx

The -p option publishes a container port to a host port. In this example, 8080:80 means host port 8080 → container port 80. Nginx listens on port 80 inside the container, and Docker makes it accessible through port 8080 on your computer, so you can open http://localhost:8080 in your browser. Memory: -p HOST:CONTAINER.

14. docker run -e
docker run -d -e APP_ENV=production myapp

The -e option sets an environment variable inside the container. In this example, the application receives an environment variable called APP_ENV with the value production. Applications commonly use environment variables for configuration such as environment names, service URLs, feature flags, or credentials supplied securely through an appropriate secret-management mechanism.

15. docker run -v
docker run -d -v mydata:/app/data myapp

The -v option mounts a volume or bind mount into the container. In this example, the Docker volume mydata is mounted at /app/data inside the container, so application data written to /app/data can persist independently of the container lifecycle. This is especially important for databases and applications that need persistent storage.

16. docker ps
docker ps

The docker ps command displays currently running containers. For example, after running docker run -d --name my-nginx nginx, executing docker ps shows the container ID, image, status, ports, and name of my-nginx. It is one of the first commands you should use to check whether your Docker container is actually running.

17. docker ps -a
docker ps -a

The -a option tells Docker to display all containers, including running, stopped, and exited containers. For example, if docker ps doesn't show your application because it has crashed, docker ps -a can show that the container exists but has an Exited status. Memory: ps = running, ps -a = all.

18. docker start
docker start my-nginx

The docker start command starts an existing stopped container. For example, if you previously created my-nginx and stopped it using docker stop my-nginx, you can use docker start my-nginx to start that same container again. It does not create a new container. Memory: run = new container, start = existing container.

19. docker stop
docker stop my-nginx

The docker stop command gracefully stops a running container. For example, if Nginx is running in my-nginx, docker stop my-nginx sends a termination request and gives the application an opportunity to shut down cleanly before Docker forcefully terminates it after the configured timeout. This is normally preferred when you want a graceful shutdown.

20. docker restart
docker restart my-nginx

The docker restart command restarts an existing container by stopping it and starting it again. For example, if your Nginx application becomes temporarily stuck, docker restart my-nginx can restart the same container without creating a new one. It is useful for simple operational recovery.

21. docker kill
docker kill my-nginx

The docker kill command immediately sends a kill signal to the container's main process. For example, if my-nginx is completely stuck and does not respond properly to docker stop, you can use docker kill my-nginx to terminate it immediately. Interview difference: stop attempts graceful shutdown; kill is forceful.

22. docker rm
docker rm my-nginx

The docker rm command removes a stopped container from your Docker environment. For example, after testing Nginx, you can run docker stop my-nginx followed by docker rm my-nginx to remove the container. The Nginx image normally remains available, so you can create another container from it later.

23. docker rm -f
docker rm -f my-nginx

The -f option forces Docker to remove the container even if it is currently running. For example, if my-nginx is running and you execute docker rm my-nginx, Docker normally refuses because the container is active; docker rm -f my-nginx can stop and remove it forcefully. Use it carefully because the running application is terminated.

🔍 TROUBLESHOOTING COMMANDS
24. docker logs
docker logs my-nginx

The docker logs command displays output produced by the container's main process. For example, if your application starts and immediately exits, docker logs my-app may show an error such as a missing configuration file or database connection failure. This is one of the most important commands for troubleshooting Docker applications.

25. docker logs -f
docker logs -f my-nginx

The -f option means follow, so Docker continuously displays new log messages as they are produced. For example, while testing a web application, you can run docker logs -f my-app and then send requests to the application to watch its logs appear in real time. You can normally press Ctrl+C to stop following the logs without necessarily stopping the container.

26. docker exec
docker exec -it my-nginx sh

The docker exec command executes a command inside an already-running container. In this example, -i keeps the session interactive, -t provides a terminal, my-nginx identifies the container, and sh starts a shell inside it. Once inside, you can execute commands such as ls, pwd, or cat /etc/os-release to troubleshoot the container.

27. docker inspect
docker inspect my-nginx

The docker inspect command provides detailed JSON information about a Docker object. For example, docker inspect my-nginx can show the container's network configuration, mounts, environment variables, state, IP information, and other configuration details. If a container is not behaving as expected, docker inspect helps you look beyond what docker ps displays.

28. docker stats
docker stats

The docker stats command displays live resource usage for running containers. It can show CPU percentage, memory usage, network input/output, and block I/O. For example, if your server is slow and you suspect a Docker application is consuming too much memory, docker stats can help you identify which container is consuming resources.

29. docker top
docker top my-nginx

The docker top command displays processes currently running inside a container. For example, docker top my-nginx can show the Nginx process running inside the container. This can be useful when troubleshooting whether the expected application process is actually running.

🗂️ VOLUME COMMANDS
30. docker volume create
docker volume create mydata

This command creates a Docker-managed volume called mydata. A volume is independent of the lifecycle of an individual container and is commonly used to persist application data. For example, a MySQL container can mount mydata at /var/lib/mysql, allowing database files to survive even if the container itself is removed.

31. docker volume ls
docker volume ls

This command lists Docker volumes available on your system. For example, after running docker volume create mydata, you can execute docker volume ls and see mydata in the list. It is useful for checking which persistent storage volumes exist.

32. docker volume inspect
docker volume inspect mydata

This command displays detailed information about a Docker volume, including its name, driver, and storage location information. For example, if you want to understand how Docker has configured the mydata volume, docker volume inspect mydata provides that information.

33. docker volume rm
docker volume rm mydata

This command removes a Docker volume. For example, if mydata is no longer required and no containers are using it, docker volume rm mydata removes it. Be careful because removing a volume can permanently remove the persistent data stored in that volume.

🌐 NETWORK COMMANDS
34. docker network ls
docker network ls

This command lists Docker networks available on your machine. Docker normally creates default networks such as bridge, host, and none, and you can also create your own networks. For example, after creating mynetwork, docker network ls lets you verify that the network exists.

35. docker network create
docker network create mynetwork

This command creates a new user-defined Docker network called mynetwork. You can then start containers using --network mynetwork, allowing those containers to communicate with each other through the network. For example, a backend container and database container can share the same network and communicate using service/container names.

36. docker network inspect
docker network inspect mynetwork

This command displays detailed information about a Docker network, including connected containers and network configuration. For example, if your backend cannot communicate with your database, docker network inspect mynetwork can help you check whether both containers are actually attached to the same network.

37. docker network connect
docker network connect mynetwork my-nginx

This command connects an existing container to an additional Docker network. For example, if my-nginx is already running on the default network but now needs to communicate with containers on mynetwork, you can connect it using this command. The container can then participate in multiple Docker networks.

🏗️ DOCKERFILE / BUILD COMMANDS
38. docker build
docker build -t myapp:1.0 .

The docker build command creates a Docker image using the instructions in a Dockerfile. In this example, -t myapp:1.0 gives the image the name myapp and tag 1.0, while . tells Docker to use the current directory as the build context. If your directory contains a Dockerfile and application files, Docker reads the Dockerfile and builds the image.

39. docker tag
docker tag myapp:1.0 username/myapp:1.0

The docker tag command gives an existing image another name or tag. In this example, the local image myapp:1.0 gets the registry-style name username/myapp:1.0. This is commonly done before pushing an image to Docker Hub or another registry because the image reference needs to include the registry/repository name.

40. docker login
docker login

The docker login command authenticates your Docker CLI with a container registry. For example, before pushing an image to a private registry or your Docker Hub repository, you may need to authenticate using docker login. Docker then stores authentication information so permitted registry operations such as docker push can be performed.

41. docker push
docker push username/myapp:1.0

The docker push command uploads a tagged image from your local Docker environment to a container registry. For example, after building myapp:1.0, tagging it as username/myapp:1.0, and logging in, you can execute docker push username/myapp:1.0 to upload it. Another server can then pull that image from the registry.

🧹 CLEANUP COMMANDS
42. docker system df
docker system df

This command shows how much disk space Docker is using for images, containers, local volumes, and build cache. For example, if your computer is running low on disk space because you have built many Docker images, docker system df helps you understand where the space is being used before performing cleanup.

43. docker container prune
docker container prune

This command removes stopped containers that are no longer running. For example, if you have tested many applications and now have dozens of exited containers shown by docker ps -a, this command can clean them up. Use it carefully because removed containers cannot simply be restored.

44. docker image prune
docker image prune

This command removes unused dangling images. For example, repeated Docker builds can leave intermediate or untagged images behind, and this command can reclaim some of that disk space. More aggressive cleanup options exist, so check what will be removed before using them in important environments.

45. docker system prune
docker system prune

This command cleans up unused Docker resources such as stopped containers, unused networks, dangling images, and build cache according to Docker's cleanup rules. For example, after extensive practice, you may use it to recover disk space. Be careful: cleanup commands can delete resources you may still need.

🐳 DOCKER COMPOSE COMMANDS
46. docker compose up
docker compose up

This command reads your Compose YAML file and creates/starts the services defined in it. For example, if your Compose file defines frontend, backend, and mysql, one docker compose up command can start the complete application instead of requiring separate docker run commands for every service.

47. docker compose up -d
docker compose up -d

This starts all services defined in the Compose file in detached mode. For example, if your application contains a Node.js backend and MySQL database, this command starts both services in the background and returns your terminal to you. You can then use docker compose ps to see their status.

48. docker compose down
docker compose down

This stops and removes the containers and networks created for the Compose application. For example, after testing your frontend, backend, and database locally, docker compose down can shut down the Compose application. Volumes are not normally removed unless you explicitly request volume removal.

49. docker compose ps
docker compose ps

This command shows the status of services belonging to the current Docker Compose application. For example, if your Compose file contains backend and database, this command can show whether each service is running, its ports, and its container status.

50. docker compose logs
docker compose logs

This command displays logs from services managed by Docker Compose. For example, if your backend cannot connect to MySQL, docker compose logs can help you inspect the output from the services. You can also target a specific service, such as docker compose logs backend.

🔥 Most Important Commands to Memorize

If you are preparing for a Cloud/DevOps fresher interview, first become very comfortable with these:

docker version
docker info

docker pull nginx
docker images

docker run -d --name my-nginx -p 8080:80 nginx
docker ps
docker ps -a

docker stop my-nginx
docker start my-nginx
docker restart my-nginx
docker rm my-nginx

docker logs my-nginx
docker logs -f my-nginx
docker exec -it my-nginx sh
docker inspect my-nginx
docker stats

docker build -t myapp:1.0 .
docker tag myapp:1.0 username/myapp:1.0
docker login
docker push username/myapp:1.0

docker volume create mydata
docker volume ls

docker network create mynetwork
docker network ls

docker compose up -d
docker compose ps
docker compose logs
docker compose down
🧠 The Complete Docker Command Flow
                 IMAGE
                   │
             docker pull
                   ↓
             Docker Image
                   │
             docker run
                   ↓
              CONTAINER
             /    |     \
            /     |      \
       docker   docker   docker
       logs     exec     stats
          │       │        │
        Logs    Shell    Resources
                   │
              docker stop
                   ↓
             Stopped Container
                   │
              docker start
                   ↓
              Running Again
                   │
               docker rm
                   ↓
             Container Removed

And for building your own application:

Dockerfile
    ↓
docker build
    ↓
Docker Image
    ↓
docker tag
    ↓
docker push
    ↓
Container Registry
    ↓
docker pull
    ↓
docker run
    ↓
Production Container
🎯 Interview memory trick

Remember these 10 words:

Pull → Build → Run → PS → Logs → Exec → Stop → Remove → Push → Compose
