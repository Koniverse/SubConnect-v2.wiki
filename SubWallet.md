# @subwallet-connect/subwallet

[Subwallet-Connect](https://w3o-demo.subwallet.app/) and [Web3-Onboard](https://onboard.blocknative.com/) is an open-source, framework-agnostic JavaScript library to onboard users to web3 apps.

### Install

`npm install @subwallet-connect/core @subwallet-connect/subwallet`

## Usage

```typescript
import Onboard from '@subwallet-connect/core'
import SubWalletModule from '@subwallet-connect/subwallet'

// initialize the module
const subWallet= SubWalletModule()

const onboard = Onboard({
  // ... other Onboard options
  wallets: [
    subWallet,
    //... other wallets
  ]
})

const connectedWallets = await onboard.connectWallet()
console.log(connectedWallets)
```
