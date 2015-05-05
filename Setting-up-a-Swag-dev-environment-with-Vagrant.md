Especially if you don't have access to a server you can configure to host it, the the easiest way to set up a Swag development environment is with a virtual machine. Tunapanda's provisioning system can automatically configure and deploy such a virtual machine.

Here's what you'll need to do:

1. Install a recent version of [Vagrant](http://www.vagrantup.com)
1. Clone the provisioning system
  1. `git clone https://github.com/tunapanda/provision/`
  1. `cd provision`
1. Create a custom config file
  1. `cp localconfig.yml.defaults localconfig.yml`
  1. Edit this file and set `profile` to `swag_dev`
1. Bring up the virtual machine
  1. `vagrant up`
  1. Wait for a big. Provisioning starts automatically and can take a while. Vagrant also tends to buffer big chunks of output from the provisioning script before printing them, so there can be long periods that may look like the script has frozen. Give it time. If you want to investigate more closely, you can open a shell on the vm by running `vagrant ssh` from inside the `provision` directory.
1. When provisioning is complete, it should print out the server's IP address(es), one of which will be in the 172.28.128.X network. Add a line to your /etc/hosts file like this: `172.28.128.X  swagportal.dev.swag.tunapanda.org learninglocker.dev.swag.tunapanda.org`

You should now be able to access either service by opening the corresponding hostname into your browser. 

To edit the code, you will need to connect via ssh (`vagrant ssh`), and then look in `/usr/local/tunapanda/data/...`