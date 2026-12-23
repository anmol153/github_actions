1.  Validate 
    -- Lint
    -- Test
    -- Static analysis
2.  Build
    -- Executable
    -- Container
4.  Deploy
    -- push based deploys
5.  Repo automations
    -- stale repoys
    -- dependency updations

Why yes ? 
--  Your code is already on the github
--  Minimal barrier to entry
--  Expansive public marketplace 
--  Market leader
 
But 
-- Limited analystics/observeability  
-- less powerful  pipeline reuse primitives     


1. Github event triggers workflows -- event can be branch modify , pr , dependencies updation etc.
2. workflow are the yaml  files and have one more job each job will have one or more step and these job and step are in order,**/Taskfile.{yml,yaml}
3. runner are the external server that executes that jobs.


-- Workflow can be used as dag graph by using the need called as dependencies,

-- Environment Variable can be scoped to :
1. Workflow
2. Step
3. Job 

-- Passing variables

1. Intra-job Output 

    -- the actions provides some special type of env variables that store the github_actions store the path of the temparory file that will provided by the actions to every step.
    -- >> just have to append the content of the echo to the file 

2. Intra_job env
    -- in this we can give the variable to the $GITHUB_ENV and it makes that varialbe as an env

3. Inter-job env 
    -- comm b/w two different jobs

-- Secret and variables

1. create a workflow and then put the sec and var in the settings sec and var 

-- Runner Types

1. Github Hosted runner 
2. 3rd party  Hosted runner 
3. Self Hosted 

-- Persistant Storage 

1. artificats gives us the data that will be lived even after the job is done .

-- Cache

1. data is stored in azure remote object storage and capped at 10gb after this steal 



-- GH  Token permission

1. we have different permissions for the gh pr like read and write 