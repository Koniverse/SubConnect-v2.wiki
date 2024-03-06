# @subwallet-connect/subwallet-polkadot

Utilizing the [Web3-Onboard](https://onboard.blocknative.com/)'s evm wallet integration framework, we have constructed and expanded the connectivity mechanism to accommodate extensions designed for SubWallet's substrate accounts.

### Install

`npm install @subwallet-connect/core @subwallet-connect/subwallet-polkadot`

## Usage

```typescript
import Onboard from '@subwallet-connect/core'
import SubWalletModule from '@subwallet-connect/subwallet-polkadot'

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

For Substrate extension wallet types, we will also provide signer and metadata to enable interface implementations. Currently, we do not plan to offer requests via the method for this type of wallet.

```typescript
  export interface WalletModule {
  //...other property
  type : 'evm' | 'substrate'

  signer ?: Signer

  metadata ?: InjectedMetadata
}
```


