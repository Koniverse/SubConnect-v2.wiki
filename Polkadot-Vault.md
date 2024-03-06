# @subwallet-connect/subwallet-polkadot

Utilizing the [Web3-Onboard](https://onboard.blocknative.com/)'s evm wallet integration framework, we have constructed and expanded the connectivity mechanism to accommodate extensions designed for SubWallet's substrate accounts. For Polkadot Vault, we have developed a QR code scanning mechanism to execute various interfaces.
For more information on using Polkadot Vault, please refer to the [polkadot.wiki](https://wiki.polkadot.network/docs/polkadot-vault) . Developers can find instructions in the [Polkadot Vault](https://paritytech.github.io/parity-signer/index.html) documentation

### Install

`npm install @subwallet-connect/core @subwallet-connect/polkadot-vault`

## Usage

```typescript
import Onboard from '@subwallet-connect/core'
import PolkadotVaultModule from '@subwallet-connect/polkadot-vault'

// initialize the module
const polkadotVault = PolkadotVaultModule ()

const onboard = Onboard({
  // ... other Onboard options
  wallets: [
    polkadotVault,
    //... other wallets
  ]
})

const connectedWallets = await onboard.connectWallet()
console.log(connectedWallets)
```

For hardware wallets with Substrate support, we will also provide a SubstrateProvider as the provider to implement interfaces, which include the following methods: polkadot_signMessage, polkadot_sendTransaction, polkadot_requestAccounts



