Job sets are related sets of actions and items with experience and money rewards. For example, a default job set for mobs looks like:

```
mobs {
    kill {
        creeper {
            exp="10"
            money="1.00"
        }
        skeleton {
            exp="10"
            money="1.00"
        }
        spider {
            exp="10"
            money="1.00"
        }
        zombie {
            exp="10"
            money="1.00"
        }
    }
}
```

The name of the above set is `mobs` and contains a `kill` action. Within the `kill` action there are different mobs each with an exp and money value that will reward a player when, in this case, a player kills a mob.

## Creating Custom Sets

Custom sets can be created for use within jobs following the steps below:

1. Give the set a name:

```
myset {

}
```

2. Add in any actions you'd like from the list below:  
`break` - Breaking blocks  
`place` - Placing blocks  
`kill` - Killing mobs  
`catch` - Catching fish  

```
myset {
    break {

    }
    place {

    }
}
```

3. Add items/blocks/mobs to the actions:

```
myset {
    break {
        "minecraft:log" {

        }
        "minecraft:coal_ore" {

        }
    }
    place {
        "minecraft:sapling" {

        }
    }
}
```

4. Lastly, add the exp and money values:

```
myset {
    break {
        "minecraft:log" {
            exp="10"
            money="0.50"
        }
        "minecraft:coal_ore" {
            exp="25"
            money="2.00"
        }
    }
    place {
        "minecraft:sapling" {
            exp="1"
            money="0.01"
        }
    }
}
```

Once you have your newly created set all made, you can use it in your own custom jobs or add it to one of the existing jobs.