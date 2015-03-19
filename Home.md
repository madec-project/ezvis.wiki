# ezVIS FAQ

## Installing ezvis is prevented by already installed visir

From version 6.0.0 to 6.0.1, `ezvisir` was renamed to `ezvis`, but we kept the `visir` command, in order to allow old script to continue working.

This is why npm can't install `ezvis` over an already installed `ezvisir` (or any older version).

To solve the problem, uninstall the previous application:

```bash
$ npm uninstall ezvisir -g
```

then install `ezvis` again:

```bash
$ npm install ezvis -g
```

## Where can I find examples of configuration files?

See [ezVIS showcase](https://github.com/madec-project/showcase)