## Requirements

These plugins require you to use the Puppet 4 AIO version of Puppet, you need to use Puppet Server for a master and optionally have PuppetDB installed.

Each managed node needs SSL certificates, these plugins will use the same ones created by Puppet.  Thus you need to first have a fully working Puppet setup.

Setting up should involve a minimum of steps, all of which can be automated using the `ripienaar/mcollective` module.

## General Setup

To achieve a truly zero configuration setup you either need to host your NATS, PuppetDB and Puppet on the same node resolvable as `puppet` or configure a few things.

SRV records is a good way to separate your servers and have Choria - and Puppet - find the component parts automatically. If you want you can also configure it manually in the config files.

Setting the settings in both `/etc/puppetlabs/mcollective/client.cfg` and `/etc/puppetlabs/mcollective/server.cfg` means you do not need any client specific config in `~/.mcollective`.

## Enabling Components

Sample settings for the `server.cfg` and `client.cfg` files are below:

```
securityprovider = choria
connector = nats

# if you wish to use PuppetDB for discovery
default_discovery_method = choria
```

With either relying on default names or SRV records as below this should be all you need.

## Client Setup

Generally with SRV records and the basic components enabled in `/etc/puppetlabs/mcollective/client.cfg` you do not need a per user configuration file.

Every client needs a SSL certificate, you request it from the PuppetCA using:

```
$ mco choria request_cert
```

The cert should be signed on your master and the tool will download and cache it. 

This will prepare your client to connect to `NATS`, `Puppet Server` and `PuppetDB`.

## Puppet Application Orchestration

Using the Puppet Application Orchestration system requires additional setup of your Puppet infrastructure, refer to the [Application Orchestrator](Application-Orchestrator) docs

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