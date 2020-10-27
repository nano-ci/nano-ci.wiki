Welcome to the nano-ci wiki!

# Overview

nano-ci is based on idea of CI/CD pipelines and stages.

A pipeline is directed graph of stages. A single pipeline may have multiple
starting points and multiple output stages. nano-ci does not place any limits.

A stage is a building block of a pipeline. A stage has concept of **inputs** and
**outputs**. **Inputs** and **Outputs** are values consumed or produced by
stages. An output variable of a stage can be connected to input variable of
another stage.

A stage is defined with a list of jobs - sets of commands configured to build
or deploy source code. Jobs are executed in parallel with the same set of input
variables.
A job produces set of output variables. Output variables from all jobs are
merged together in a one set and published as the stage output.

nano-ci uses agents to run jobs. An agent has defined capabilities, i.e. what
tools and utils are configured with the agent. A job is scheduled to execute
on the agent if and only if agent capabilities match the job requirements.

nano-ci kicks off a stage build by trigger (schedule of incomming hook) or when
the stage input variables change.

Connecting stages' outputs with inputs allow developers to define a complete
CI/CD pipeline that takes changes in source code (or NPM packages, gems, Nuget,
etc.), executes build jobs and propagates updates to downstream components.

Here is a very simple pipeline of an app and supporting library.

![Sample nano-ci pipeline](https://github.com/nano-ci/nano-ci/raw/master/docs/img/sample-nano-ci-pipeline.png)

Library Build & Package stage is triggered when there are new changes in the repo _lib-source_. The stage builds the library, stores package to artifactory, and publishes new version number of the library as stage output.

App Build & Package stage is triggered when there are new changes in the repo _app-source_ **or** when there is a new library package built. The stage takes git changeset hash and the current value of library version, builds the app, and publishes an application package to artifactory.

Email reporter is an optional final stage added to notify developers that the new application package was successfully built and published.