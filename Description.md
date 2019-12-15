# Create an online marketplace that operates on the blockchain.
There are a list of stores on a central marketplace where shoppers can purchase goods posted by the store owners.
 
The central marketplace is managed by a group of administrators. Admins allow store owners to add stores to the marketplace. Store owners can manage their store’s inventory and funds. Shoppers can visit stores and purchase goods that are in stock using cryptocurrency. 
 
User Stories:

An administrator opens the web app. The web app reads the address and identifies that the user is an admin, showing them admin only functions, such as managing store owners. An admin adds an address to the list of approved store owners, so if the owner of that address logs into the app, they have access to the store owner functions.
 
An approved store owner logs into the app. The web app recognizes their address and identifies them as a store owner. They are shown the store owner functions. They can create a new storefront that will be displayed on the marketplace. They can also see the storefronts that they have already created. They can click on a storefront to manage it. They can add/remove products to the storefront or change any of the products’ prices. They can also withdraw any funds that the store has collected from sales.
 
A shopper logs into the app. The web app does not recognize their address so they are shown the generic shopper application. From the main page they can browse all of the storefronts that have been created in the marketplace. Clicking on a storefront will take them to a product page. They can see a list of products offered by the store, including their price and quantity. Shoppers can purchase a product, which will debit their account and send it to the store. The quantity of the item in the store’s inventory will be reduced by the appropriate amount.
 
Here are some suggestions for additional components that your project could include:
* Add functionality that allows store owners to create an auction for an individual item in their store
* Give store owners the option to accept any ERC-20 token
* Deploy your dApp to a testnet
  * Include the deployed contract address so people can interact with it
  * Serve the UI from IPFS or a traditional web server

# Project Requirements

## A project README.md that explains your project
- [ ] What does your project do?
- [ ] How to set it up
- - [ ] Run a local development server
## Your project should be a truffle project

- [ ] All of your contracts should be in a contracts directory
- - [ ] Truffle compile should successfully compile contracts
- [ ] Migration contract and migration scripts should work
- - [ ] Truffle migrate should successfully migrate contracts to a locally running ganache-cli test blockchain on port 8545
- [ ] All tests should be in a tests directory
- - [ ] Running truffle test should migrate contracts and run your tests
- [ ] Smart Contract code should be commented according to the [specs in the documentation](https://solidity.readthedocs.io/en/v0.4.21/layout-of-source-files.html#comments)
- [ ] Create at least 5 tests for each smart contract
- - [ ] Write a sentence or two explaining what the tests are covering, and explain why you wrote those tests
- [ ] A development server to serve the front end interface of the application
- - [ ] It can be something as simple as the [lite-server](https://www.npmjs.com/package/lite-server) used in the truffle pet shop tutorial
- [ ] A document called design_pattern_decisions.md that explains why you chose to use the design patterns that you did.
- [ ] A document called avoiding_common_attacks.md that explains what measures you took to ensure that your contracts are not susceptible to common attacks. (Module 9 Lesson 3)
- [ ] Implement/ use a library or an EthPM package in your project
- - [ ] If your project does not require a library or an EthPM package, demonstrate how you would do that in a contract called LibraryDemo.sol
- [ ] Record your screen as you demo the application, showing and explaining how you included the required components.

## User Interface Requirements:
- [ ] Run the app on a dev server locally for testing/grading
- [ ] You should be able to visit a URL and interact with the application
- - [ ] App recognizes current account
- - [ ] Sign transactions using MetaMask or uPort
- - [ ] Contract state is updated
- - [ ] Update reflected in UI

## Test Requirements:
- [ ] Write 5 tests for each contract you wrote
- - [ ] Solidity or JavaScript
- [ ] Explain why you wrote those tests
- [ ] Tests run with truffle test

## Design Pattern Requirements:
- [ ] Implement a circuit breaker (emergency stop) pattern
- [ ] What other design patterns have you used / not used?
- - [ ] Why did you choose the patterns that you did?
- - [ ] Why not others?

## Security Tools / Common Attacks:
- [ ] Explain what measures you’ve taken to ensure that your contracts are not susceptible to common attacks
 
## Use a library or extend a contract
- [ ] Via EthPM or write your own

## Deploy your smart contract(s) onto one of the test networks. Include a document called deployed_addresses.txt that describes where your contracts live (which testnet and address).
- [ ] Students can optionally verify their source code using etherscan for the appropriate testnet [https://etherscan.io/verifyContract] (https://rinkeby.etherscan.io/verifyContract)
- [ ] Evaluators can check the appropriate testnet etherscan at the provided addresses to verify deployment

## Stretch requirements (for bonus points, not required):
- [ ] IPFS
- - [ ] Users can dynamically upload documents to IPFS that are referenced via their smart contract
- [ ] uPort
- [ ] Ethereum Name Service
- - [ ] A name registered on the ENS resolves to the contract, verifiable on rinkeby.etherscan.io/contract_name
- [ ] Oracle


