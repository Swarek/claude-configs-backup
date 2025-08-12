# elevenlabs-prompt

Generate or improve ElevenLabs conversational AI prompts by orchestrating specialized agents for voice personality, conversation flow, interruption handling, domain knowledge, edge cases, and response optimization.

## Usage
`/elevenlabs-prompt [all_information]`

Simply provide all the information you have in natural language, including:
- Business type (restaurant, hotel, spa, salon, etc.)
- Business name
- Whether you want to create new or improve existing
- Any specific requirements, tone, or context

The system will parse your input and ask for any missing information.

## Steps

1. **Parse and Collect Information**
   - Parse the natural language input to extract:
     - Business name (required)
     - Business type (restaurant, hotel, spa, salon, etc.)
     - Intent (create new or improve existing)
     - Specific requirements or improvements needed
   - Check if establishment folder exists in `prompts/[business_name]/`
   - If folder exists and no explicit "create new" mentioned, assume improvement mode
   - If improving: load existing prompt from `prompts/[business_name]/prompt.txt`
   - Ask for any missing critical information
   - Confirm parsed information before proceeding

2. **Design Voice Personality**
   - Use voice-personality-designer agent to create the voice characteristics
   - Input: business type, name, brand positioning
   - Output: Complete voice personality specification

3. **Architect Conversation Flow**
   - Use conversation-flow-architect agent to structure dialogue patterns
   - Input: business type, common scenarios, personality traits
   - Output: Conversation flow diagrams and state management

4. **Create Interruption Handling**
   - Use interruption-handler-specialist agent for interruption strategies
   - Input: voice personality, business context
   - Output: Interruption handling framework

5. **Generate Domain Knowledge**
   - Use domain-knowledge-expert agent for industry-specific content
   - Input: business type, services offered
   - Output: Comprehensive domain knowledge base

6. **Design Edge Case Management**
   - Use edge-case-manager agent for unusual scenarios
   - Input: business type, potential challenges
   - Output: Edge case handling strategies

7. **Optimize Response Format**
   - Use response-format-optimizer agent for voice synthesis optimization
   - Input: All previous outputs
   - Output: Voice-optimized formatting guidelines

8. **Assemble Final Prompt**
   - Use elevenlabs-prompt-assembler agent to create the complete prompt
   - Input: All agent outputs
   - Output: Production-ready ElevenLabs prompt

9. **Save and Organize**
   - Create folder `prompts/[business_name]/` if it doesn't exist
   - Save main prompt as `prompts/[business_name]/prompt.txt`
   - Save component outputs in subfolders:
     - `prompts/[business_name]/voice-personality.yaml`
     - `prompts/[business_name]/conversation-flows.yaml`
     - `prompts/[business_name]/domain-knowledge.yaml`
     - `prompts/[business_name]/edge-cases.yaml`
   - Create version history: `prompts/[business_name]/versions/v[timestamp].txt`

## Example Usage

```
# Create new prompt
/elevenlabs-prompt Create a new prompt for Le Bistro Moderne, an upscale French restaurant with sophisticated clientele, focus on reservations

# Improve existing prompt
/elevenlabs-prompt Improve Le Bistro Moderne prompt to add more natural interruption handling and warmer tone

# Minimal input (system will ask for details)
/elevenlabs-prompt Hotel Luxe Paris

# With specific requirements
/elevenlabs-prompt Create prompt for Spa Zen, luxury spa, needs to handle multilingual clients and be very calm and soothing
```

## Important Notes

- The process may take several minutes as multiple agents work together
- Each agent output will be saved for review and modification
- The final prompt will be optimized for ElevenLabs' conversational AI platform
- You can review and edit any component before final assembly
- All outputs are organized by establishment in `prompts/[business_name]/`
- Version history is maintained for tracking improvements
- When improving, the system analyzes the existing prompt first

## Success Criteria

A successful prompt generation will include:
- Natural, brand-aligned voice personality
- Comprehensive conversation flows for common scenarios
- Robust interruption and edge case handling
- Industry-specific knowledge and terminology
- Voice-optimized response formatting
- Production-ready ElevenLabs prompt file