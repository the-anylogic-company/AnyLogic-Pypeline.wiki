## Advanced usage

## JSON
* toJson(Object object[, boolean prettyPrint])
  * Converts the specified object (anything) to a JSON string.
  * If the optional boolean is true, it will output the string with newlines/spaces (human-readable). If false or not provided, the output will be on one line.
  * For agents/populations, variables, SD objects, and analytic objects are outputted; shapes, controls, and space markups are not included.
* fromJson(String json, Class clazz)
  * Returns the object of the specified class.
  * Only applicable to non-agent/population types.
* fromAgentJson(String json, Class agentClazz, Agent anyAgent)
  * Returns an agent of the type "agentClazz"
  * The third argument can be _literally_ any active agent; it is needed to "start" the converted agent (think similar to kindling)
* fromAgentJson(String json, Class agentClazz, AgentArrayList population)
  * Converts the agent then adds them to the specified (existing) population inside of the owner agent.
  * Returns nothing.
* fromPopulationJson(String json, Class agentClazz, Agent anyAgent)
  * Returns an arraylist of agents type "agentClazz"; 
  * The third argument can be _literally_ any active agent; it is needed to "start" the agents in the population (think similar to kindling)
* fromPopulationJson(String json, Class agentClazz, AgentArrayList population)
  * Converts the agents in the provided json array, then adds them to the specified (existing) population.
  * Returns nothing.

***

### Elaboration on the "from" JSON functions

When you're wanting to create a "live" agent (or agents) from a JSON string, the specific choice of function will depend on your usage. 

Before deciding this though, first validate the JSON format is correct. In JSON, individual agents are to be represented by a dictionary, with parameter names as keys and the parameter values as the values; omitted parameters will be assigned to default values and unmatched parameters will print a one-time warning to the runtime console. Agent populations are represented by a list, with each element as a dictionary (representing an agent in that population).

Note 1: If any parameter types have units (e.g., Rate, Time), the JSON values will represent whatever units the parameter's default is. 

Note 2: If any parameter types are intended to be a list, your agent's parameter will **need** to use a non-primitive List class (e.g., ArrayList); i.e., primitive arrays are not (currently) supported. For example, the agent's parameter will need to use `ArrayList<Double>` as opposed to `double[]`.

Your decision between `fromAgentJSON` and `fromPopulationJSON` will then be dependent on whether your JSON is a dictionary or list-of-dictionaries (respectively).

Both functions and their variants share the first two arguments:

1. Your JSON (a String)
2. The Java class of the agent type (in the format `TYPENAME.class`; e.g., `Worker.class`)

The third argument will depend on your intended usage of the newly created agent(s).
* If you want the agent(s) returned as an object in your code, pass in _any_ agent. This is needed to "start" the agent(s); internally, it's used to call the `createAndStart` function (as described [in this AnyLogic help article](https://anylogic.help/api/com/anylogic/engine/Agent.html#createandstart)). 
  - This is useful when you have a global variable for a single agent (used so that it persists outside the code block), or if you only needed the converted agent in the context of the single code block.
  - Note that while this argument is _technically_ optional, if you omit it or pass `null`, the agent won't get added to the underlying Engine or be able to be meaningfully interacted with.
* If you want the agent to be automatically incorporated into an existing population, pass in the name of the desired population. In this case, nothing will be returned from the function.

#### Example use cases

Say we have a Worker agent type with parameters of various types (as shown in the image below).

![image](https://user-images.githubusercontent.com/40703071/159091901-0d4945aa-2c96-4e09-be97-35d8ed97ddcc.png)

Our model assets consists of one JSON file for the boss of our company and another JSON file with a list of employees. In our model - namely, our Main agent - we might want to keep the boss separated from our workers (let's pretend that's important for the model logic). To do this, we'll use a variable and an agent population as the intended eventual destinations for our converted agents. Samples of the files and model objects can be seen in the image below.

![image](https://user-images.githubusercontent.com/40703071/159092844-440a2d4e-370f-481d-b08e-cca920dff615.png)

By using the [Text File object](https://anylogic.help/anylogic/connectivity/text-file.html), we can easily read the text context from both of these files and store the content in two String variables: `jsonTextBoss` and `jsonTextEmps`.

In a desirable location (e.g., the "On startup" code of our Main agent), we can now update the `boss` variable with the converted agent from the `anyAgent` variant of `fromAgentJson` and load the employees into the population via the `population` variant of `fromPopulationJson`:

```java
// Assign the variable with the converted agent
boss = pyCommunicator.fromAgentJson(jsonTextBoss, // JSON text 
				    Worker.class, // object type
				    this); // referring to the Main agent
			      
// Load JSON for employee list directly into the population
pyCommunicator.fromPopulationJson(jsonTextEmps, // JSON text
				  Worker.class, // individual's class
				  employees); // target population
```

One use case of the "other" version of `fromAgentJson` (where the population is the last argument) is if we later had additional JSON - possibly retrieved from other files or even web requests - that represented an individual employee that we wanted to have automatically added to the population.

Additionally, we might use the "other" version of `fromPopulationJson` (where any agent is the last argument) if we only needed an agent list in a limited context. For example, if our Worker agent had a discrete event flowchart inside them for individually processing a Task agent, which would be loaded in batches and distributed to free workers. In this case, since we only need the list of Tasks to pass them into the workers immediately after converting from JSON, there's no reason to use a population.

To play around with a working example extremely similar to the scenario described here, download the following demo: [Demo - From JSON to Agent/Population.zip](https://github.com/t-wolfeadam/AnyLogic-Pypeline/files/8308023/Demo.-.From.JSON.to.Agent-Population.zip) (check the various buttons/objects for comments, which should help explain what's going on).
