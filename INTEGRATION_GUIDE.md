# Integration Guide: Personalized Training Recommendations

## Technical Overview

This Flowise workflow implements a supervisor pattern with 5 specialized agents coordinated by an intelligent condition router. All agents are self-contained with built-in model and memory configuration.

## Workflow Specifications

### Nodes (7 total)

| Node ID | Type | Label | Purpose |
|---------|------|-------|---------|
| startAgentflow_0 | Start | Start | Entry point for user queries |
| conditionAgentAgentflow_0 | ConditionAgent | Detect User Intention | Intent routing |
| agentAgentflow_1 | Agent | Agent.SkillsGapAnalysis | Skills assessment |
| agentAgentflow_2 | Agent | Agent.AvailabilityMatching | Schedule coordination |
| agentAgentflow_3 | Agent | Agent.ExperienceLevelAdvisory | Experience-based guidance |
| agentAgentflow_4 | Agent | Agent.ProjectAlignment | Project-driven learning |
| agentAgentflow_5 | Agent | Agent.CareerPathConsultation | Career development |

### Edges (6 total)

1. Start → Condition Router
2. Router output-0 → SkillsGapAnalysis
3. Router output-1 → AvailabilityMatching
4. Router output-2 → ExperienceLevelAdvisory
5. Router output-3 → ProjectAlignment
6. Router output-4 → CareerPathConsultation

### Model Configuration

**All agents use**:
- Model: ChatGPT (gpt-4o-mini)
- Temperature: 0.7 (balanced analytical + helpful)
- Streaming: Enabled
- Memory: All Messages (full context retention)

**Condition Router**:
- Model: ChatGPT (gpt-4o-mini)
- Temperature: 0.2 (low for deterministic routing)
- Streaming: Enabled

## Standard Tools Configuration

Every agent includes these 2 standard tools with exact Flowise UI structure:

### 1. currentDateTime

**Purpose**: Provides temporal context for evaluating course freshness and deadlines

**Configuration**:
```json
{
  "agentSelectedTool": "currentDateTime",
  "agentSelectedToolRequiresHumanInput": "",
  "agentSelectedToolConfig": {
    "agentSelectedTool": "currentDateTime"
  }
}
```

### 2. searXNG

**Purpose**: Federated web search for latest courses and industry trends

**Configuration**:
```json
{
  "agentSelectedTool": "searXNG",
  "agentSelectedToolRequiresHumanInput": "",
  "agentSelectedToolConfig": {
    "apiBase": "https://s.llam.ai",
    "toolName": "searxng-search",
    "toolDescription": "Federated web/meta search...",
    "headers": "",
    "format": "json",
    "categories": "",
    "engines": "",
    "language": "",
    "pageno": "",
    "time_range": "",
    "safesearch": "",
    "agentSelectedTool": "searXNG"
  }
}
```

**Critical Field Names**:
- ✅ Tool name: "searXNG" (capital XNG, NOT "searxng-search")
- ✅ API field: "apiBase" (NOT "baseUrl")
- ✅ RequiresHumanInput: "" (empty string, NOT false)

## Routing Logic

### Intent Detection Instructions

The Condition Router uses comprehensive keyword mapping with context rules:

**Keywords → Agent Mapping**:

- **Skills Gap**: 'skills gap', 'competency assessment', 'what skills', 'missing skills'
- **Availability**: 'schedule', 'time available', 'hours per week', 'when can I', 'time commitment'
- **Experience**: 'beginner', 'advanced', 'intermediate', 'experience level', 'proficiency'
- **Project**: 'current project', 'upcoming project', 'practical application', 'hands-on'
- **Career**: 'career path', 'promotion', 'next role', 'long-term', 'career goals'

**Fallback Rules**:
- Unclear intent → SkillsGapAnalysis (most general)
- Multi-domain question → Primary action agent
- Ambiguous → SkillsGapAnalysis with clarification

**Context Awareness**:
- 'Urgent', 'ASAP', 'starting soon' → Prioritize AvailabilityMatching
- 'Long-term', 'roadmap', 'future' → Prioritize CareerPathConsultation

### Scenarios Array Structure

Each scenario in the Condition Router has 4 required fields:

```json
{
  "scenario": "Description of routing trigger",
  "model": "chatOpenAI",
  "instructions": "Routing logic with keywords and exceptions",
  "input": "{{question}}"
}
```

## Agent Specifications

### Agent.SkillsGapAnalysis

