## Default Config
```
Fisherman {
    catch {
        cod {
            expreward="25"
            pay="50"
        }
        pufferfish {
            expreward="250"
            pay="300"
        }
        salmon {
            expreward="100"
            pay="150"
        }
    }
    disablesalary=false
    permission="totaleconomy.job.fisherman"
    salary=20
}
Lumberjack {
    break {
        leaves {
            expreward="1"
            pay=".01"
        }
        log {
            expreward="10"
            pay="1"
        }
    }
    place {
        sapling {
            expreward="1"
            pay="0.10"
        }
    }
    disablesalary=false
    permission="totaleconomy.job.lumberjack"
    salary=20
}
Miner {
    break {
        "coal_ore" {
            expreward="5"
            pay="0.25"
        }
        "diamond_ore" {
            expreward="100"
            pay="25.00"
        }
        "emerald_ore" {
            expreward="50"
            pay="12.50"
        }
        "gold_ore" {
            expreward="40"
            pay="5.00"
        }
        "iron_ore" {
            expreward="10"
            pay="0.50"
        }
        "lapis_ore" {
            expreward="20"
            pay="4.00"
        }
        "quartz_ore" {
            expreward="5"
            pay="0.15"
        }
        "redstone_ore" {
            expreward="25"
            pay="2.00"
        }
    }
    disablesalary=false
    permission="totaleconomy.job.miner"
    salary=20
}
Unemployed {
    disablesalary=false
    salary=20
}
Warrior {
    kill {
        creeper {
            expreward="10"
            pay="1.00"
        }
        skeleton {
            expreward="10"
            pay="1.00"
        }
        zombie {
            expreward="10"
            pay="1.00"
        }
    }
    disablesalary=false
    permission="totaleconomy.job.warrior"
    salary=10
}
jobs="Miner, Lumberjack, Warrior, Fisherman"
preventJobFarming=false
salarydelay=300

```

## Job Rewards

When a player does something relating to their job, such as breaking or placing blocks, they are given experience towards their current job as well as money. These two values, experience and pay, can be changed for each individual item. As well as that, new items can be added to the job and new jobs can be created. Details on creating new jobs can be found on the [Creating Jobs](https://github.com/Erigitic/TotalEconomy/wiki/Creating-Jobs) page.

## Job Permissions

Some jobs have a permission that can be used to restrict certain jobs to certain groups on your server.

## Salaries

Each job in Total Economy has a set salary that is paid out every 5 minutes by default (Can be changed. See [Job Settings](https://github.com/Erigitic/TotalEconomy/wiki/Jobs-Config#job-settings)). The salary for each individual job can be changed by changing the value of "salary" to a number of your choosing. As well as this, each job can have its salary disabled by changing the value of disablesalary to true.

## Job Settings

The jobs.conf file contains different settings that change the way Jobs work. The current settings include:  

* **jobs**

  This is a comma seperated list of all of the jobs that are available. When creating a job, the name of that new job must be added to this list.  

* **preventjobfarming**

  When set to true, blocks broken that relate to the player's job will not drop, but instead be destroyed. The player will still receive the corresponding money and experience reward.

* **salarydelay**

  This setting determines how often, in seconds, player's salaries are paid out. By default, this setting is set to 300 seconds or 5 minutes.