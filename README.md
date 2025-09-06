# Simple Counter Smart Contract

This is a very basic Foundry project that implements a simple `Counter` smart contract. The purpose of this project is to serve as a hands-on example for learning and testing the fundamentals of smart contract development and deployment using Foundry.

## Project Structure

- **`src/Counter.sol`**: The core smart contract with functions to set and increment a number.
- **`script/Counter.s.sol`**: The script used to deploy the contract.
- **`test/Counter.t.sol`**: The test file for the contract.

## Getting Started

### Prerequisites

- [Foundry](https://getfoundry.sh/): You must have Foundry installed to manage, test, and deploy this project.

### Setup

1.  Clone the repository:
    ```shell
    git clone <your-repo-url>
    cd counter
    ```

2.  Install dependencies:
    ```shell
    forge install
    ```

3.  Create a `.env` file in the root of the project and add the following environment variables. This is required for deploying to a live testnet like Sepolia.

    ```
    SEPOLIA_RPC_URL="<your_sepolia_rpc_url>"
    PRIVATE_KEY="<your_wallet_private_key>"
    ETHERSCAN_API_KEY="<your_etherscan_api_key>"
    ```
    **Note:** Your private key must have a `0x` prefix.

## Usage

### Build

Compile the smart contracts:
```shell
forge build
```

### Test

Run the tests for the `Counter` contract:
```shell
forge test
```

### Deploy

To deploy the `Counter` contract to the Sepolia testnet, run the following command:

```shell
forge script script/Counter.s.sol:CounterScript --rpc-url sepolia --broadcast --verify
```

This command will use the configuration from your `foundry.toml` and the credentials from your `.env` file to deploy the contract and verify it on Etherscan.