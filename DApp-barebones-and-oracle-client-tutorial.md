# DApp barebones and oracle client tutorial

Simple barebones project to create a DApp (Decentralized application) and an oracle client to fetch real world data.

In the first part of this tutorial I will walk you through the process of creating a DApp and in the second part I will show you how to create a simple oracle client and use it to fetch external API data through a Chainlink oracle.

If you already know how to write a simple DApp you can skip to the second part.

For this tutorial, I will be using GNU+Linux, but you can achieve the same result on any UNIX-like OS, such as macOS, FreeBSD or OpenBSD, etc...

If you use Microsoft Windows, I suggest trying out the GNU+Linux subsystem on your machine so you can easily follow me.

___

## Table of contents

1. [Table of contents](#table-of-contents)
1. [Part 1: The DApp](#part-1-the-dapp)
   1. [Setting up developer environment](#setting-up-developer-environment)
   1. [Creating the DApp](#creating-the-dapp)
      1. [Initializing the DApp](#initializing-the-dapp)
      1. [Hosting a local test network](#hosting-a-local-test-network)
      1. [Creating and compiling our contract](#creating-and-compiling-our-contract)
      1. [Fixing migrations](#fixing-migrations)
   1. [Migrating our contract to our test network](#migrating-our-contract-to-our-test-network)
   1. [Deploying our DApp](#deploying-our-dapp)
1. [Part 2: The oracle client](#part-2:-the-oracle-client)
   1. [Setting up the environment](#setting-up-the-environment)
      1. [Creating an Infura account](#creating-an-infura-account)
      1. [Creating project directory](#creating-project-directory)
   1. [Creating the oracle](#creating-the-oracle)
      1. [Writing the oracle](#writing-the-oracle)
      1. [Compiling the oracle](#compiling-the-oracle)
   1. [Migrating the oracle to the test network](#migrating-the-oracle-to-the-test-network)
   1. [Deploying the oracle](#deploying-the-oracle)
1. [Useful links](#useful-links)

___

## Part 1: The DApp

### Setting up developer environment

First, we need to install NodeJS and npm.

Next, we gonna install truffle which can be used to host a test network and compile / migrate our contracts.

```npm install -g truffle```

Now open your browser, the best options out there are Chromium based web browsers, such as [*Brave browser*](https://brave.com/) and [*Ungoogled Chromium*](https://ungoogled-software.github.io/ungoogled-chromium-binaries/).

In your browser, go to the *extensions* / *plugins* settings, and open the extension marketplace.

Search for an extension called [**MetaMask**](https://chrome.google.com/webstore/detail/metamask/nkbihfbeogaeaoehlefnkodbefgpgknn?hl=en) and install it.

___

### Creating the DApp

#### Initializing the DApp

Let's open a terminal

Create a new directory and cd into it:

```mkdir mydapp && cd mydapp```

To initialize our project execute the next command:

If You want the bare minimum, try `truffle init`, but I will use `truffle unbox webpack` in this tutorial.

Now your *mydapp* directory looks like:

```text
├── app
|   └── node_modules
|   └── src
|       └── index.html
|       └── index.js
├── contracts
|   └── Migrations.sol
├── migrations
|   └── 1_initial_migration.js
|   └── 2_deploy_contracts.js
├── test
└── truffle-config.js
```

Open the file called *truffle-config.js*, delete its content and paste the following:

````json
module.exports = {
  networks: {
    develop: {
      port: 8545
    },
  },
}
````

___

### Hosting a local test network

Execute the following command to start hosting your local test network:

```truffle develop```

This will create a test network accessible through port *8545*.

You will get a list of private keys in the output, choose one of them and use it to create a new MetaMask account on your local test network. Your balance will be initialized with 100 ETH which you can only use on your test network. Do not close this terminal and dont exit from truffle console.

___

#### Creating and compiling our contract

Let's delete all the contracts (**except the contract called Migrations.sol !!!**) from the **contracts** folder and create a new smart contract, call it **MyContract.sol**.

If you are not familiar with *Solidity*, you should take a look at the [**Introduction to solidity**](https://solidity.readthedocs.io/en/v0.7.1/introduction-to-smart-contracts.html) and [**Solidity cheatsheet**](https://manojpramesh.github.io/solidity-cheatsheet/) links.

Open your newly created contract and paste the following:

````solidity
// SPDX-License-Identifier: MIT
pragma solidity >=0.5.3;

contract MyContract {
    function getMessage() public pure returns(string memory) {
        return "Yay our DApp works!";
    }
}
````

In your terminal execute the following command in the truffle console:

```truffle compile```

I guess it got compiled successfully, move to the next step.

___

#### Fixing migrations

Now we gonna create a file called *2_deploy_contracts.js* in the *migrations* folder and paste the following code into it:

````javascript
let MyContract = artifacts.require("MyContract")

module.exports = function(deployer) {
    deployer.deploy(MyContract)
};
````

Save the file and move to the next step.

___

### Migrating our contract to our test network

While our test network is running, execute the following command in the truffle console:

```truffle migrate```

Easy, huh?

___

### Deploying our DApp

Create a file called *index.html* in the folder *app/src* and paste the following html code:

````html
<!DOCTYPE html>
<html>
    <head>
        <title>My DApp</title>
    </head>
    <body>
        <div id="message"></div>
        <script src="index.js"></script>
    </body>
</html>
````

Open the file called *index.js*, select the second line and the `const App = { ... }` part and replace them with the following:

````javascript
import myContractArtifact from "../../build/contracts/MyContract.json"

const App = {
    web3: null,
    account: null,
    meta: null,

    start: async function() {
        const { web3 } = this;

        try {
            // get contract instance
            const networkId = await web3.eth.net.getId()
            const deployedNetwork = myContractArtifact.networks[networkId]

            this.meta = new web3.eth.Contract(
                myContractArtifact.abi,
                deployedNetwork.address,
            );

            // get accounts
            const accounts = await web3.eth.getAccounts()
            this.account = accounts[0]

            const message = await this.meta.methods.getMessage().call()
            document.getElementById("message").innerHTML = message
        } catch (error) {
            console.error(`Could not connect to contract or chain: ${error}`)
        }
    }
};
````

Deploying this DApp is easier than you would think, just execute the following command in a new terminal window but make sure you are in the *app* directory:

```npm run dev```

Thats all, now you can open the DApp in your browser by navigating to [localhost:8080](http://localhost:8080/).

___

## Part 2: The oracle client

Oookay, so here we are. Now we gonna set up the environment so we will be able to deploy our oracle to [*Chainlink*](https://chain.link/). We will use the [*Kovan*](https://kovan-testnet.github.io/website/) test network.

___

### Setting up the environment

#### Creating an Infura account

Open the [*Infura*](https://infura.io/) website and create a new account, if you haven't created one yet.

After that create a new project and save your project ID somewhere, you will need it later.

___

#### Fund MetaMask

Create a new test account in MetaMask and choose the *Kovan test network* from the network list (on the top of the MetaMask window).

Go to the [*Kovan ETH faucet*](https://faucet.kovan.network/) and log in with your github account.

Copy your test account address from MetaMask by clicking on your address then paste it into the faucet address field and click on the send button. This way you will get 1 KETH (Kovan test ETH). You can repeat this every 24 hours.

Now go to the [*Kovan LINK faucet*](https://kovan.chain.link/) and claim 100 LINK tokens.

Now you have 1 ETH and 100 LINK tokens on your test account, but you are not able to see your LINK tokens.

To make MetaMask show your LINK tokens:

1. click on the *Add token* button
1. paste *0xa36085F69e2889c224210F603D836748e7dC0088* into the address field
1. Click on the *Next* button
1. Click on the *Add tokens* button

Now you are done with setting up MetaMask for this project.

___

#### Creating project directory

Create a new folder, let's call it *myoracle* or something else, I'll call it *part2*. After that just cd into the newly created folder:

```mkdir part2 && cd part2```

Now we gonna do something similar to what we did in the first part.

If you have followed me in the first part of this tutorial, you can copy the content of your previous folder into this one. If you have not followed me, you can still do the [initialization](#initializing-the-dapp) step.

___

### Creating the oracle

#### Writing the oracle

Go to the *contracts* directory and delete everything except *Migrations.sol*.

Create a new contract called *MyOracle.sol* and paste the following code into the file:

````solidity
pragma solidity ^0.6.7;

import "@chainlink/contracts/src/v0.6/interfaces/AggregatorV3Interface.sol";

contract MyOracle {
    AggregatorV3Interface internal priceFeed;

    constructor() public {
        priceFeed = AggregatorV3Interface(0x9326BFA02ADD2366b30bacB125260Af641031331);
    }

    function getLatestPrice() public view returns (int) {
        (
            uint80 roundID,
            int price,
            uint startedAt,
            uint timeStamp,
            uint80 answeredInRound
        ) = priceFeed.latestRoundData();
        return price;
    }
}
````

Now go to the next step.

___

#### Compiling the oracle

We can't compile our code right now, because first we have to edit our *truffle-config.js* file.

````javascript
const { apiKey, mnemonic } = require('./secrets.json')
const HDWalletProvider = require('@truffle/hdwallet-provider')

module.exports = {
    networks: {
        kovan: {
            provider: () => {
                return new HDWalletProvider(mnemonic, `https://kovan.infura.io/v3/${apiKey}`)
            },
            network_id: '42',
            gasPrice: 10e9,
            skipDryRun: true,
        },
    },
    compilers: {
        solc: {
            version: '0.6.7',
        },
    },
}
````

As you see, we also need to create a file called *secrets.json* in the same directory:

````json
{
    "apiKey" : "<your Infura project ID>",
    "mnemonic" : "<your mnemonic>"
}
````

You have to execute ```npx mnemonics``` and paste the result in the place of ```<your mnemonic>```.

To be able to compile we need one khmmm... two more things:

```npm install --save @truffle/hdwallet-provider @chainlink/contracts```

Now you can execute ```truffle compile```.

___

### Migrating the oracle to the test network

Before migrating our oracle, let's create a file called *2_deploy_oracle.js* in the *migrations* folder.

If you copied your files from the first part of the tutorial, you can also use the file called *2_deploy_contracts.js*.

Select and delete the content of the file and paste the following:

````javascript
let MyOracle = artifacts.require("MyOracle")

module.exports = function(deployer) {
    deployer.deploy(MyOracle)
}
````

___

### Deploying the oracle

Let's make sure your *index.js* and *index.html* files look exactly the same as [*here*](#deploying-our-dapp).

Open *index.js* and rename *myContractArtifact* to *myOracleArtifact*, also modify the value so that it points to *../../build/contracts/MyOracle.json*.

Replace the *start* function with the following code:

````javascript
start: async function() {
    const { web3 } = this

    try {
        this.meta = new web3.eth.Contract(
            myOracleArtifact.abi,
            "<put the address that you get at the migration step here>",
        )

        // get accounts
        const accounts = await web3.eth.getAccounts()
        this.account = accounts[0]

        const price = await this.meta.methods.getLatestPrice().call()
        document.getElementById("message").innerHTML = (price / 100000000).toFixed(2) + '$'
    } catch (error) {
        console.error(`Could not connect to contract or chain: ${error}`)
    }
}
````

Try executing ```npx truffle migrate --network kovan```.

It will fail, but you will get the contract address for *MyOracle*.
Copy it and send 0.2 ETH from your test account to this address.

Now execute ```npx truffle migrate --network kovan```.

This time it will work as expected.

To let us call the functions of the deployed contract we have to send 2 LINK to the address of the contract.

To see if we did eveything in the right way, we can open our DApp in the browser:

Execute ```npm run dev``` and open this link [http://localhost:8080](http://localhost:8080).

Congratulations! We finished our basic DApp which can fetch real world data from an oracle.

___

## Useful links

[What is Ethereum?](https://academy.binance.com/en/articles/what-is-ethereum)  
[Introduction to solidity](https://solidity.readthedocs.io/en/v0.7.1/introduction-to-smart-contracts.html)  
[Solidity cheatsheet](https://manojpramesh.github.io/solidity-cheatsheet/)  
[Contracts documentation](https://solidity.readthedocs.io/en/v0.4.21/contracts.html#:~:text=Contracts%20in%20Solidity%20are%20similar,that%20can%20modify%20these%20variables.)  
[CryptoZombies courses](https://cryptozombies.io/en/course/)  
[How to set up Truffle](https://www.trufflesuite.com/docs/truffle/reference/configuration#teamsDocs)  
[How to deploy a DApp using Truffle](https://medium.com/openberry/deploying-smart-contracts-with-truffle-1c056b452cde)  
[DeFi (Decentralized Finance)](https://academy.binance.com/en/articles/the-complete-beginners-guide-to-decentralized-finance-defi)  
[What the hell is ERC20?](https://docs.openzeppelin.com/contracts/3.x/api/token/erc20)  
[How to create an own ERC20 token?](https://solidity-by-example.org/0.6/app/erc20/)  
[What is an oracle?](https://academy.binance.com/en/articles/blockchain-oracles-explained)  
[Creating a simple oracle](https://medium.com/coinmonks/how-to-create-a-dapp-using-truffle-oraclize-ethereum-bridge-and-webpack-9cb84b8f6bcb)  
[ChainLink protocol](https://chain.link/)  
[Truffle HdWallet](https://github.com/trufflesuite/truffle/tree/develop/packages/hdwallet-provider#truffle-usage)  
[Connecting to public test networks](https://docs.openzeppelin.com/learn/connecting-to-public-test-networks)  

___

## [👉 Back to the top 👈](#table-of-contents)
