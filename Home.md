A distribution of plugins for MCollective designed to give a very smooth and streamlined experience in getting started when using the Puppet 4 AIO connected to a Puppet Server.

The main goal is ease of use and setup while remaining secure. It shares a security model with Puppet and reuse certificates made using the PuppetCA everywhere. 

Every connection that leaves any node is using HTTPS or TLS, every MCollective request is signed and secured using the Puppet CA.

Includes:

   * A Security Plugin for AIO Puppet including a tool to make client certificates
   * A Connector using [NATS.io](https://nats.io)
   * A Discovery plugin for PuppetDB
   * An Orchestrator for the [Puppet Multi Node Applications](https://docs.puppet.com/pe/latest/app_orchestration_overview.html)
   * Shared configuration of SSL and other properties
   * Support for SRV records for configuration to attain a zero config setup
   * Full end to end Authentication, Authorization and Auditing out of the box

## Deployment Guide

### Requirements

You must use the AIO version of Puppet and it must be communicating with a Puppet Master / Puppet Server, it needs the standard named SSL certificates in place.

If you want to optionally use PuppetDB as a cached discovery source for MCollective you need to use PuppetDB newer than `4.2.1` and it needs to reachable over HTTPS from your client machines.

If you want to use the Cross node Application Orchestrator you need to be using Puppet Server and configure it to enable this feature.

The NATS gem requires EventMachine which unfortunately needs compilers on your nodes.  If you wish to package your gems yourself you can do that.

If using NATS and using a cluster of NATS brokers, you need all your MCollective Servers and Clients to connect to each of the cluster on port `4222` and the NATS brokers must be able to connect to each other on port `4223`.  If you want to use the Collectd stats gathering `localhost` of each NATS broker must be able to connec to port `8222`.

### NATS middleware

You need a middleware broker, these plugins are built around [NATS.io](https://nats.io).  Ideally you would deploy it over exactly 3 machines but a single machine can do for testing.

Pick 3 machines also managed by AIO Puppet and with certificates.

Install the `ripienaar/nats` module and include it on your 3 machines:

```
class{"nats":
  servers => ["nats1.example.net", "nats2.example.net", "nats3.example.net"],
  routes_password => "S3cret!"
}
```

For a single machine you can just `include nats`.

**NOTE** If you installed a single node only on your Puppet Master/Puppet Server and it's resolvable as `puppet` then ensure your nodes can communicate on port `4222` and that should be it.  Otherwise refer to the sections `DNS SRV Records` or `Manual config service locations` to configure the location of your NATS cluster.

### DNS SRV Records

By default the Puppet Server, PuppetDB and NATS are all used on the `puppet` hostname just like Puppet does.  You can split things up, I recommend SRV records for this.

```
_x-puppet-mcollective._tcp   IN  SRV 10  0 4222  nats1.example.net.
_x-puppet-mcollective._tcp   IN  SRV 11  0 4222  nats2.example.net.
_x-puppet-mcollective._tcp   IN  SRV 12  0 4222  nats3.example.net.
_x-puppet._tcp               IN  SRV 10  0 8140  puppet1.example.net.
_x-puppet-ca._tcp            IN  SRV 10  0 8140  puppetca1.example.net.
_x-puppet-db._tcp            IN  SRV 10  0 8081  puppetdb1.example.net.
```

If you do not set the CA and DB addresses they will use `_x-puppet._tcp`.  The domain queried will be the same as the domain the node is in, you can adjust this using the `choria.srv_domain` config option, see below.

In the Optional Next Steps section configuring these manually without DNS is covered.

### Configure MCollective

The NATS client Gem is based on Event Machine and needs compilers everywhere, if you do not install compilers already set the below options in hiera - these values are correct for RedHat:

```yaml
mcollective_choria::package_dependencies:
  "gcc": present
  "gcc-c++": present
  "make": present
```

You can install the Event Machine yourself and bypass needing compilers, see below in the `Optional Next Steps` section.

If you do not configure your system to add the `puppet` executable to a directory in PATH and until [MCOP-576](https://tickets.puppetlabs.com/browse/MCOP-576) is fixed you have to add some data to configure the Puppet plugin, adjust for windows based on your setup:

```
mcollective_agent_puppet::server_config:
  "command": "/opt/puppetlabs/bin/puppet agent"
  "config": "/etc/puppetlabs/puppet/puppet.conf"
```

Grab the `ripienaar/mcollective` module, it should bring in Choria and a number of other modules and include it on your nodes:

```
include mcollective
```

This should be enough to get the nodes going in a secure setup, SSL and TLS all in use etc. 

At this point you should have a fully configured suite of plugins and you're ready to designate some machines as clients - where you interact with MCollective using the `mco` command. Create the following Hiera data for the nodes you choose:

```
mcollective::client: true
```

Your client users each need unique certificates to identify them to the MCollective security system, they get this by running:

```
$ mco choria request_cert
```

**NOTE:** It is not advisable to run `mco` commands as the root user, for this reason the above command will only really work as non root.

This will make a certificate request to the Puppet CA where the administrators have to sign it, the certname will be in the form `user.mcollective` where `user` is your user name.

Various things are configurable - for example by default not all machines are configured as `clients`.  Default security policy is `deny-all`, so you must configure policies.

All configuration is done using Hiera (though you can pass in arguments directly or from a ENC of course).

```
# allows my cert to perform any actions on any nodes, default is deny, uses actionpolicy
mcollective::site_policies:
  - action: "allow"
    callers: "choria=rip.mcollective"
    actions: "*"
    facts: "*"
    classes: "*"
```

You can now use the [Puppet Agent](https://github.com/puppetlabs/mcollective-puppet-agent), [Package Agent](https://github.com/puppetlabs/mcollective-package-agent), [Service Agent](https://github.com/puppetlabs/mcollective-service-agent) and [File Manager Agent](https://github.com/puppetlabs/mcollective-filemgr-agent).

## Optional Next Steps
### PuppetDB Discovery as Default

If you have PuppetDB and run your Puppet agent regularly you might want to use PuppetDB as discovery source, configure this in Hiera

```yaml
mcollective::client_config:
  default_discovery_method: "choria"
```

### Additional Plugins

The `puppetlabs-agent-puppetca` is packaged as a module and you can install it on your Puppet Master and on clients.

This is a good example of one that only gets installed on a select few places with client files elsewhere.

Install it everywhere, disable the server component everywhere.  Client disabled by default.

```yaml
# common.yaml
mcollective_agent_puppetca::server: false

mcollective::plugin_classes:
  - "mcollective_agent_puppetca"
```

Enable the server component on your Puppet Masters

```yaml
mcollective_agent_puppetca::server: true
```

Configure a node to be a mcollective client, PuppetDB client installs automatically.

```yaml
# client.example.net.yaml
mcollective::client: true
```

### Authorization, Auditing and Authentication

Auditing is setup to log into the AIO logdir for your platform in a file `mcollective-audit.log`, it will not be rotated as sites tend to have their own policies, you should set up logrotation.

By default all requests to any RPC agent is disabled, the above example `mcollective::site_policies` allows 1 cert to do anything, it's strongly recommended you manage specific access rights.

You can set to default allow though:

```
# site wide for all agents
mcollective::policy_default: allow

# or a specific agent based
mcollective_agent_puppet::policy_default: allow
```

The format of policies are those accepted by the [Action Policy](https://github.com/puppetlabs/mcollective-actionpolicy-auth) system

### Configure Plugins

Individual plugin packages can be configured via Hiera too:

```
mcollective_agent_puppet::config:
  "splay": false
  "signal_daemon": true
```

This is like setting `plugin.puppet.splay = false` and `plugin.puppet.signal_daemon = true`.  This only works with plugins distributed using the module based packagers (see below)

This will write `/etc/puppetlabs/mcollective/plugin.d/puppet.cfg` you can also set `server_config` and `client_config`.

### Distributing your own plugins

There is a plugin packager for packaging agents into Puppet Modules, make your agent as normal and do:

```
$ cd youragent
$ mco plugin package --format aiomodulepackage --vendor yourco
```

You can then include it in your setup by adding this to the appropriate Hiera tier:

```
mcollective::plugin_classes:
  - mcollective_agent_youragent
```

### Application Orchestration

Setting up Application Orchestration requires some tweaking of your Puppet setup, see [this guide](Application-Orchestrator).

### Whitelist only a specific list of certificates

The security plugin does a decent default job of securing your site, you can add some extra security by configuring a few settings like whitelists of certs.  See the [specific plugin documentation](Security-Overview) for background and howto limit certs.

You'd set these settings like:

```
mcollective_choria::server_config:
  certname_whitelist = jack,jill,/\.mcollective$/
```

### Install Event Machine on your own

If you do not wish to put compilers on your nodes or just want to package your own Event Machine you can set this:

```yaml
mcollective_choria::manage_gem_dependencies: false
```

This will bypass the gem management and you have to arrange for Event Machine to be in the AIO Puppet.

### Manual config service locations

It's strongly recommended that you use SRV records, this is not always possible, you can configure things manually:

```
mcollective_choria::config:
  "puppetserver_host": "puppet1.example.net"
  "puppetserver_port": 8140
  "puppetca_host": "ca1.example.net"
  "puppetca_port": 8140
  "puppetdb_host": "pdb1.example.net"
  "puppetdb_port": 8081
  "middleware_hosts":
    - "nats1.example.net:4222"
    - "nats2.example.net:4222"
    - "nats3.example.net:4222"
```