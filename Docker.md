Welcome to the docker wiki!

What is Docker
What is container.
What is the difference between virtual machine and container?

**Images and containers**

A container is launched by running an image. An image is an executable package that includes everything needed to run an application--the code, a runtime, libraries, environment variables, and configuration files.

A container is a runtime instance of an image--what the image becomes in memory when executed (that is, an image with state, or a user process). You can see a list of your running containers with the command, docker ps, just as you would in Linux.* 

**Containers and virtual machines**




To avoid permission errors (and the use of sudo), add your user to the docker group

A container runs natively on Linux and shares the kernel of the host machine with other containers. It runs a discrete process, taking no more memory than any other executable, making it lightweight.

By contrast, a virtual machine (VM) runs a full-blown “guest” operating system with virtual access to host resources through a hypervisor. In general, VMs provide an environment with more resources than most applications need.




* .dockerignore
* FROM Sets the Base Image for subsequent instructions.
* MAINTAINER (deprecated - use LABEL instead) Set the Author field of the generated images.
* RUN execute any commands in a new layer on top of the current image and commit the results.
* CMD provide defaults for an executing container.
* EXPOSE informs Docker that the container listens on the specified network ports at runtime. NOTE: does not actually make ports accessible.
* ENV sets environment variable.
* ADD copies new files, directories or remote file to container. Invalidates caches. Avoid ADD and use COPY instead.
* COPY copies new files or directories to container. Note that this only copies as root, so you have to chown manually regardless of your USER / WORKDIR setting. See https://github.com/moby/moby/issues/30110
* ENTRYPOINT configures a container that will run as an executable.
* VOLUME creates a mount point for externally mounted volumes or other containers.
* USER sets the user name for following RUN / CMD / ENTRYPOINT commands.
* WORKDIR sets the working directory.
* ARG defines a build-time variable.
* ONBUILD adds a trigger instruction when the image is used as the base for another build.
* STOPSIGNAL sets the system call signal that will be sent to the container to exit.
* LABEL apply key/value metadata to your images, containers, or daemons.