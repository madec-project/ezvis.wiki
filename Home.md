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

## Why doesn't npm stage work to install ezvis ?

According to some `npm` versions, bound to some `node` versions, it happens that the `npm install -g ezvis` does not work (but it's then true for any other npm module).

We encountered the case with node v0.10.3. Problem solved using version 0.10.30 (note the zero at the end).

> *Note:* ezvis should work with version 0.11 and 0.12 too (although this last version is not yet tested). It is mostly developed using node v0.10.28).

## How to install behind a proxy ?

If you are behind a proxy (let's say `http://proxy.domain.org:8080/`), you need to tell `npm`:

```bash
$ npm config set https-proxy http://proxy.domain.org:8080/
$ npm config set strict-ssl false
```

## A chart (or a facet) on a particular field does not display

If the name of the field is uppercase, change it to lowercase (and don't forget to modify the chart/facet settings too).

See [issue #11 of castor-core](https://github.com/castorjs/castor-core/issues/11).

> *Note:* this is fixed by castor-core@v2.2.2