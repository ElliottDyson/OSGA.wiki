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

# LLM Memory Management

## LTM Refinement Sleep Phase:

### Sleep Initiation
- Trigger the sleep phase at designated intervals or when STM reaches a certain threshold.
- The LLM becomes non-interactive, not processing new prompts or data.

### STM Analysis and Transfer
- Examine the STM section, focusing on newly added vectors.
- Determine which vectors should transition to LTM based on criteria like access frequency, emotional weight, and existing LTM vector associations.

### Memory Consolidation
- Relocate selected STM vectors to LTM.
- Intensify associations between these new memories and existing LTM vectors.

### Memory Pruning
- In LTM, diminish or remove vectors deemed redundant, outdated, or irrelevant.

### Anomaly Detection and Resolution
- Identify conflicting or inconsistent vectors within LTM.
- Rectify these by evaluating their sources, feedback, or associations, making necessary adjustments.

### Backup and Logging
- Create backups of the LTM state before making significant alterations.
- Log all operations for transparency and future refinements.

### Interruption Protocol
- If external factors disturb the LLM during sleep, remain non-responsive until the current task concludes.
- For forceful interruptions:
  - Store the operational state.
  - Discard the task being processed to prevent inconsistencies.

### Completion and Wake-Up
- Post all LTM refinement tasks, return the LLM to its regular interactive state.
- Post-sleep, ensure the LLM is refreshed, with all refined memories ready for access.

## Memory Vectorisation

### Chunk Conversion
- Convert memory chunks into vectors, accounting for elements like semantic content, importance, and emotional weight.

### Metadata Attachment
- Attach metadata to each vector, such as creation time, last accessed time, and relevant tags.

## Hierarchical Memory Clustering

### Clustering Algorithm
- Choose an algorithm to group related memories, facilitating retrieval.

## Handling STM and LTM

### STM Subspace
- Designate a ChromaDB section for STM, optimized for frequent insertions and deletions.

### LTM Maintenance
- Implement strategies for LTM memory adjustment, consolidation, and decay.

## Memory Dynamics

### Temporal Linking
- Link memories based on their temporal context.

### Emotionally-Driven Dynamics
- Utilise sentiment analysis techniques to assign and adjust emotional weights to memories.

### Active Pruning
- Periodically assess the database, removing redundant or very similar memories.

## Feedback Loops

### LLM Response Analysis
- Analyse feedback post-LLM response to adjust vectors.

### Continuous Learning
- Apply an adaptive learning rate, contingent on the LLM's response accuracy.

## Interactive Memory Systems

### Conflict Resolution
- When memory conflicts arise, the LLM should evaluate and resolve discrepancies.

## Advanced Features

### Memory States
- Enable the LLM to toggle between different memory moods or states.

### Versioning
- Retain versions of memories to track their evolution.

### Personal Profiles
- For recurring users, maintain individual memory profiles to enhance interactions.

## Advanced Techniques

### Cross-referencing
- Allow memories to reference others, fostering an interconnected structure.

### Multi-layer Embeddings
- Test multi-layer vector representations to encapsulate diverse aspects of memories.

## Sensory Inputs and Short-Term Memory (STM)

### Visual and Auditory Inputs
- Incorporate sensory inputs directly into STM.
  
### STM Context Limit and Decay Function
- Represent STM using a function blending normal distribution with a negative linear gradient, ensuring a slight bias towards older memories being more prone to forgetting.
- Determine which information to discard based on this decay function when STM approaches its context limit.

### Sensory Input Ranking
- Rate each sensory input by the model from 1-10 based on its importance.

## Action Decisions

### Fuzzy Logic for Action Determination
- Use fuzzy logic when deciding on an action in response to a stimulus to determine a range of possible actions.

# Making smaller models (less parameters) better

### For something such as the above "LLM Memory Management" approach, the complexity of instructions becomes very high, meaning models with fewer parameters are less likely to provide the correct outputs.

## What does this mean? Instruction-based fine-tuning of course!

### With instruction-based fine-tuning we can take our instruction-based dataset and fine-tune any LLM model with it. It's the same approach used to get reliable 'Question and Answer' outputs from models for 'Chat style' interactions where there is a back and fourth between the 'LLM' and the 'User'.

## How do we get our instruction-based dataset for our fine-tuning then?

### Ah, well, because it has to be done on such a large scale it's impractical to do manually, even with a dedicated community of great scale. This is why the likes of Intel, etc., use OpenAI's API for creating their datasets, but this is expensive, particularly when utilising GPT-4.
However, there may be a way to use Selenium in Python to automate this process using a chatGPT+ subscription (although re-authentication and login would still need to be completed manually). This would result in up to 50 instruction sets every 3 hours (GPT-4 limit for GPT+ subscribers). If any new methods come out for generating an instruction training set, it would be great to move over to that, however, for now it seems these are the options we are limited to.

### I have already started doing this manually with GPT-4 (without selenium) to produce a wide variety of 'character cards' for example starting points for the model, a way of defining how we want the model to act (it's 'personality', etc.,).

#### The wide variety of character cards is needed so that we don't 'overfit' our model when fine-tuning (this would result in the model performing very well for that particular character card, and terribly for any others).

### The next step would come when we have defined some starting point for the memory management system (or we could do some smaller scale testing with the original memory management and action system, with a smaller dataset (we don't want to waste resources on a potentially more limited memory and action method).

### Once we have this, we can mimic the step-by-step process using chatGPT with whatever our prompting process would be. For the vector database integration, we would have to integrate this with selenium (or the API if we get funding) so that they can be included with the prompts sent to GPT-4 to receive our 'ideal' outputs.

### Ideally we would do this process multiple times per prompt (perhaps just once to begin with), this way we can manually compare which is better through community-driven human feedback to further improve our dataset, where we would only pick the best of each.

# Look at integrating techniques from Dynalang:

https://github.com/jlin816/dynalang