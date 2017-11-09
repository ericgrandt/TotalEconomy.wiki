The `jobs.conf` file contains job information and settings. Custom jobs can be added and default jobs can be changed or removed.

## Settings

`salarydelay` - How often salaries are paid out in seconds.

## Job Requirements

Jobs can have optional requirements that must be met before a player can become a job. These requirements include being a certain level in a job and/or having a set permission.

To make it a requirement to be a certain level in a job, change the `job` and `level` nodes:

```
farmer {
    require {
        job="miner"
        level=10
        permission="totaleconomy.job.farmer"
    }
    ...
}
```

The above snippet makes it a requirement to be level `10` in the `Miner` job, as well as have the `totaleconomy.job.farmer` permission before being able to become a `Farmer`.

To disable job requirements:

```
farmer {
    require {
        job=""
        level=0
        permission=""
    }
    ...
}
```

## Job Salary

Each job has a salary node that determines the amount of money that is paid to a player every 300 seconds by default. The time between salary payouts can be changed by setting the value of the `salarydelay` node to a different value.

## Job Sets

Each job has a list of sets that contain items that reward experience and money when an action is complete. More information on sets can be found on the [Job Sets](https://github.com/Erigitic/TotalEconomy/wiki/Job-Sets) wiki page.