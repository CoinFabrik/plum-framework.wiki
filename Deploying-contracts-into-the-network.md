When you run the `plum deploy` command, the `deployment.js` file is executed inside a custom environment. The skeleton of the file is:

```
module.exports = async function (resolve, reject) {
};
```

**IMPORTANT**: Remember to call `resolve` or `reject` when your code completed. The `async` keyword is optional.

Inside the environment, some global variables are defined:

* `web3` : A web3 interface used to send commands to the network.
* `contracts` : An object containing all compiled smart contracts. See [this page](contracts_doc) for futher information.
* `accounts` : An array of available accounts.
* `BigNumber` : A quick access to the `BigNumber` object.
* `network_id` : The ID of the network you are connected.
* `arguments` : An array of optional arguments passed to the deploy action.

#### Sample code: 
```
const fs = require('fs');

module.exports = async function (resolve, reject) {
	const _1e18 = '1000000000000000000';

	contracts.SafeMath.new().then((instance) => {
		console.log("Have SafeMath instance at address: " + instance.address);

		return contracts.SampleToken.new("PFCAT", "Plum Framework Cats token", new BigNumber(_1e18));
	}).then((instance) => {
		console.log("Have SampleToken[PFCAT] instance at address: " + instance.address);

		return contracts.SampleToken.new("PFDOG", "Plum Framework Dogs token", new BigNumber(_1e18));
	}).then((instance) => {
		console.log("Have SampleToken[PFDOG] instance at address: " + instance.address);

		resolve();
	}).catch((err) => {
		reject(err);
	});
}
```
