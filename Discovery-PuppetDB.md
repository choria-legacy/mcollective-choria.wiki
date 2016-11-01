PuppetDB Based Discovery
========================

Choria includes a PuppetDB based discovery plugin but it's not enabled by default.

This is an advanced PuppetDB plugin that is sub collective aware and supports node, fact, class and agent filters.  It uses the new Puppet PQL under the hood and so requires a very recent PuppetDB.

Using it you get a very fast discovery workflow but without the awareness of which nodes are actually up and responding, it's suitable for situations where you have a stable network, or really care to know when known machines are not responding as is common during software deployments.  It makes a very comfortable to use default discovery plugin.

**NOTE:** Giving people access to PuppetDB in this manner will allow them to do all kinds of thing with your data as there are no ACL features in PuppetDB, consider carefully who you allow to connect to PuppetDB on any port.

Requirements
------------
Your mcollective client machine needs to be able to communicate with PuppetDB on its SSL port.  The client will use the same certificates that was created using `mco choria request_cert` so you don't need to do anything with the normal Puppet client-tools config, though you might find setting those up helpful.

Using
-----
In general you can just go about using mcollective as normal after configuring it (see below).  There is an advanced feature that lets you construct complex queries using the PQL language for discovery though.

```bash
$ mco find -I "pql:nodes[certname] { certname ~ '^dev' }"
dev3.example.net
dev1.example.net
dev2.example.net
```

You can construct very complex queries that can match even to the level of specific properties of resources and classes:

```bash
$ mco find -I "pql:inventory[certname] { resources { type = 'User' and title = 'rip' and parameters.ensure = 'present'}}"
```

PQL queries comes in all forms, there are many [examples](https://docs.puppet.com/puppetdb/4.2/api/query/examples-pql.html) at the Puppet docs.  Though you should note that you must ensure you only ever return the `certname` as in the above example.

If you configure the Puppet Client Tools (see below) you can test these queries on the CLI:

```bash
% puppet query "inventory[certname] { resources { type = 'User' and title = 'rip' and parameters.ensure = 'present'}}"
[
  {
    "certname": "host1.example.net"
  }
]
```

Your queries MUST return the data as above - just the certname property.

Configuring MCollective
-----------------------
You can set this discovery method to be your default by adding the following hiera data:

```yaml
mcollective::client_config:
  default_discovery_method: "choria"
```

By default it will attempt to find PuppetDB on `puppet:8081`, you can configure this in DNS using SRV records:

```
_x-puppet-db._tcp            IN  SRV 10  0 8081  puppetdb1.example.net.
```

Or manually using specific config options:

```yaml
mcollective_choria::config:
  "puppetdb_host": "pdb1.example.net"
  "puppetdb_port": 8081
```

Configuring Puppet (optional)
-----------------------------
It's convenient to be able to query PuppetDB especially if you want to use the custom PQL based discovery, create _~/.puppetlabs/client-tools/puppetdb.conf_ with:

```json
{
  "puppetdb": {
    "server_urls": "https://puppet:8081",
    "cacert": "/home/rip/.puppetlabs/etc/puppet/ssl/certs/ca.pem",
    "cert": "/home/rip/.puppetlabs/etc/puppet/ssl/certs/rip.mcollective.pem",
    "key": "/home/rip/.puppetlabs/etc/puppet/ssl/private_keys/rip.mcollective.pem"
  }
}
```

And then install the _puppet-client-tools_ package from the Puppet Labs repos.