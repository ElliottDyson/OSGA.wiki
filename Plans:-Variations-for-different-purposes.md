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

## Memory Retrieval and Prioritisation

- Instead of rigidly selecting the most important memory based on a fixed metric, use fuzzy logic to determine the likelihood of a particular memory being retrieved. 
- Base this on factors like emotional weight, relevance to the current situation, and the time since the memory was last accessed.

## Long-Term Memory (LTM)

- LTM stores large chunks of information.
- Each chunk has a fixed maximum size.
- Information within a chunk is ranked by importance.
- When adding new information that exceeds the chunk's size, the least important piece is removed.
- The model can be questioned on the reasoning behind the importance ranking by comparing two pieces of information.
- The model is then asked to agree or disagree with a proposed order of importance.

## Emotional Importance

- Memory retention should be based on emotional significance.
- Prompts should be designed to gauge emotional importance.

## Information Chunks in LTM

- Besides having a fixed size for information within a chunk, there's a fixed number of chunks.
- Chunks can be statistically weighted based on usage frequency and last access time.

## External Stimuli Processing

- When the LLM encounters new external stimuli (e.g., rain), use fuzzy logic to determine its effect on decisions or memories.
- For example, in response to rain: 70% chance of prioritising rain-related memories and a 30% chance of focusing on something else.

## Biases

- Humans have inherent biases. Introducing these using fuzzy logic can make the LLM's decisions more human-like.
- For instance, a bias towards happy memories might mean they are more likely to be selected, but it's not a certainty.

## Short-Term Memory (STM)

- STM, like conversations, can be represented as a live-updating normal distribution of recent memories.
- When STM reaches its context limit, a normal distribution determines which information to discard.
- Visual and auditory inputs are added directly to STM.
- Inputs not in view or recurring are heavily weighted for removal after 5 events.
- Each sensory input is ranked by the model from 1-10 based on its importance.

## Action Decisions

- When deciding on an action in response to a stimulus, use fuzzy logic to determine a range of possible actions.

## Prompting Method

### Method 1

1. **System Prompt:** Provides basic character details.
2. **Main Prompt:** Offers a list of memory topics to "recall" and recent STM managed by the normal distribution system.
3. The model retrieves a memory based on user selection.
4. The model then responds to another simulated character or navigates through a series of location-based prompts leading to an action decision.
5. Each STM addition triggers a review process.

## Dream Simulation

### Actual Simulation

- Get an LLM to write a dream or story based on the day's events or recent memories. This represents the LLM's internal processing.

### Memory Consolidation

- The LLM reviews, consolidates, and possibly discards or down-prioritises certain memories during this phase. This is where actual memory adjustments take place.

## Fuzzy Logic in Conversation Relevance

- After each chunk of conversation or information intake, ask the LLM to rate the relevance of its memories to the current context on a scale from 1-10.
- Use keyword matching to automatically determine relevance by checking the overlap between the conversation and stored memories.
- Optionally, use embeddings to measure semantic similarity between the current conversation and memories.

## Other Factors for Fuzzy Logic

- Older memories might be less prioritized unless they're highly relevant or emotionally charged.
- Memories accessed frequently could have a higher priority.
- External stimuli, like weather, can influence decision-making. E.g., rainy conditions might prioritize rain-related memories.
- Memories with high emotional scores might be more resistant to decay.

## Deriving and Weighting Components in Fuzzy Logic

- Base components on the goals of your simulation. If mirroring human cognition is the aim, use cognitive science literature as a guide.
- Start with equal weights and adjust based on observation and feedback.

## Additional Notes

- A dynamic ratio approach can be used based on context (problem-solving, reflective, learning).
- Rule-based systems can be used for sorting memory importance.
- A function blending normal distribution with a negative linear gradient might be useful for STM decay.
- &nbsp;&nbsp;&nbsp;&nbsp;Probability for removal = \( e^{-\alpha x^2} - \beta x \)
- &nbsp;&nbsp;&nbsp;&nbsp;\( \alpha \) is the spread of normal distributivity, \( \beta \) is the decay rate, and \( x \) represents the position in the sequence (0 being the oldest/earliest piece of information). Start with 0.5 for \( \alpha \) and \( \beta \); we can adjust from there.
- Regular memory reviews can be batched for computational efficiency.
- Dream simulations can be used for memory consolidation.
- Fuzzy logic can be incorporated for more nuanced decision-making.
- Relevancy to the current conversation is crucial for prioritising memories.

# Look at integrating techniques from Dynalang:

https://github.com/jlin816/dynalang