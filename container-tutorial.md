# Creating a Linux container 

This doc contains a list of commands that will lead you through all the layers to understand
how a Linux container works. This will include steps that are intended only to explain 
fundamentals, so if you feel brave, you can jump to the end and have your commands directly 
to create your own container (without Docker)

Prepare an environment:   
`$ docker run -it --privileged debian bash `


## Changing the root of a process
1. Create a dir for the demo   
`$ mkdir demo`
2. Try to run the package 'bash', with it's root folder changed to /demo.   
`$ chroot /demo /bin/bash`  
It will fail, because we miss all the libs, and the executable file from demo. Remember,
by  changing its root folder will make the process limit its 'world': nothing else exist beyond 
its root folder. In this case nothing exists outside /demo.
3. Prepare folders and files for running /bin/bash. Those will be the libs bash requires to run.
You will now copy then into your demo environment.
```
$ cd /demo
$ mkdir bin lib lib64 dev
$ cp /bin/bash ./bin
$ ldd /bin/bash  

# Copy the files listed by this command, into the corresponding lib 
# under your demo folder. This can differ based on your system. 
# The copy below represents my system, change yours accordingly.

$ cp /lib/aarch64-linux-gnu/libtinfo.so.6 ./lib
$ cp /lib/aarch64-linux-gnu/libc.so.6 ./lib
$ cp /lib/ld-linux-aarch64.so.1 ./lib

$ chroot /demo /bin/bash

# check directories in current dir:
$ echo * 
```
Now you should see a bash prompt. You have started a bash shell, inside the /demo folder. 
From current scope, no other file or folder exists outside /demo.  
Because no other file exists, and /demo does not contain anything else, you
don't have any basic package to run (like `ls`, `top`, etc.). 
You can exit this bash by typing:  
```$exit ``` 

## Creating a comfy environment
By only having bash, you cannot do much, you still need a lot of packages to begin work.   
We will now do the same as we did upper, only placing there all the packages a basic debian 
installation contains. By doing so, when you start your bash inside /demo folder, 
you will have all the commands you are used to from your Linux machine.

```
# Preparation
$ apt update & apt install -y debootstrap

# Make a new demo folder, to not mess up previous example.
$ mkdir /demo-2

# Populate with a debian file structure, place all the files, 
# commands a basic debian has into your demo-2 folder
$ deboostrap stable /demo-2 
```
Now you shall have everything inside /demo-2 folder. You can compare 
the files inside it to your own root folder. It should be pretty much the same.
```
$ ls -lah /
$ ls -lah /demo-2
```

Nothing has happened yet, we just placed a basic debian filestructure into /demo-2.  
This is the time to start a bash **inside /demo-2** 

```
$ chroot /demo-2 /bin/bash
```

Now you have your own bash, inside its own 'jail'. Remember: Still the same kernel,
still the same host, still the same network, still the same cgroup.

You can install packages, commands here, and test it out, without risking 
any modification to your actual file system. Any changes that you may make here
will remain inside /demo-2.

To move further, don't forget to exist this bash and return to the original:  
`$ exit`

## Creating a container
While you created earlier a 'jail' to your bash, it has fences. You can still
see all the running processes on your machine, same hostname, etc.

To start the container, with its own namespace, own cgroup, own everything:  
```unshare --mount --uts --ipc --net --pid --fork --mount-proc chroot /demo2 /bin/bash```

Now you have a running container, you are 'inside'.

A container is the same jail as above, but with a 'brick wall'. Inside the 'brick
walled jail' you cannot see any other process except the one you started inside 
your container. Your change to your hostname may remain inside the container, 
because your container has its own namespace. If you open the host debian on a different 
terminal, and change the hostname of the host machine, then that change will be visible
only on the hostname, for the same reason: it has own namespace as well. 

By creating a container (by the systemcall 'unshare'), and entering with a bash shell, you 
started a process (the bash itself). Any process, command you start inside the container, will 
be now the child-process of this bash shell. Meaning the container is nothing else, nothing more
than a process - with brick walls.

A docker image is nothing more, with this above example, than your `/demo-2` folder "zipped", packaged, distributed. 

