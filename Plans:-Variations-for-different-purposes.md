# A parallelised agent version:

Currently, all agents run in series, whether it be their plans, their actions or anything else, it currently operates with 1 LLM instance for all generative_agents. For the parallelised agent version, there will be an LLM per generative_agent, for simplicity, we will rename the 'main' folder to 'main_serial' and create a new instance in a folder named 'main_parallel'.

For operations such as player-to-NPC interactions we require reactions to be as close to real-time as possible, processing reactions one after another is not a good way of going about that.

For multi-NPC conversations, where we have the new format of iterative replies (the LLM is generating a reply for a generative_agent at a time, rather than writing it as a script/story), there would be the issue of who talks next... 

With parallelised agents, we would be able to complete this on a generation-time basis (longer prompt contexts and longer answers take longer to process/generate, this would directly mimic a longer "thinking" time that would happen in typical conversations).
The quickest LLM to provide a reply is awarded the reply, the new prompt for each LLM persona then reflects this.

For the persona that replied, it will simply be labelled as:
|You replied with: "..."|

For other LLM personas, it would first state:
|You were originally thinking to reply with: "..."|

Followed by:
However |Agent Name Here| replied with |"..."| first.
How do you wish to reply?

There would then be a control parameter for how many "thoughts" the LLM should retain within a conversation. If the "thought" limit is reached, things that weren't able to be said in time start to become removed. Weighting for removal should be not fully random, but of a normal type distribution, this represents the human remembering process of remembering the start and most recent components of a conversation the most clearly.

# Mimicking Consciousness Better

## Memory and Context Size

- Memory is determined by the maximum context size desired for processing.
- The context comprises:
  - The number of chunks available for memory retrieval.
  - The length of information within each chunk.
  
## Conversational Memory

- Conversations require a mix of recent memory and a chunk (or list of chunks) from long-term memory.
- The ideal ratio between recent and long-term memory is yet to be determined.

## Long-Term Memory (LTM)

- LTM stores large chunks of information.
- Each chunk has a fixed maximum size.
- Information within a chunk is ranked by importance.
- When adding new information that exceeds the chunk's size, the least important piece is removed.
- The model can be questioned on the reasoning behind the importance ranking by comparing two pieces of information. (Getting an LLM to output reasoning is known to increase model output quality)
- The model is then asked to agree or disagree with a proposed order of importance.

## Emotional Importance

- Memory retention should be based on emotional significance.
- Prompts should be designed to gauge emotional importance.

## Information Chunks in LTM

- Besides having a fixed size for information within a chunk, there's a fixed number of chunks.
- Chunks can be statistically weighted based on usage frequency and last access time.

## Short-Term Memory (STM)

- STM, like conversations, can be represented as a live-updating normal distribution of recent memories.
- When STM reaches its context limit, a normal distribution determines which information to discard.
- Visual and auditory inputs are added directly to STM.
- Inputs not in view or recurring are heavily weighted for removal after 5 events.
- Each sensory input is ranked by the model from 1-10 based on its importance.

## Prompting Method

### Method 1

1. **System Prompt:** Provides basic character details.
2. **Main Prompt:** Offers a list of memory topics to "recall" and recent STM managed by the normal distribution system.
3. The model retrieves a memory based on user selection.
4. The model then responds to another simulated character or navigates through a series of location-based prompts leading to an action decision.
5. Each STM addition triggers a review process.

## Additional Notes

- A dynamic ratio approach can be used based on context (problem-solving, reflective, learning).
- Rule-based systems can be used for sorting memory importance if reinforcement learning is resource-intensive.
- A function blending normal distribution with a negative linear gradient might be useful for STM decay.
- Regular memory reviews can be batched for computational efficiency.
- Dream simulations can be used for memory consolidation.
- Fuzzy logic can be incorporated for more nuanced decision-making.
- Relevancy to the current conversation is crucial for prioritising memories.