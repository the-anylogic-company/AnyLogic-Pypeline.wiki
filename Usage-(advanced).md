## Advanced usage

TODO - expand and provide examples

### JSON
* toJson(Object object[, boolean prettyPrint])
  * Converts the specified object (anything) to a JSON string.
  * If the optional boolean is true, it will output the string with newlines/spaces (human-readable). If false or not provided, the output will be on one line.
  * For agents/populations, variables, SD objects, and analytic objects are outputted; shapes, controls, and space markups are not included.
* fromJson(String json, Class clazz)
  * Returns the object of the specified class.
  * Only applicable to non-agent/population types.
* fromAgentJson(String json, Class agentClazz)
  * Returns an agent of the agent-class.
* fromAgentJson(String json, Class agentClazz, AgentArrayList population)
  * Converts the agent then adds them to the specified (existing) population inside of the owner agent.
  * Returns nothing.
* fromPopulationJson(String json, Class agentClazz, Agent owner)
  * Returns an arraylist of type "agentClazz"; the "owner" is the agent you're calling this from or any valid agent.
* fromPopulationJson(String json, Class agentClazz, AgentArrayList population)
  * Converts the agents in the provided json array, then adds them to the specified (existing) population inside of the owner agent.
  * Returns nothing.