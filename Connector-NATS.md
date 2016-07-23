# NATS.io Connector

A MCollective Connector plugin for the NATS middleware broker designed to work within a configured Choria setup.

It's goals are to be secure by default while requiring almost no configuration, it only supports TLS and it only supports doing verified TLS connections to the broker.  You cannot disable this.

This plugin uses the `nats` rubygem which unfortunately needs Event Machine. So you might need compilers
on your nodes to install that.

Basic Setup
-----------
In your mcollective config files you should enable this plugin:

```
connector = nats
```

If you put your NATS server on your Puppet Master and it uses port 4222 on the hostname `puppet` then
everything will just work.

If not you can add some DNS SRV records:

```
_mcollective-server._tcp   IN  SRV 10  0 4222  nats1.example.net.
_mcollective-server._tcp   IN  SRV 11  0 4222  nats2.example.net.
```

If you use SRV records with Puppet it might be better for you to use the Puppet scheme so you can also do:

```
_x-puppet-mcollective._tcp     IN  SRV 10  0 4222  nats1.example.net.
_x-puppet-mcollective._tcp     IN  SRV 11  0 4222  nats2.example.net.
```

At present weights are not considered.

You can hard code the server list, see the Configuration Refernece

Server TLS Setup
----------------

When running as root it assumes it's a server and so SSL settings are as per a Puppet Agent:

```
plugin.nats.cert_file = /etc/puppetlabs/puppet/ssl/certs/identity.pem
plugin.nats.private_key_file = /etc/puppetlabs/puppet/ssl/private_keys/identity.pem
plugin.nats.ca_file = /etc/puppetlabs/puppet/ssl/certs/ca.pem
```

Here `identity` is what's configured in the `server.cfg` and it assumes this is the same as the Puppet certname

These are the defaults when running as root, no need to configure these.

Client TLS Setup
----------------

When not running as root it will try to use SSL from your home directory and again some assumptions
about you running Puppet 4.

Here the certname is based on your username so `uname.mcollective.pem`, you need to create these
certs via your Puppet CA:

```
$ mco choria request_cert --ca ca.example.net
```

Configuration Reference
-----------------------

You should only need to change configuration if you do not accept the defaults, this plugin is intended to
just work, so if you have a standard setup that does not just work please let me know so we can see if it
can be catered for.

|Setting                 |Description|Default|
|------------------------|-----------|-------|
|choria.srv_domain       |Override the domain used for SRV lookups                    |default to `facter networking.domain`|
|choria.middleware_hosts |Comma seperated list of servers like `nats1:4222,nats2:4222`|Uses SRV records or `puppet:4222`|
|nats.user               |Username when connecting to nats                            |not used|
|nats.pass               |Password when connecting to nats                            |not used|

You can set `MCOLLECTIVE_NATS_USERNAME` and `MCOLLECTIVE_NATS_PASSWORD` to configure the `nats.user` and `nats.pass`.