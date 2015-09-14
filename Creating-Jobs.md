Total Economy gives users the ability to not only edit every aspect of the default jobs, but also make completely new jobs.

### Job Name ###
The first thing that is needed to create your own job is the name of your job. The job name is then followed with opening and closing curly braces({}). This looks something like this:

    JobName {

    }

### Job Actions ###
Each job can contain one or more actions that will reward the player experience and money. The actions that can be used include:

    break (Checks for when a player breaks a block)
    place (Checks for when a player places a block)

Each action must end with opening and closing curly braces. Example:

    JobName {
        break {
        
        }
        place {

        }
    }

As stated above, you can have as many actions as you want for your job or just a single action.