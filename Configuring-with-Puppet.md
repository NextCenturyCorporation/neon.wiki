###Prerequisites###
 * Puppet installed
   * On CentOS puppet can be installed by executing `yum -y install puppet`
 * Tomcat 7 available for install
   * On CentOS, [the Tomcat yum repo file][1] can be downloaded to */etc/yum.repos.d/*
 * MongoDB is availble for install
   * On CentOS, [the Mongo yum repo file][2] can be downloaded to */etc/yum.repos.d/*

###Running Puppet Manually###
Puppet is automatically executed when using Vagrant. To manually execute Puppet on your server, execute the command `puppet apply default.pp` ([default.pp download][3]).

[1]: https://github.com/NextCenturyCorporation/neon/blob/master/puppet/yum/jpackage.repo
[2]: https://github.com/NextCenturyCorporation/neon/blob/master/puppet/yum/mongodb.repo
[3]: https://github.com/NextCenturyCorporation/neon/blob/master/puppet/default.pp