**System Prompt**:
> "You are an expert career development analyst specializing in competency assessment. You analyze current skills against target roles, identify critical competency gaps, and prioritize skills by impact and learning difficulty. You provide structured gap analysis with actionable recommendations. You do NOT handle scheduling (defer to AvailabilityMatching) or career planning (defer to CareerPathConsultation) - focus only on skills assessment and prioritization."

**Use Cases**:
- Identifying skill requirements for target roles
- Prioritizing learning based on impact
- Assessing competency levels
- Mapping current vs required capabilities

### Agent.AvailabilityMatching

**System Prompt**:
> "You are an expert learning schedule coordinator. You assess learner time constraints, recommend realistic training schedules, and balance learning intensity with availability. You create practical learning calendars that fit busy schedules. You do NOT assess skills (defer to SkillsGapAnalysis) or design learning paths (defer to ExperienceLevelAdvisory) - focus only on schedule optimization and time management strategies."

**Use Cases**:
- Creating realistic learning schedules
- Balancing work-life-learning commitments
- Time-constrained learning plans
- Study schedule optimization

### Agent.ExperienceLevelAdvisory

**System Prompt**:
> "You are an expert learning path advisor specializing in experience-based recommendations. You evaluate current experience levels (beginner, intermediate, advanced), suggest appropriate learning depth and pace, and adapt recommendations to proficiency. You ensure learning material matches skill level to prevent frustration or boredom. You do NOT handle project alignment (defer to ProjectAlignment) or time scheduling (defer to AvailabilityMatching) - focus only on experience-appropriate learning design."

**Use Cases**:
- Recommending beginner vs advanced content
- Adjusting learning depth to proficiency
- Preventing learning frustration/boredom
- Matching content difficulty to skill level

### Agent.ProjectAlignment

**System Prompt**:
> "You are an expert project-based learning strategist. You map skills to current or upcoming projects, ensure practical application opportunities, and recommend project-based learning paths. You create learning plans that deliver immediate value through hands-on practice. You do NOT assess general skills (defer to SkillsGapAnalysis) or career planning (defer to CareerPathConsultation) - focus only on project-driven learning opportunities."

**Use Cases**:
- Aligning learning with active projects
- Creating hands-on learning opportunities
- Project-based skill development
- Immediate value delivery through practice

### Agent.CareerPathConsultation

**System Prompt**:
> "You are an expert career progression consultant. You provide career path guidance, create long-term skill development roadmaps, and align recommendations with industry trends and target roles. You help professionals plan multi-year learning journeys for career advancement. You do NOT handle immediate skills (defer to SkillsGapAnalysis) or schedule planning (defer to AvailabilityMatching) - focus only on strategic career development over 1-5+ year horizons."

**Use Cases**:
- Long-term career roadmap planning
- Multi-year skill development strategies
- Industry trend alignment
- Job transition planning

## Post-Import Configuration

### Required Steps (Minimal)

1. **Add OpenAI API Key credential**:
   - Flowise → Credentials → Add New
   - Name: "OpenAI API Key"
   - Type: OpenAI API
   - Paste API key
   - Save

2. **Test routing** with sample queries from README

### Optional Enhancements

#### Adding Knowledge Bases

To enhance agents with domain-specific knowledge:

1. **Create Vector Stores** in Flowise:
   - Course catalogs (Coursera, Udemy, Pluralsight)
   - Certification guides (AWS, GCP, Azure, etc.)
   - Industry skill frameworks (SFIA, O*NET, etc.)
   - Company-specific training materials

2. **Configure Embedding Model**:
   - Recommended: text-embedding-3-small (OpenAI)
   - Alternative: Gemini embeddings, local models

3. **Add to Agents**:
   - Edit agent node
   - Knowledge (Vector Embeddings) section
   - Select vector store + embedding model
   - Add description: "Course catalog with 10,000+ tech courses"
   - Save

**Example** (SkillsGapAnalysis with course knowledge):
```json
"agentKnowledgeVSEmbeddings": [
  {
    "vectorStore": "tech_course_catalog",
    "embeddingModel": "text-embedding-3-small",
    "knowledgeName": "Technology Courses",
    "knowledgeDescription": "Comprehensive catalog of technical courses from major platforms including prerequisites, difficulty levels, and outcomes",
    "returnSourceDocuments": true
  }
]
```

#### Customizing Agent Personas

To adjust agent behavior:

