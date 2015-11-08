Total Economy gives users the ability to not only edit every aspect of the default jobs, but also make completely new jobs.

### Job Name ###
The first thing that is needed to create your own job is the name of your job. The job name is then followed with opening and closing curly braces({}). This looks something like this:

    CustomJob {

    }

### Job Settings ###
There are a few settings that MUST be included within the opening and closing curly brace of your job. These settings are:

    disablesalary (true = salary is disabled, false = salary is enabled)
    permission (totaleconomy.job.[jobname]) (Replace [jobname] with your lowercase job name)
    salary (Value representing the jobs salary)

Example:
    
    CustomJob {
        disablesalary=false
        permission="totaleconomy.job.customjob"
        salary=20
    }

### Job Actions ###
The next thing that is needed is one or more actions that will reward the player with experience and money. The actions that can be used include:

    break (Checks for when a player breaks a block)
    place (Checks for when a player places a block)
    kill (Checks for when a player kills an entity)
    catch (Checks for when a player catches something while fishing)

Each action must end with opening and closing curly braces. Example:

    CustomJob {
        break {
        
        }
        place {

        }
        disablesalary=false
        permission="totaleconomy.job.customjob"
        salary=20
    }

As stated above, you can have as many actions as you want for your job or just a single action.

### Rewardables ###
The next thing that is needed in order to make your own custom job, are objects that will reward the player with experience and money. These objects can be blocks or mobs. These objects must be placed in there corresponding action with an opening and closing curly brace. If you want to have players be rewarded for breaking iron ore and coal ore as well as be rewarded for placing logs, then your config would look something like this:

    CustomJob {
        break {
            iron_ore {

            }
            coal_ore {

            }
        }
        place {
            log {

            }
        }
        disablesalary=false
        permission="totaleconomy.job.customjob"
        salary=20
    }

The last thing that is needed with the rewardables are the variables that determine how much experience and money the player is rewarded with. These two variables are:

    expreward
    pay

Both of these variables take in a string, in other words, the value of the variable must be surrounded by " ". A completed example of your custom job will look something like this:

    CustomJob {
        break {
            iron_ore {
                expreward="20"
                pay="30"
            }
            coal_ore {
                expreward="10"
                pay="10"
            }
        }
        place {
            log {
                expreward="5"
                pay="10"
            }
        }
        disablesalary=false
        permission="totaleconomy.job.customjob"
        salary=20
    }

You now have a job called CustomJob that rewards players for breaking iron ore and coal ore as well as for placing logs. You have also created your own permission for the job, set your job's salary, and set whether or not your job pays out a salary. Now the last thing you have to do is add your job to the list of jobs at the bottom of the jobs configuration file. This will look something like this:

    jobs="Miner, Lumberjack"

After adding your new job to the list, it should look something like this:

    jobs="Miner, Lumberjack, CustomJob"