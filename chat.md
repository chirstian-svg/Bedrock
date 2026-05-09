client: just a background of project , there is a existing setup of bedrock agent core with an scripting agent which trigger k6 and speedcurve test . the results of test are stored in datadog . now with this requirement i need a RCA agent which pulls the results from datadog compare with the baseline test and if diff found look up github commits for what is change
The project description talks deploying this rca agent to agent runtime and enabling observability feature within bedrock
me:So RCA agent expected to run fully inside Bedrock Agent runtime, or should it orchestrate external services/scripts as well?
client:can you summarize once more what will be the deliverables
me:RCA deployed into Bedrock Agent Runtime
ANd Datadog observability integration with tracing...

GIthub commit/diff correlation for identifyin possible caused
Memory/caching support.
How about these?
Are there right?
Or maybe there anymore that I need delivery?
client:everything is correct but can you tell a little more about datadog observability integration , i did not get that
me:RCA agent would send and consume telemetry data.
For example:
-metrics (latency, errors, performance regressions)

-logs from the agent workflow

-traces/spans for tracking RCA execution flow
These areall using the OpenTelmetry +Datadog integration.
this would aloow the RCA agent to not only analyze Datadog data, but also make the agent itself observable and traceabl inside the monitoring stack.
client:got it
RCA agent will compare k6 and speedcurve data by pulling datadog metrics for current run and if diff is found it does the following :

1. github commits lookup to see what changes caused this
2. metrixs used for comparison is for k6 avg response time , 90 percentile, for speedcurve LCP, FCP and CLS

RCA agent is developed using python
it is deployed on agent runtime
me:Got it, that makes sense now.
Python-based RCA agent will be deployed inside Bedrock Agent Runtime with observability enabled....
client:i will share the existing code base , the agent responsible to starting k6 and speedcurve test on every code push i have written using lambda which calls different tools through mcp gateway
image1.png
my agent to trigger test is in lambda but it is not deployed on agent run time unfortunately but i want to move the new agent to agent runtime so that i can use otel
but both of them needs to be in synchronized bcos after test is run the rca agent should take up
me:Understood.
In that case, the new RCA agent in Bedrock Agent Runtime would need to stay synchronized with the existing Lambda-based test agent.
client:yes if possible we can move both under agent runtime if that is quick
i was thinking if we split RCA agent functionality into two :

1. agent analyze the test results and if diff found
2. another agent does RCA in that way we don’t need to call RCA agent every time
so instead of one RCA agent now One analysis agent and another RCA agent
the scope remains the same just splitting the responsibilities
so you will work in your local and help me to set up later on my personal laptop
may be through screensharing
but you have to use your personal aws possible may be free version
mine also does not cost me much since i am using lamba it is per usage
i have k6 deployed on ecs cluster and lambda is calling speedcurve
me:Using my own AWS account for development/testing is fine initially, and once everything is validated, we can switch deployment/configuration to your environment.
source code(AgentCore Getway folder)
this is all the code base the github-trigger-worker is involked through git hub webhook and a code push is done
this inturn calls planner-agent
thisis the flow
github-trigger-worker --> Planner agent --> Agent core gateway --> all reaming lambdas as Taregts
image2.png
