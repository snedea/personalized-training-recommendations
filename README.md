# Personalized Training Recommendations

A comprehensive Flowise multi-agent workflow for personalized training recommendations that analyzes skills, availability, experience, projects, and career stage to deliver tailored learning paths.

## Overview

This Flowise Agent Flow uses an intelligent routing system to connect users with specialized training advisors based on their specific needs. The workflow analyzes multiple dimensions of professional development to provide highly personalized learning recommendations.

## Specialized Agents

The system includes 5 specialized agents coordinated by an intelligent router:

1. **Agent.SkillsGapAnalysis** - Analyzes current skills vs target roles, identifies critical competency gaps, and prioritizes skills by impact and difficulty
2. **Agent.AvailabilityMatching** - Assesses learner time constraints, recommends realistic training schedules, and balances intensity with availability
3. **Agent.ExperienceLevelAdvisory** - Evaluates current experience level, suggests appropriate learning depth, and adapts recommendations to proficiency
4. **Agent.ProjectAlignment** - Maps skills to current/upcoming projects, ensures practical application opportunities, and recommends project-based learning
5. **Agent.CareerPathConsultation** - Provides career progression guidance, long-term skill development roadmap, and industry trend alignment

## Features

- **Intent Detection Routing**: Automatically routes queries to the most appropriate specialist based on user intent
- **Multi-dimensional Analysis**: Considers skills, time, experience, projects, and career goals simultaneously
- **Real-time Information**: Integrated searXNG web search for latest courses and industry trends
- **Temporal Awareness**: CurrentDateTime tool ensures course freshness and deadline relevance
- **Conversational Memory**: Built-in memory maintains context across multi-turn conversations
- **Specialized Expertise**: Each agent focuses on a narrow domain for high-quality recommendations

## Installation

### Prerequisites

- Flowise instance (v1.x or higher)
- OpenAI API key (for ChatGPT model)
- Standard tools configured: `currentDateTime` and `searXNG`

### Setup Steps

1. **Import Workflow**:
   - Open your Flowise instance
   - Navigate to Agentflows → Import
   - Upload `personalized-training-recommendations-flow.json`
   - The workflow will import with all 7 nodes and 6 edges

2. **Configure API Credentials**:
   - Go to Credentials in Flowise
   - Add "OpenAI API Key" credential
   - Paste your OpenAI API key
   - Save

3. **Verify Standard Tools** (already included):
   - All agents come pre-configured with `currentDateTime` and `searXNG` tools
   - No additional tool setup required

4. **Test the Workflow**:
   - Open the imported workflow
   - Click "Test" or "Run"
   - Try sample queries (see Usage section below)

## Usage

### Example Queries

**Skills Gap Analysis**:
> "What skills should I learn to become a senior cloud architect?"

**Availability Matching**:
> "I only have 5 hours per week to study, what's a realistic learning schedule?"

**Experience Level Advisory**:
> "I'm a complete beginner in machine learning, what depth should I start with?"

**Project Alignment**:
> "I'm starting a Kubernetes migration project next month, what should I learn?"

**Career Path Consultation**:
> "What's the learning roadmap to transition from backend dev to solutions architect?"

### Multi-turn Conversations

The workflow supports multi-turn conversations with context retention:

```
User: I want to learn cloud architecture
Agent: [SkillsGapAnalysis provides competency breakdown]

User: I only have weekends available
Agent: [AvailabilityMatching adjusts schedule to weekend-focused plan]

User: I'm working on an AWS migration project
Agent: [ProjectAlignment maps AWS skills to project timeline]
```

## Project Structure

```
personalized-training-recommendations/
├── personalized-training-recommendations-flow.json  ← Main workflow (import this)
├── README.md                                        ← This file
└── INTEGRATION_GUIDE.md                            ← Detailed integration guide
```

## Technologies

- **Platform**: Flowise AI
- **Model**: ChatGPT (gpt-4o-mini) - cost-efficient, fast responses
- **Node Types**: agentAgentflow, conditionAgentAgentflow, startAgentflow
- **Tools**: currentDateTime (temporal awareness), searXNG (real-time search)
- **Memory**: Built-in agent memory (allMessages type)
- **Architecture**: Intent detection → Specialized agent routing

## How It Works

1. **User submits query** through the Start node
2. **Condition Router analyzes intent** using keywords and context
3. **Router selects appropriate agent** from 5 scenarios
4. **Specialized agent processes request** with domain expertise
5. **Agent uses tools** (currentDateTime for freshness, searXNG for latest info)
6. **Response delivered** with personalized recommendations

## Workflow Architecture

```
Start
  ↓
Condition Router (Intent Detection)
  ↓
┌─────────┬─────────┬─────────┬─────────┬─────────┐
│ Skills  │ Avail-  │ Experi- │ Project │ Career  │
│ Gap     │ ability │ ence    │ Align-  │ Path    │
│ Analyst │ Matcher │ Advisor │ ment    │ Consult │
└─────────┴─────────┴─────────┴─────────┴─────────┘
```

## Customization

### Adjusting Agent Personas

Each agent's persona can be customized by editing the system message:
1. Open the workflow in Flowise
2. Double-click the agent node
3. Edit the "Messages" field (system role)
4. Save changes

### Modifying Routing Logic

To adjust intent detection:
1. Double-click the "Detect User Intention" node
2. Edit "Instructions" field
3. Modify keyword mappings and routing rules
4. Save changes

### Adding Knowledge Bases

To enhance agents with domain knowledge:
1. Create vector stores in Flowise (e.g., course catalogs, certification guides)
2. Edit agent nodes
3. Add knowledge bases to "Knowledge (Vector Embeddings)" section
4. Save and test

## Testing

### Validation Checklist

✅ 7 nodes total (1 start + 1 router + 5 agents)
✅ 6 edges connecting all agents
✅ All agents have currentDateTime + searXNG tools
✅ All agents editable in Flowise UI
✅ Routing works for all 5 scenarios

### Test Cases

Run these test queries to verify routing:

1. "What skills do I need?" → SkillsGapAnalysis
2. "I have 3 hours per week" → AvailabilityMatching
3. "I'm a Python beginner" → ExperienceLevelAdvisory
4. "I'm building a React app" → ProjectAlignment
5. "Path to senior engineer?" → CareerPathConsultation

## Contributing

This workflow was built autonomously by Context Foundry following Flowise best practices.

To suggest improvements:
1. Test the workflow thoroughly
2. Document specific enhancement proposals
3. Note which agent(s) require modification
4. Describe expected vs actual behavior

## License

MIT License - Free to use and modify

## Credits

🤖 Built autonomously by [Context Foundry](https://contextfoundry.dev)

Flowise multi-agent workflow following authoritative patterns from AGENT_PATTERN_REFERENCE.md
