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

# Look at integrating techniques from Dynalang:

https://github.com/jlin816/dynalang