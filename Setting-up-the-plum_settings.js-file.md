When a project is initialized, a basic `plum_settings.js` file is created with the following content:

```
module.exports = {
	networks: {
		development: {
			host: "localhost",
			port: 8545,
			//network_id: 1,
			//gas: 6000000
			//gasPrice: 1000000
			//provider: new Provider(...)
		}
	},
	compiler: {
		optimizer: {
			enabled: false,
			runs: 0
		}
	}
}
```

Inside the `networks` sub-object, you can define one or more Ethereum network links. The `development` is the default unless you specify the `--network` command-line option when you run an action.

Each network definition can contain the following fields:

* `host` : a string containing the host name of the running instance of Geth. Mandatory unless `provider` property is specified.
* `port` : the port to connect. Default is `8545`.
* `network_id` : Optional ID to identify the network. If not specified, the ID is obtained from the connection.
* `gas` : The amount of gas used on each transaction. Defaults to `6000000` if not specified.
* `gasPrice` : The gas price in Weis to use on each transaction. Defaults is `1000000` if not specified.
* `provider` : A function or object used to connect to the network. Used mainly on remote providers like Infura.

On the other hand, you can specify some compiler options inside the `compiler` sub-object. Available options are:

* `enabled` : Enables or disables the compiler optimization engine.
* `runs` : The number of optimization runs to use. Defaults to `0`.
