## Installing with Homebrew

Make sure golang version is above 1.10.0 
For options and patches, see: https://github.com/etherzero-org/homebrew-etherzero

## Building from source

### Building Geth (command line client)

Clone the repository to a directory of your choosing:

```shell
git clone https://github.com/etherzero-org/go-etherzero
```


Finally, build the `geth` program using the following command.
```shell
cd go-etherzero
make geth
```

If you see some errors related to header files of Mac OS system library, install XCode Command Line Tools, and try again.


You can now run `build/bin/geth` to start your node.