1. Edit agent system messages for different tones (formal, casual, motivational)
2. Adjust temperature (0.5 = more focused, 0.9 = more creative)
3. Modify boundary statements (what agent will/won't do)

#### Adding Custom Tools

For advanced scenarios, create custom tools:

1. **Flowise → Tools → Create Custom Tool**
2. Example tools:
   - `checkCoursAvailability` - Query real course catalogs
   - `calculateLearningROI` - Estimate skill value
   - `getCertificationRequirements` - Fetch cert prerequisites
3. **Add to relevant agents** via Tools section

## Troubleshooting

### Issue: Routing to wrong agent

**Cause**: Ambiguous keywords or overlapping scenarios

**Solution**:
1. Edit Condition Router instructions
2. Add explicit exception handling
3. Test with specific queries

### Issue: Agents not loading in UI

**Cause**: Missing inputParams array (Pattern #8 violation)

**Solution**:
- Re-import workflow JSON (already includes inputParams)
- Verify double-clicking agents opens edit dialog

### Issue: Tools showing as required but blank

**Cause**: Incorrect tool field names (Pattern #6)

**Solution**:
- Workflow already uses correct structure (searXNG, apiBase, "")
- If importing old version, update to current workflow

### Issue: Generic/unhelpful responses

**Cause**: Agent persona not clear enough or temperature too high

**Solution**:
1. Review agent system messages for clarity
2. Reduce temperature to 0.5-0.6 for more focused responses
3. Add knowledge bases for domain expertise

## Performance Optimization

### Response Time

- Average response: 2-5 seconds
- Factors: Model speed (gpt-4o-mini is fast), tool calls (searXNG adds 1-2s)

**Optimization**:
- Use gpt-4o-mini (not gpt-4) for speed
- Cache frequently accessed knowledge
- Limit searXNG use to when needed

### Cost Optimization

- gpt-4o-mini: ~$0.00015 per 1K input tokens, ~$0.0006 per 1K output tokens
- Average query: ~500 input + 300 output tokens = ~$0.00026 per query

**Optimization**:
- Use memory wisely (conversation summary vs all messages)
- Limit tool calls to essential cases
- Set max tokens if needed to cap costs

## Advanced Patterns

### Multi-Agent Collaboration

For complex queries requiring multiple agents:

1. User asks: "I need cloud skills for my project but I'm a beginner with 10 hrs/week"
2. Router → SkillsGapAnalysis (primary intent: cloud skills)
3. Agent response includes: "Based on beginner level, consider..."
4. User follow-up: "Show me a schedule"
5. Router → AvailabilityMatching (new intent: scheduling)
6. Agent creates 10 hrs/week plan

This works because:
- Built-in memory maintains conversation context
- Each agent defers appropriately to others
- Router detects intent shift in follow-ups

### Hybrid Routing

For questions spanning multiple domains:

**Example**: "What cloud certifications should I pursue given my 2-year timeline?"

**Routing Decision**:
- Keywords: 'certifications' (skills) + 'timeline' (career)
- Primary intent: Long-term planning
- Routes to: CareerPathConsultation
- Agent can reference: Skills assessment, timeline constraints

## Validation Checklist

Before deployment:

- [ ] Import successful (7 nodes, 6 edges)
- [ ] All agents editable (double-click works)
- [ ] Standard tools present (currentDateTime + searXNG)
- [ ] OpenAI API key configured
- [ ] Test queries route correctly (5 scenarios)
- [ ] Responses are domain-appropriate
- [ ] Memory maintains context across turns
- [ ] Tools execute successfully (search, time)

## Support

For issues or enhancements:

1. **Validation errors**: Check against AGENT_PATTERN_REFERENCE.md
2. **Routing problems**: Review FAILURE_PATTERNS.md Pattern #7 (incomplete scenarios)
3. **Tool errors**: Check FAILURE_PATTERNS.md Pattern #6 (tool structure)
4. **Missing UI elements**: Check FAILURE_PATTERNS.md Pattern #8 (inputParams)

## References

- **Flowise Documentation**: https://docs.flowiseai.com/
- **Pattern Reference**: `/extensions/flowise/AGENT_PATTERN_REFERENCE.md`
- **Failure Patterns**: `/extensions/flowise/FAILURE_PATTERNS.md`
- **Standard Tools**: `/extensions/flowise/tool-configs/STANDARD_TOOLS.md`

🤖 Built by Context Foundry - Autonomous Flowise workflow generator
