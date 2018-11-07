`geth` is the the command line interface for running a full etherzero node implemented in Go. 
It is the main deliverable of the [Frontier Release](https://github.com/etherzero/go-etherzero/wiki/Frontier)

## Capabilities

By installing and running `geth`, you can take part in the etherzero frontier live network and
* mine real ether 
* transfer funds between addresses
* create contracts and send transactions
* explore block history
* and much much more

## Install 

Supported Platforms are Linux, Mac Os and Windows.

We support two types of installation: binary or scripted install for users. 
See [Install instructions](https://github.com/etherzero/go-etherzero/wiki/Building-Etherzero) for binary and scripted installs.

Developers and community enthusiast are advised to read the [Developers' Guide](https://github.com/etherzero/go-etherzero/wiki/Developers%27-Guide), which contains detailed instructions for manual build from source (on any platform) as well as detailed tips on testing, monitoring, contributing, debugging and submitting pull requests on github.

## Interfaces

* Javascript Console: `geth` can be launched with an interactive console, that provides a javascript runtime environment exposing a javascript API to interact with your node. [Javascript Console API](https://github.com/etherzero/go-etherzero/wiki/JavaScript-Console) includes the `web3` javascript Ðapp API as well as an additional admin API. 
* JSON-RPC server: `geth` can be launched with a json-rpc server that exposes the [JSON-RPC API](https://github.com/etherzero/wiki/wiki/JSON-RPC)
* [Command line options](https://github.com/etherzero/go-etherzero/wiki/Command-Line-Options) documents command line parameters as well as subcommands.

## Basic Use Case Documentation

* [Managing accounts](https://github.com/etherzero/go-etherzero/wiki/Managing-your-accounts)
* [Mining](https://github.com/etherzero/go-etherzero/wiki/mining)

**Note** buying and selling ether through exchanges is not discussed here. 

## License

The Etherzero Core Protocol licensed under the [GNU Lesser General Public License](https://www.gnu.org/licenses/lgpl.html). All frontend client software (under [cmd](https://github.com/etherzero/go-etherzero/tree/develop/cmd)) is licensed under the [GNU General Public License](https://www.gnu.org/copyleft/gpl.html).

## Reporting 

Security issues are best sent to security@etherzero.org or shared in PM with devs on one of the channels (see Community and Suppport).

Non-sensitive bug reports are welcome on github. Please always state the version (on master) or commit of your build (if on develop), give as much detail as possible about the situation and the anomaly that occurred. Provide logs or stacktrace if you can.

## Contributors

Etherzero is joint work of ETHDEV and the community.

Name or blame = list of contributors:
* [go-etherzero](https://github.com/etherzero/go-etherzero/graphs/contributors)
* [cpp-etherzero](https://github.com/etherzero/cpp-etherzero/graphs/contributors)
* [web3.js](https://github.com/etherzero/web3.js/graphs/contributors)
* [ethash](https://github.com/etherzero/ethash/graphs/contributors)
* [netstats](https://github.com/cubedro/eth-netstats/graphs/contributors), 
[netintelligence-api](https://github.com/cubedro/eth-net-intelligence-api/graphs/contributors)

## Community and support

### Etherzero on social media

- Main site: https://www.etherzero.org
- Forum: https://forum.etherzero.org
- Github: https://github.com/etherzero
- Blog: https://blog.etherzero.org
- Wiki: http://wiki.etherzero.org
- Twitter: http://twitter.com/etherzeroproject
- Reddit: http://reddit.com/r/etherzero
- Meetups: http://etherzero.meetup.com
- Facebook: https://www.facebook.com/etherzeroproject
- Youtube: http://www.youtube.com/etherzeroproject
- Google+: http://google.com/+EtherzeroOrgOfficial

### IRC 

IRC Freenode channels:
* `#etherzero`: for general discussion
* `#etherzero-dev`: for development specific questions and discussions
* `##etherzero`: for offtopic and banter
* `#etherzerojs`: for questions related to web3.js and node-etherzero
* `#etherzero-markets`: Trading 
* `#etherzero-mining` Mining
* `#dappdevs`: Dapp developers channel
* `#ethdev`: buildserver etc

[IRC Logs by ZeroGox](https://zerogox.com/bot/log)

### Gitter 

* [go-etherzero Gitter](https://gitter.im/etherzero/go-etherzero)
* [cpp-etherzero Gitter](https://gitter.im/etherzero/cpp-etherzero)
* [web3.js Gitter](https://gitter.im/etherzero/web3.js)
* [etherzero documentation project Gitter](https://gitter.im/etherzero/frontier-guide)

### Forum

- [Forum](https://forum.etherzero.org/categories/go-implementation)

### The ZeroGox Bot

[ZeroGox Bot](https://zerogox.com/bot)

### Dapp developers' mailing list

https://dapplist.net/

### Helpdesk 

On gitter, irc, skype or mail to helpdesk@etherzero.org
