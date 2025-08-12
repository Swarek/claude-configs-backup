# ASI-ARCH Context Management Rules

## Overview

This document defines the context management strategy for the ASI-ARCH framework, ensuring seamless coordination between 20 specialized agents across evolutionary loops while maintaining state persistence and knowledge accumulation.

## Context Architecture

### 1. Memory Structure

```
.claude/asi-arch/
├── knowledge-base/          # Persistent pattern library
│   ├── patterns/           # Discovered architectural patterns
│   ├── templates/          # Reusable architecture templates
│   └── insights/           # Meta-learnings and principles
├── evolution-history/       # Generation tracking
│   ├── generation-{n}/     # Per-generation snapshots
│   └── lineage.json        # Evolution genealogy
├── active-session/          # Current execution state
│   ├── context.json        # Active context
│   ├── hypotheses/         # Current candidates
│   └── evaluations/        # Performance data
└── metrics/                # Performance tracking
    ├── fitness-scores.json # Historical fitness data
    └── convergence.json    # Convergence metrics
```

### 2. Context Flow Between Modules

```mermaid
graph LR
    CB[Cognition Base] --> R[Researcher]
    R --> E[Engineer]
    E --> A[Analyst]
    A --> CB
    O[Orchestrator] --> ALL
```

Each module passes enriched context forward:
- **Cognition → Researcher**: Pattern library, domain knowledge, constraints
- **Researcher → Engineer**: Hypotheses, architectures, innovation scores
- **Engineer → Analyst**: Implementations, test results, quality metrics
- **Analyst → Cognition**: Insights, success patterns, evolution recommendations

### 3. Context Preservation Rules

#### Mandatory Context Elements
Each agent MUST preserve and forward:
1. **Session ID**: Unique identifier for the evolutionary session
2. **Generation Number**: Current evolutionary generation
3. **Fitness Threshold**: Target fitness score for convergence
4. **Project Context**: Original requirements and constraints
5. **Evolution History**: Previous generation results

#### Context Enrichment Protocol
Each agent MUST add its findings to context:
```json
{
  "module": "agent-name",
  "timestamp": "ISO-8601",
  "inputs": {},
  "outputs": {},
  "metrics": {},
  "recommendations": []
}
```

### 4. State Management

#### Checkpointing
- After each module completes, save state to `active-session/`
- Use checksums to ensure state integrity
- Enable recovery from any point in the evolutionary loop

#### Concurrent Execution
- Lock mechanisms for shared resources
- Atomic updates to prevent race conditions
- Queue management for parallel agent execution

### 5. Knowledge Accumulation

#### Pattern Recognition
- New patterns automatically added to `knowledge-base/patterns/`
- Patterns tagged with: domain, success_rate, usage_count
- Cross-reference patterns for relationship mapping

#### Template Evolution
- Successful architectures become templates
- Templates versioned and tracked
- Usage statistics inform template improvements

#### Meta-Learning Integration
- `asi-arch-meta-learner` updates context rules based on execution analysis
- Automatic optimization of context flow
- Performance-based context pruning

### 6. Context Access Patterns

#### Read Access
All agents have read access to:
- Full knowledge base
- Evolution history
- Current session context

#### Write Access
Module-specific write permissions:
- **Cognition agents**: Write to knowledge-base/
- **Researcher agents**: Write to hypotheses/
- **Engineer agents**: Write to implementations/
- **Analyst agents**: Write to evaluations/ and insights/
- **Orchestrator**: Write to all areas
- **Meta-learner**: Update context rules and optimization strategies

### 7. Context Optimization

#### Memory Limits
- Maximum context size: 100MB per session
- Automatic compression for historical data
- Pruning of low-value information after 10 generations

#### Performance Optimization
- Lazy loading for large pattern libraries
- Caching of frequently accessed patterns
- Indexed search for quick pattern retrieval

#### Context Relevance Scoring
Each context element scored on:
- **Recency**: How recently was it used/updated
- **Frequency**: How often is it accessed
- **Impact**: Correlation with fitness improvements
- **Uniqueness**: Novel information content

### 8. Error Recovery

#### Context Corruption
- Automatic backup every 5 minutes
- Checksum validation before each read
- Rollback to last valid state on corruption

#### Missing Context
- Graceful degradation when context unavailable
- Default to general patterns if specific context missing
- Log and report context gaps for manual review

### 9. Integration with Claude Code

#### CLAUDE.md Compliance
- Honor global and project-specific CLAUDE.md rules
- Context management follows universal standards
- Quality gates applied to all context updates

#### Tool Integration
- Use MCP memory tools for persistent storage
- TodoWrite for tracking context-related tasks
- File operations follow Claude Code best practices

### 10. Monitoring and Reporting

#### Context Health Metrics
- Size and growth rate
- Access patterns and hot spots
- Error rates and recovery success
- Performance impact on evolution

#### Regular Reports
- Context usage statistics per generation
- Memory optimization opportunities
- Pattern discovery rates
- Knowledge base growth trends

## Context Management Commands

### Initialize New Session
```
asi-arch-orchestrator --init-context --session-id <id>
```

### Checkpoint Current State
```
asi-arch-orchestrator --checkpoint --generation <n>
```

### Recover From Checkpoint
```
asi-arch-orchestrator --recover --checkpoint <id>
```

### Export Knowledge Base
```
asi-arch-meta-learner --export-knowledge --format <json|yaml>
```

### Optimize Context
```
asi-arch-meta-learner --optimize-context --aggressive
```

## Best Practices

1. **Always verify context integrity** before major operations
2. **Document context dependencies** in agent interactions
3. **Monitor context size** to prevent performance degradation
4. **Regular knowledge base maintenance** to ensure quality
5. **Version control** for critical context elements
6. **Test context recovery** procedures regularly
7. **Profile context access** patterns for optimization
8. **Implement context compression** for historical data
9. **Use semantic versioning** for context schema changes
10. **Maintain context documentation** synchronized with implementation

---

*Context is the memory of innovation - preserve it wisely, use it effectively.*