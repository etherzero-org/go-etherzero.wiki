## Installing from PPA

## Building from source

### Building Geth (command line client)

Clone the repository to a directory of your choosing:

```shell
git clone https://github.com/etherzero-org/go-etherzero
```
Install latest distribution of Go (v1.7) if you don't have it already:

[See instructions](https://github.com/etherzero-org/go-etherzero/wiki/Installing-Go#ubuntu-1404)

Building `geth` requires Go and C compilers to be installed:

```shell
sudo apt-get install -y build-essential golang
```

Finally, build the `geth` program using the following command.
```shell
cd go-etherzero
make geth
```

You can now run `build/bin/geth` to start your node.
