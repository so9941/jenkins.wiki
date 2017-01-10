When Jenkins requirements grow, this grow will be reflected in the _Jenkins master's architecture_, independently this growth be vertical or horizontal.

* _Vertical growth_ is when a master’s load is increased by having more configured jobs or orchestrating more frequent builds. This may also mean that more teams are depending on that one master.

* _Horizontal growth_ is the creation of additional masters within an organization to accommodate new teams or projects, rather than adding these things to an existing single master.

There are some things that we have to be careful relating with each approach to scaling Jenkins. Here are some things to consider when we are choosing a strategy for scaling a organization's Jenkins instances (this is what official Jenkins recommends): 

<h3> Do you have the resources to run a distributed build system? </h3>
If possible, it is recommended set up dedicated build nodes that run separately from the Jenkins master. This frees up resources for the master to improve its scheduling performance and prevents builds from being able to modify any potentially sensitive data in the master’s $JENKINS_HOME. This also allows for a single master to scale far more vertically than if that master were both the job builder and scheduler.

<h3>Do you have the resources to maintain multiple masters? </h3>
Jenkins masters will require regular plugin updates, semi-monthly core upgrades, and regular backups of configurations and build histories. Security settings and roles will have to be manually configured for each master. Downed masters will require manual restart of the Jenkins master and any jobs that were killed by the outage.

<h3>How mission critical are each team’s projects? </h3>
Consider segregating the most vital projects to separate masters to minimize the impact of a single downed master. Also consider converting any mission-critical project pipelines to Pipeline jobs, which have the ability to survive a master-agent connection interruptions.

<h3>How important is a fast start-up time for your Jenkins instance? </h3>The more jobs a master has configured, the longer it takes to load Jenkins after an upgrade or a crash. The use of folders and views to organize jobs can limit the number of that need to be rendered on start up.

<h1>Why is it necessary scaling Jenkins?</h1>

A Jenkins master can operate by itself both managing the build environment and executing the builds with its own executors and resources. If you stick with this "standalone" configuration you will most likely run out of resources when the number or the load of your projects increase.

To come back up and running with your Jenkins infrastructure you will need to enhance the master (increasing memory, number of CPUs, etc). The time it takes to maintain and upgrade the machine, the master together with all the build environment will be down, the jobs will be stopped and the whole Jenkins infrastructure will be unusable.

Scaling Jenkins in such a scenario would be extremely painful and would introduce many "idle" periods where all the resources assigned to your build environment are useless.

