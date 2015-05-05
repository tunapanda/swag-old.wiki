Especially if you don't have access to a server you can configure to host it, the the easiest way to set up a Swag development environment is with a virtual machine. Tunapanda's provisioning system can automatically configure and deploy such a virtual machine.

Here's what you'll need to do:

1. Install a recent version of [Vagrant](http://www.vagrantup.com)
1. Clone the provisioning system
  1. `git clone https://github.com/tunapanda/provision/`
  1. `cd provision`
1. Create a custom config file
  1. `cp localconfig.yml.defaults localconfig.yml`
  1. Edit this file: 
    * set `platform` to `vm`
      * Vagrant will do the right thing if you leave this set to `auto`, but explicitly specifying the platform means it will also run correctly if you want to ssh in and provision locally. 
    * set `profile` to `swag_dev`
1. Bring up the virtual machine
  1. `vagrant up`
  1. Wait. Provisioning starts automatically but can take anywhere from 5-20 minutes, depending on your host computer and network connection. Vagrant also tends to buffer big chunks of output from the provisioning script before printing them, so there can be long periods that may look like the script has frozen. Give it time. If you want to investigate more closely, you can open a shell on the vm by running `vagrant ssh` from inside the `provision` directory, and looking for `ansible` processes.
1. When provisioning is complete, it will print out a line you should add to your `/etc/hosts` file. This is required because Swag and Learninglocker each get their own name-based virtual hosts.

You should now be able to access either service by opening the corresponding hostname into your browser. 

To edit the code, you will need to connect via ssh (`vagrant ssh`), and then look in `/usr/local/tunapanda/data/...`