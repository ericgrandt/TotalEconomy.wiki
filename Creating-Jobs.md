Total Economy gives users the ability to not only edit every aspect of the default jobs, but also make completely new jobs.

### Job Name ###
The first thing that is needed to create your own job is the name of your job. The job name is then followed with opening and closing curly braces({}). This looks something like this:

    JobName {

    }

### Job Settings ###
There are a few settings that MUST be included within the opening and closing curly brace of your job. These settings are:

    disablesalary (true = salary is disabled, false = salary is enabled)
    permission (totaleconomy.job.[jobname]) (Replace [jobname] with your lowercase job name)
    salary (Value representing the jobs salary)

Example:
    
    JobName {
        disablesalary=false
        permission="totaleconomy.job.jobname"
        salary=20
    }

### Job Actions ###
The next thing that is needed is one or more actions that will reward the player with experience and money. The actions that can be used include:

    break (Checks for when a player breaks a block)
    place (Checks for when a player places a block)

Each action must end with opening and closing curly braces. Example:

    JobName {
        break {
        
        }
        place {

        }
        disablesalary=false
        permission="totaleconomy.job.jobname"
        salary=20
    }

As stated above, you can have as many actions as you want for your job or just a single action.

### Rewardables ###
The last thing that is needed in order to make your own custom job are objects that will reward the player with experience and money. These objects can be blocks or mobs. These objects must be placed in the corresponding action. Example:

    JobName {
        break {
            iron_ore {
            }
        }
        place {

        }
        disablesalary=false
        permission="totaleconomy.job.jobname"
        salary=20
    }