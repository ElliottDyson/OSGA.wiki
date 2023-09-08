# A parallelised agent version:

Currently, all agents run in series, whether it be their plans, their actions or anything else, it currently operates with 1 LLM instance for all generative_agents. For the parallelised agent version, there will be an LLM per generative_agent, for simplicity, we will rename the 'main' folder to 'main_serial' and create a new instance in a folder named 'main_parallel'.

For operations such as player-to-NPC interactions we require reactions to be as close to real-time as possible, processing reactions one after another is not a good way of going about that.

For multi-NPC conversations, where we have the new format of iterative replies (the LLM is generating a reply for a generative_agent at a time, rather than writing it as a script/story), there would be the issue of who talks next... 

With parallelised agents, we would be able to complete this on a generation-time basis (longer prompt contexts and longer answers take longer to process/generate, this would directly mimic a longer "thinking" time that would happen in typical conversations).
The quickest LLM to provide a reply is awarded the reply, the new prompt for each LLM persona then reflects this.

For the persona that replied, it will simply be labelled as:
|You replied with: "..."|

For other LLM personas it would first state:
|You were originally thinking to reply with: "..."|

Followed by:
However |Agent Name Here| replied with |"..."| first.
How do you wish to reply?

There would then be a control parameter for how many "thoughts" the LLM should retain within a conversation. If the "thought" limit is reached, things that weren't able to be said in time start to become removed. Weighting for removal should be not fully random, but of a normal type distribution, this represents the human remembering process of remembering the start and most recent components of a conversation the most clearly.