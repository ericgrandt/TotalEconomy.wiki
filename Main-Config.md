The `totaleconomy.conf` file is the main configuration file for Total Economy. Features can be enabled/disabled from within, currency settings can be changed, database information can be set, and the save interval can be changed.

## Enabling/Disabling Features

Total Economy's features can be enabled/disabled to best suit the needs of your server. This can all be done from within the main configuration file. Everything within the code block below corresponds to a feature in Total Economy.

```
features {
    ...
}
```

These features can easily be disabled by setting the value to false, or enabled by setting the value to true.

## Currency Settings

Currency settings can be found within the currency block:

```
currency {
    ...
}
```

The settings that can be changed for each currency include:

`currency-plural` - The plural form of the currency name (e.g. Dollars)  
`currency-singular` - The singular form of the currency name (e.g. Dollar)  
`default` - Sets whether this currency is the default  
`prefix-symbol` - Determines the location of the currency symbol. If true the symbol will be displayed to the left of the currency ($100). If false the symbol will be displayed to the right of the currency (100$).  
`startbalance` - The starting balance for the currency  
`symbol` - The currencies symbol (e.g. $)  
`transferable` - Whether this currency can be transfered to other players or not

## Save Interval

Total Economy saves the account configuration file every 30 seconds by default instead of saving changes immediately. To disable this and go back to saving the account configuration file as soon as changes are made, the value stored in `save-interval` can be set to 0.

## Database Settings

By default, database support is disabled and all accounts will be stored within the accounts configuration file. Database settings can be found within the database block:

```
database {
    enable=false
    user=""
    password=""
    url="mysql://[URL]:[PORT]/[DATABASE]"
}
```

Database settings include:

`enable` - Set to true to enable database support or false to disable it  
`user` - The database username  
`password` - The database password  
`url` - The url of the database including the SQL system (MySQL, Postgres, etc.), by default set to mysql, the url of the database, the port number, and the name of the database.

**Be sure the create the database before starting the server**