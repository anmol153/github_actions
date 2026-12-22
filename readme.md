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

1. Infra-job Output 

    -- the actions provides some special type of env variables that store the github_actions store the path of the temparory file that will provided by the actions to every step.
    -- >> just have to append the content of the echo to the file 