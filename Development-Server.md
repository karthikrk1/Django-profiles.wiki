The development server in use is Vagrant.

Vagrant is used to download a virtual server for our development purposes. The server used here is Ubuntu Xenial which provides us a common platform to work on without worrying about the OS in the developer's system. 

Vagrant comes with a set of command line tools to work with and this will provide easy to use commands for getting a vagrant server up and running and to ssh and work from that server.

## Some useful Vagrant commands

`vagrant up`

This will start a Vagrant server and it will download the image of the OS which we are using and set it up. Initializing this may cause some time because of download speeds. 

`vagrant ssh`

This will use the ssh command line utility to get into the development server and open up a '$' prompt 

We can then navigate to the `vagrant` directory using the following  command

`cd /vagrant`

The good thing is it will sync up all the files from our local machine and we will be able to run the files on the development server

