## Locating Puppet, PuppetCA and PuppetDB

By default the domain it will lookup SRV records in defaults to that from `facter networking.domain` but you can configure it to a specific domain using `choria.srv_domain = other.net`.

|Server    |SRV Records                |Config Items                   |Default    |Notes                      |
|----------|---------------------------|-------------------------------|-----------|---------------------------|
|puppet    |_x-puppet._tcp             |choria.puppetserver_host       |puppet     |                           |
|          |                           |choria.puppetserver_port       |8140       |                           |
|puppetca  |_x-puppet-ca._tcp          |choria.puppetca_host           |puppet     |                           |
|          |_x-puppet._tcp             |choria.puppetca_port           |8140       |                           |
|puppetdb  |_x-puppet-db._tcp          |choria.puppetdb_host           |puppet     |Must be the SSL port       |
|          |_x-puppet._tcp             |choria.puppetdb_port           |8081       |                           |
|middleware|_mcollective-server._tcp   |choria.middleware_hosts        |puppet:4222|Comma sep list of host:port|
|          |_x-puppet-mcollective._tcp |                               |           |                           |

Cases with multiple SRV records listed are queried first the one and if no records are found the 2nd is queried.  SRV records have precedence over config items.