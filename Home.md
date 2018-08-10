# Plum Ethereum development framework docs

The Plum framework is a lightweight development and testing environment inspired on the well-known Truffle Framework.

We aim to provide a powerful framework capable of handling large projects using the native Solidity compiler.

To install the framework, just run:

```
$ npm install -g plum-framework
```

### How to use

In order to start a new project, create an empty directory and run the following command:

```
$ plum init
```

You will get the basic structure of the project as follow:

* build (folder, here the compiled contracts will be stored)
* contracts (folder, put Solitidy source files inside)
* [plum_settings.js](Setting-up-the-plum_settings.js-file)
* [deployment.js](Deploying-contracts-into-the-network)

Also, you can execute several actions using the `plum` application. They are:

* [compile](Compiling-Smart-Contracts)
* [deploy](Deploying-contracts-into-the-network)
* [exec](Running-scripts)
* [console](console_action_doc)

