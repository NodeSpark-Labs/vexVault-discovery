# VexVault Discovery

Remote JSON directory for the **Explore** tab in VexVault Wallet.

## Raw Endpoint

```
https://raw.githubusercontent.com/NodeSpark-Labs/vexVault-discovery/main/dapps.json
```

## Schema (`dapps.json`)

- `featured`: Highlight banner at the top of Explore (`eyebrow`, `title`, `description`, `category`, `url`, `iconUrl`).
- `categories`: Category filter pills shown below the featured banner.
- `ecosystem`: List of dApps & ecosystem entries:
  - `id`: Unique identifier
  - `name`: Display title
  - `subtitle`: Short one-line description
  - `category`: Must match one of `categories`
  - `url`: External `https://` URL, or internal route (`vexvault://vote`, `vexvault://rex`)
  - `icon`: Built-in icon key (`explorer`, `vote`, `rex`, `resources`, `wallet`, `powerup`)
  - `iconUrl`: Optional remote icon URL (overrides `icon` when set)
