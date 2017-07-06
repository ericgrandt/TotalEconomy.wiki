Total Economy allows every aspect of jobs to be changed as well as allowing for completely custom jobs to be created. Jobs can be changed and created in the `jobs.conf` file.

Custom jobs can be created using the following steps:

1. The first thing that is needed to create your own job is to name it:
    ```
    CustomJob {

    }
    ```

2. Now that you have the job name, you need to set up optional [requirements](https://github.com/Erigitic/TotalEconomy/wiki/Jobs-Config#job-requirements):

    #### Permission Requirement
    ```
    CustomJob {
        require {
            job=""
            level=0
            permission="totaleconomy.job.customjob"
        }
    }
    ```

    #### Job Requirement
    Require level 10 in the Miner job
    ```
    CustomJob {
        require {
            job="miner"
            level=10
            permission=""
        }
    }
    ```

    #### No Requirements
    ```
    CustomJob {
        require {
            job=""
            level=0
            permission=""
        }
    }
    ```

3. After you've gotten requirements set up, you need to set a salary:
    ```
    CustomJob {
        require {
            job=""
            level=0
            permission=""
        }
        salary=25
    }
    ```

4. Last but not least, add some [sets](https://github.com/Erigitic/TotalEconomy/wiki/Job-Sets):
    ```
    CustomJob {
        require {
            job=""
            level=0
            permission=""
        }
        salary=25
        set=[
            ores,
            mobs
        ]
    }
    ```

Now you have a brand new custom job for you and your players to use.use.