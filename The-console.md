`plum console` offers a ready-to-use console where you can type javascript commands and execute them immediately.

Like in the [deploy](Deploying-contracts-into-the-network) and the [script execution](Running-scripts) environment, at the command prompt `plum@###>` you will find the following global variables are defined:

* `web3` : A web3 interface used to send commands to the network.
* `contracts` : An object containing all compiled smart contracts. See [this page](contracts_doc) for futher information.
* `accounts` : An array of available accounts.
* `BigNumber` : A quick access to the [`BigNumber`](http://mikemcl.github.io/bignumber.js/) object.
* `network_id` : The ID of the network you are connected.
* `arguments` : An array of optional arguments passed to the deploy action.

### Command-line options

`plum console` command supports some optional parameters.

* `--no-compile` : Do not recompile modified smart contract files.
* `--recompile` : Force a recompilation of all smart contracts no matter if they were modified or not from the last compilation.
* `--deploy` : Deploys all contracts in the network before running script.
* `--network network_name` : Use the specified network link. See [Setting up the plum_settings.js file](Setting-up-the-plum_settings.js-file) for details.
* `--testenv` : Use [Ganache](https://truffleframework.com/ganache) as a test environment (implies deploy).
* `--lock-accounts` : Lock test environment accounts.
* `--log-tx` : Show Ganache output.
