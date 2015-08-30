This config file stores all user information including their balance, their current job, job stats, aswell as different settings such as whether or not job notifications are turned on.

## Example Config ##

    "[UUID]" {
        balance="100.24"
        job=Miner
        jobnotifications=false
        jobstats {
            MinerExp = 20
            MinerLevel = 2
        }
    }