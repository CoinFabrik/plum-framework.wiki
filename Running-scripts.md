Use `plum exec --file script-file.js` to run a script file inside the Plum Framework Environment. The mandatory `--file` parameter indicates the filename of the script to execute.

The skeleton of the javascript file and available global variables are similar to the ones you can found when you run the [deployment](Deploying-contracts-into-the-network) script:

```
module.exports = function (resolve, reject) {
    //remember to call `resolve` or `reject` depending if your code
    //succeedes or throws an error.
};
```

Because the framework support asynchronous functions, you can also use:

```
module.exports = async function () {
};
```

Inside the execution environment, the following global variables are defined:

* `web3` : A web3 interface used to send commands to the network.
* `contracts` : An object containing all compiled smart contracts. See [this page](contracts_doc) for futher information.
* `accounts` : An array of available accounts.
* `BigNumber` : A quick access to the [`BigNumber`](http://mikemcl.github.io/bignumber.js/) object.
* `network_id` : The ID of the network you are connected.
* `arguments` : An array of optional arguments passed to the deploy action.

#### Sample code: 
```
module.exports = async function () {
	let catTokenInstance = await contracts.SampleToken.deployed(0);
	console.log("Found SampleToken[PFCAT] instance at address: " + catTokenInstance.address);

	//plum framework supports deploying more than one instance of the same contract
	//here we get the address of the second
	let dogTokenInstance = await contracts.SampleToken.deployed(1);
	console.log("Found SampleToken[PFDOG] instance at address: " + dogTokenInstance.address);

	let tx = await catTokenInstance.mint(accounts[1], new BigNumber(100));
	tx = dogTokenInstance.mint(accounts[1], new BigNumber(200));

	let balance = await dogTokenInstance.balanceOf(accounts[1]);
	console.log("Balance of account[1] is: " + balance.toString());
}
```

### Command-line options

In addition to `--file`, `plum exec` command supports some optional parameters.

* `--no-compile` : Do not recompile modified smart contract files.
* `--recompile` : Force a recompilation of all smart contracts no matter if they were modified or not from the last compilation.
* `--deploy` : Deploys all contracts in the network before running script.
* `--network network_name` : Use the specified network link. See [Setting up the plum_settings.js file](Setting-up-the-plum_settings.js-file) for details.
* `--testenv` : Use [Ganache](https://truffleframework.com/ganache) as a test environment (implies deploy).
* `--lock-accounts` : Lock test environment accounts.
* `--log-tx` : Show Ganache output.
