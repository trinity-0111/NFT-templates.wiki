`SimpleNFT` is a simple NFT Solidity smart contract. 

## Features
* Max total supply (set at the time of deployment)
* Incremental pricing after each mint
* Updatable Base URI (by owner of contract only)
* Updatable price incremental size (by owner of contract only)

## Deployment
Deploy script can be found here. Modify values as necessary, run the following command will deploy to ropsten.

* `npx hardhat run scripts/SimpleNFT-deploy.ts --network ropsten`