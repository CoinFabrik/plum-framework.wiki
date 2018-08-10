When you run the `plum deploy` command, the `deployment.js` file is executed inside a custom environment. The skeleton of the file is:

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

Inside the execution environment, some global variables are defined:

* `web3` : A web3 interface used to send commands to the network.
* `contracts` : An object containing all compiled smart contracts. See [this page](contracts_doc) for futher information.
* `accounts` : An array of available accounts.
* `BigNumber` : A quick access to the [`BigNumber`](http://mikemcl.github.io/bignumber.js/) object.
* `network_id` : The ID of the network you are connected.
* `arguments` : An array of optional arguments passed to the deploy action.

#### Sample code: 
```
const fs = require('fs');

module.exports = async function () {
	const _1e18 = '1000000000000000000';

	let instance = await contracts.SafeMath.new();
	console.log("Have SafeMath instance at address: " + instance.address);

	instance = await contracts.SampleToken.new("PFCAT", "Plum Framework Cats token", new BigNumber(_1e18));
	console.log("Have SampleToken[PFCAT] instance at address: " + instance.address);

	instance = await contracts.SampleToken.new("PFDOG", "Plum Framework Dogs token", new BigNumber(_1e18));
	console.log("Have SampleToken[PFDOG] instance at address: " + instance.address);
}
```

### Command-line options

`plum deploy` command supports some optional parameters.

* `--no-compile` : Do not recompile modified smart contract files.
* `--recompile` : Force a recompilation of all smart contracts no matter if they were modified or not from the last compilation.
* `--network network_name` : Use the specified network link. See [Setting up the plum_settings.js file](Setting-up-the-plum_settings.js-file) for details.
