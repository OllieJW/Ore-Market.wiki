### GUIs are very customisable in OreMarket! Here are a few types of items you can use.

## Standard market item:
```
items:
  0:                                -- Slot
    item: DIAMOND                   -- Material
    name: '&bDiamond Ore'           -- Item Name
    lore:                           -- Lore line(s)
      - '&aValue: $[value]'         -- l1
      - '&aOriginal: $[cost]'       -- l2
      - '&aStock: [stock]'          -- l3
      - '&aChange: [percent]%'      -- l4
      - '&7Right-Click to buy'      -- l5
      - '&7Left-Click to sell'      -- l6
    cost: 1000                      -- Original cost of ore
    value: 1000                     -- Current cost of ore
    stock: 100                      -- Amount in stock
```
## Close item
```
  0:                                -- Slot
    item: BARRIER                   -- Material
    name: '&cClose'                 -- Name
    lore:                           -- Lore line(s)
      - '&cClose GUI'               -- l1
    commands:                       -- Commands
      - '[close]'                   -- Built in command to close inventory
    hide: true                      -- Hidden from chat updates
```
## Command Item
```
  0:                                -- Slot
    item: PAPER                     -- Material
    name: '&aBalance'               -- Name
    lore:                           -- Lore line(s)
      - '&a$[balance]'              -- l1
    commands:                       -- Commands
      - '[msg] Balance: [balance]'  -- Built in message command. You can add any console command here
    hide: true                      -- Hidden from chat updates
``` 
## Filler Item
```
  0:                                -- Slot
    item: PINK_STAINED_GLASS_PANE   -- Material
    name: ''                        -- Name (Blank)
    hide: true                      -- Hidden from chat updates
```

