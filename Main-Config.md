## Default Content ##

    features {
        jobs {
            enable=true
            salary=true
        }
        shopkeeper=true
    }
    startbalance=100
    symbol="$"

## Enabling/Disabling Features ##

Everything inside of:

    features {
        ...
    }

Corresponds to a feature of Total Economy. Each individual feature can be disabled by changing the value of the variable to false and re-enabled by changing the value back to true.