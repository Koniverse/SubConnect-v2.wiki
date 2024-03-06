# @subwallet-connect/ledger-polkadot

## Wallet module for connecting Ledger Substrate hardware wallets to subwallet-connect

### Install

`npm i @subwallet-connect/ledger-polkadot`

### Options


```typescript
type LedgerOptions= {
  filter?: Platform[]
  containerElement?: string
  /**
   * A number that defines the amount of consecutive empty addresses displayed
   * within the Account Select modal. Default is 5
   */
  consecutiveEmptyAccountThreshold?: number
}

```

### Usage

```typescript
import Onboard from '@subwallet-conenct/core'
import ledgerModule from '@subwallet-connect/ledger-polkadot'

const ledger = ledgerModule()

const onboard = Onboard({
  // ... other Onboard options
  wallets: [
    ledger 
    //... other wallets
  ]
})

const connectedWallets = await onboard.connectWallet()
console.log(connectedWallets)
```

### Filtering Platforms

You may decide that on certain platforms you do not want to display this wallet as a selectable option. To do that you can use the `filter` init option which is an array of platforms that you would like this wallet to **not** be displayed to the end user:

```typescript
import Onboard from '@subwallet-connect/core'
import ledgerModule from '@subwallet-connect/ledger-polkadot'

const ledger = ledgerModule ({ filter: ['Safari'] })

const onboard = Onboard({
  // ... other Onboard options
  wallets: [
    ledger 
    //... other wallets
  ]
})

const connectedWallets = await onboard.connectWallet()
console.log(connectedWallets)
```

The following is a list of the platforms that can be filtered:

```typescript
type Platform =
  | 'Windows Phone'
  | 'Windows'
  | 'macOS'
  | 'iOS'
  | 'Android'
  | 'Linux'
  | 'Chrome OS'
  | 'Android Browser'
  | 'Chrome'
  | 'Chromium'
  | 'Firefox'
  | 'Microsoft Edge'
  | 'Opera'
  | 'Safari'
  | 'desktop'
  | 'mobile'
  | 'tablet'
```
