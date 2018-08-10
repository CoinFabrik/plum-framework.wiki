The `plum compile` command compiles all the Solidity files (`.sol`) inside `contracts` folder and puts the generated json files inside the `build` folder. The output will show errors and warnings found during compilation.

The benefit of using the Plum Framework is it runs multiple instances of the native solidity compiler to accomplish the task faster than other frameworks.

### Command-line options

`plum compile` command only supports one optional parameter.

* `--all` : Force a recompilation of all smart contracts no matter if they were modified or not from the last compilation.

