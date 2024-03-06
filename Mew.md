# @subwallet-connect/mew

## (Deprecated) Wallet module for connecting WalletLink to subwallet-connect
_Use [subwallet-connect/mew-wallet](../mew-wallet/README.md)_

## Wallet module for connecting Mew wallet to web3-onboard

### Install

`npm i @subwallet-connect/mew`

## Usage

```typescript
import Onboard from '@subwallet-connectcore'
import mewModule from '@subwallet-connect/mew'

const mew = mewModule()

const onboard = Onboard({
  // ... other Onboard options
  wallets: [
    mew
    //... other wallets
  ]
})

const connectedWallets = await onboard.connectWallet()
console.log(connectedWallets)
```

_NOTE: Currently not building on M1 Macs_
