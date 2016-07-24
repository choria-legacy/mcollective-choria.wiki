## Requirements

These plugins require you to use the Puppet 4 AIO version of Puppet, you need to use Puppet Server for a master and optionally have PuppetDB installed to use it as a discovery source.

Each managed node needs SSL certificates, these plugins will use the same ones created by Puppet.  Thus you need to first have a fully working Puppet setup.

Setting up should involve a minimum of steps, all of which can be automated using the `ripienaar/mcollective` module.

## General Setup

To achieve a truly zero configuration setup you either need to host your NATS, PuppetDB and Puppet on the same node resolvable as `puppet` or configure a few things.

[Using SRV records](SRV-Records) is a good way to separate your servers and have Choria - and Puppet - find the component parts automatically. If you want you can also configure it manually in the config files.

Setting your settings in both `/etc/puppetlabs/mcollective/client.cfg` and `/etc/puppetlabs/mcollective/server.cfg` means you do not need any client specific config in `~/.mcollective`.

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

As mentioned the defaults will connect to `puppet` as a hostname just like the Puppet Agent.  You can use SRV records for service discovery or configure it manually.  Refer to the [SRV Records](SRV-Records) guide