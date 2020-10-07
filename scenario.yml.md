# scenario.yml

There are two things what you need to understand for Cliboa is "scenario", and "step"

"scenario" represents the entire process and "step" represents individual processes.
Cliboa executes all steps defined in scenario one by one to the end.
In this topic let us guild you how to create scenario for Cloboa.

The first thing you need to do is create a new file named scenario.yml.

As I already mentioned "scenario" stands for the entire process,
which means you must start with "scenario" for the very top of structure.

`scenario`

Under the "scenario",  define "step" to actually will be  executed.
You can define multiple steps, so define them as an array.

`scenario:
  - step: `

You can also give the step a name or comment which is easy to understand what it is.

`scenario:
  - step: execute sample step`


There are some required parameters and optional parameters for each steps.
All steps must define "class" parameter.

`scenario:
  - step: execute sample step
    class: SampleStep
`
Now, the simplest scenario is complete.
This scenario is only to execute SampleStep.

