Plugin Packaging
----------------

MCollective has a framework for packaging plugins, while this framework is a bit buggy and old it's still useful for the common cases, this module provides a plugin to the packager that lets you build AIO specific modules to install your agents.

To use it do something like this:

```
$ cd your_agent
$ mco plugin package --format choria --vendor yourco
```

When you're done you'll have a new Puppet module called something like `yourco-mcollective_agent_example` that has a dependency on this module.

The resulting module is heavily customisable using Hiera, see the `README` in your module for details. It will have a data file `data/plugin.yaml` full of file lists and such, you can mix in configuration, dependencies and more by creating a file `.plugin.yaml` in your repo that might look like this:

```yaml
mcollective_agent_example::gem_dependencies:
  eventmachine:
    "1.0.7"

mcollective_agent_example::class_dependencies:
  - another::class

mcollective_agent_example::common_config:
  "some.setting": "config value"
```

This will be merged into the final module data and configure the resulting Puppet module based on Puppet 4 data in modules.