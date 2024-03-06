# @subwallet-connect/talisman

Utilizing the [Web3-Onboard](https://onboard.blocknative.com/)'s evm wallet integration framework, we have constructed and expanded the connectivity mechanism to accommodate extensions designed for Talisman's substrate accounts.

### Install

`npm install @subwallet-connect/core @subwallet-connect/talisman`

## Usage

```typescript
import Onboard from '@subwallet-connect/core'
import TalismanModule from '@subwallet-connect/talisman'

// initialize the module
const talisman = TalismanModule ()

const onboard = Onboard({
  // ... other Onboard options
  wallets: [
    talisman,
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


