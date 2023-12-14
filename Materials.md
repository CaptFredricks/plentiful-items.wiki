## Salt

**Salt** is used for crafting certain food items, such as butter and cheese. It drops when [halite](../wiki/Building-Blocks#halite) is mined.

| Item ID | Stack size | Texture | Added |
| ------- | ---------- | :-----: | ----- |
| salt    | 64         | ![salt][salt] | 1.0 |

[salt]: ../raw/master/src/main/resources/assets/plentifulitems/textures/item/salt.png "Salt"

### Crafting

#### As an ingredient

```
.: BUTTER :.

Requires: 1 milk bucket + 1 salt
Result: 3 butter
```

```
.: CHEESE :.

Requires: 2 milk buckets + 2 salt
Result: 2 cheese
```

## Steel Ingot

The **steel ingot** is an essential material for upgrading iron tools and weapons to steel ones, and is also used to make [blocks of steel](../wiki/Building-Blocks#block-of-steel) and [reinforced crates](../wiki/Decoration-Blocks#reinforced-crate).

| Item ID     | Stack size | Texture | Added |
| ----------- | ---------- | :-----: | ----- |
| steel_ingot | 64         | ![steel ingot][steel_ingot] | 1.0 |

[steel_ingot]: ../raw/master/src/main/resources/assets/plentifulitems/textures/item/steel_ingot.png "Steel ingot"

### Crafting

#### As a recipe

```
Requires: 1 block of steel
Result: 9 steel ingots
```

#### As an ingredient

```
.: BLOCK OF STEEL :.

Requires: 9 steel ingots
Result: 1 block of steel
```

### Smelting

Steel ingots are smelted from iron ingots either in a furnace or blast furnace.

### Smithing

Steel ingots can be used to upgrade any iron tool, weapon, or armor to steel. Steel items have similar damage and speed values to iron, but they have significantly higher durability.

## Steel Rivet

The **steel rivet** is used to craft [reinforced crates](../wiki/Decoration-Blocks#reinforced-crate).

| Item ID     | Stack size | Texture | Added |
| ----------- | ---------- | :-----: | ----- |
| steel_rivet | 64         | ![steel rivet][steel_rivet] | 1.0 |

[steel_rivet]: ../raw/master/src/main/resources/assets/plentifulitems/textures/item/steel_rivet.png "Steel rivet"

### Crafting

#### As a recipe

```
Requires: 4 steel ingots
Result: 4 steel rivets

Pattern:
# #
# #

# => steel ingot
```

#### As an ingredient

```
.: REINFORCED CRATE :.

Requires: 1 crate + 4 steel ingots + 4 steel rivets
Result: 1 reinforced crate

Pattern:
I R I
R C R
I R I

C => crate
I => steel ingot
R => steel rivet
```