The totaleconomy.conf file contains information on what features are enabled/disabled as well as the starting balance for new players and the currency symbol.

## Default Config ##

    currency-plural=Dollars
    currency-singular=Dollar
    database {
        enable=false
        password="[PASSWORD]"
        url="jdbc:mysql://[URL]:[PORT]/"
        user="[USERNAME]"
    }
    features {
        jobs {
            enable=true
            notifications=true
            permissions=false
            salary=true
        }
        moneycap {
            amount=10000000
            enable=false
        }
    }
    startbalance=100
    symbol="$"


## Enabling/Disabling Features ##

Everything inside of:

    features {
        ...
    }

Corresponds to a feature of Total Economy. Each individual feature can be disabled by changing the value of the variable to false and re-enabled by changing the value back to true.

## Starting Balance ##

The starting balance, represented by "startbalance" in the config, is used in order to set the default starting balance for brand new players to your server. The starting balance can be changed by replacing the 100 in "startbalance=100" with whatever value you would like.

## Currency Symbol ##

The currency symbol, represented by "symbol" in the config, represents the currency type. This symbol will be displayed before the player's total balance.