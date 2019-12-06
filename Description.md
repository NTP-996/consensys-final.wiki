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

## Project Requirements 

The project requirements are described below.
To see how to test the project for the required functionality, see `user_stories.md`

*** 

# Project Requirements

## User Interface Requirements:
- [] Run the app on a dev server locally for testing/grading
	- See `Running the Project` below. 
- [] You should be able to visit a URL and interact with the application
	- The application will be at `http://localhost:3000/`
- [] App recognizes current account
- [] Sign transactions using MetaMask
	- Once MetaMask is configured to the application network (`localhost:8545`), users can interact with it using MetaMask
- [] Contract state is updated
	- [] Update reflected in UI
		- See `user_stories.md`. Updates require refreshing the page.  
 
## Test Requirements:
- [] Write 5 tests for each contract you wrote
	- Most tests were written in Javascript, for flexibility
	- [] Solidity 
		- See `/test/TestMarketplace.sol` and `/test/TestStores.sol`
	- [] JavaScript
		- See `/test/marketplace.js` and `/test/stores.js`
- [ ] Explain why you wrote those tests
	- See `testing_rationale.md`
- [ ] Tests run with truffle test
	- Yes. See `Testing` under `Running the Project`
 
## Design Pattern Requirements:
- [ ] Implement emergency stop
	- Both `Stores.sol` and `Marketplace.sol` implement the `Pausable` library from Zeppelin. 
	- Functionality is tested at the end of `marketplace.js` and `stores.js`
- [ ] What other design patterns have you used / not used?
	- See `design_pattern_desicions.md`
 
## Security Tools / Common Attacks :
- [ ] Explain what measures you’ve taken to ensure that your contracts are not susceptible to common attacks
	- See `avoiding_common_attacks.md`

## Other
- [ ] Use a library (via EthPM)
	- The `zeppelin` library is used (installed under `/installed_contracts/zeppelin`)
- [ ] Smart Contract code should be commented according to the specs in [the documentation](https://solidity.readthedocs.io/en/v0.4.21/layout-of-source-files.html#comments)
	- See `Marketplace.sol` and `Stores.sol` 

## [TODO] Stretch Requirement
- [ ] Deploy on a test net 
	- See `deployed_addresses.txt`
- [ ] Integrate with an additional service, for example:
	- [ ] IPFS
	- [ ] uPort
	- [ ] Ethereum Name Service
	- [ ] Oracle

## Full Requirements Document 

Additional information about the project can be found [here](https://docs.google.com/document/d/12dsvTYtXdjecSX089rx9jO71_CTVfsseVu3ZUumHX2E/edit).

