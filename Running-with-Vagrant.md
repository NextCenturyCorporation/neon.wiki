## What is Vagrant ##
Vagrant is a tool used to quickly create fully configured virtual machines based on a predefined definition file.

### Prerequisites ###
1. Vagrant - Vagrant can be downloaded from [vagrantup.com][1]
1. [VirtualBox][2] **_OR_** an OpenStack server
  1. After installing Vagrant, if using OpenStack to run the virtual machine, run the command `vagrant plugin install vagrant-openstack-plugin`

### Running Vagrant###

#### VirtualBox ####
Executing the command `vagrant up virtualbox` will create a virtual machine on VirtualBox.  

This machine will be configured with:
 * Java 7
 * MongoDB
 * Tomcat 7 - Tomcat can be accessed at [http://localhost:4567]
 * Git
 * Neon - Refer to the [[Demo Widget Guide|Demo Widget QuickStart Guide#connecting to the neon demo]] for details on accessing the demo. **Note** The port will be 4567 rather than 8080 as mentioned in the Demo guide.

#### OpenStack ####
To run a virtual machine on an OpenStack cloud instance is more advanced than running on VirtualBox as some configuration must be performed before creating a virtual machine.

1. Configure environment variables
  1. Execute `export OS_USERNAME=YOUR_OPENSTACK_USERNAME` where YOUR_OPENSTACK_USERNAME is your OpenStack username.
  1. Execute `export OS_PASSWORD=YOUR_OPENSTACK_PASSWORD` where YOUR_OPENSTACK_USERNAME is your OpenStack password.
  1. Execute `export OS_AUTH_URL=OPENSTACK_URL` where OPENSTACK_URL is the OpenStack authentication URL
1. Edit the _*VagrantFile*_
  1. Set *osConfig.ssh.private_key_path* to the path to the private pem key file used for SSH into the VM
  1. Set *os.flavor* to the flavor size of your desired VM
  1. Set *os.image* to a CentOS 6.5 VM image on your Openstack instance.
  1. Set *os.keypair_name* to the name of the key pair corresponding to the *osConfig.ssh.private_key_path* file specified
  1. Set *os.ssh_username* to the username to be used for ssh into the virtual machine.

Once the configuration is performed, execute the command `vagrant up openstack --provider=openstack` to create a virtual machine on the OpenStack instance.

##Puppet##
Vagrant will execute several commands, including the execution of a **puppet** configuration. For more information about puppet, refer to the [[Configuring with Puppet]] page.

[1]: http://www.vagrantup.com/downloads.html
[2]: https://www.virtualbox.org/wiki/Downloads