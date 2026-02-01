# Research: Ontology-on-Snowflake Alignment to MindGraph Neo4j MCP Memory

## Executive Summary

This document analyzes the [sfc-gh-tjia/ontology-on-snowflake](https://github.com/sfc-gh-tjia/ontology-on-snowflake) repository and aligns its architectural patterns to MindGraph's knowledge graph system with Neo4j-compatible backends (NebulaGraph, FalkorDB).

The Snowflake implementation provides a 5-layer ontology platform that can inform enhancements to MindGraph's metadata handling, inference capabilities, and agent orchestration.

---

## 1. Architecture Comparison

### 1.1 Snowflake Ontology Layers vs MindGraph

| Layer | Snowflake Implementation | MindGraph Current State | Alignment Opportunity |
|-------|-------------------------|------------------------|----------------------|
| **L1: Physical** | `KG_NODE`, `KG_EDGE` tables with VARIANT properties | `DatabaseIntegration` abstraction with entity/relationship CRUD | Already aligned - both use node-edge model |
| **L2: Metadata** | `ONT_CLASS`, `ONT_RELATION_DEF`, `ONT_PROPERTY` tables | `schema.json` static file | **Gap**: Need dynamic metadata layer |
| **L3: Views** | Auto-generated views via `SP_GENERATE_ONTOLOGY_VIEWS()` | None - direct queries only | **Gap**: Need polymorphic query support |
| **L4: Semantic** | Cortex Analyst YAML models | OpenAI function calling schema | Partially aligned via `natural_input.py` |
| **L5: Intelligence** | Cortex Agent with 8 tools | Integration manager with 13+ integrations | Aligned - can add graph analytics tools |

### 1.2 Physical Layer Mapping

**Snowflake Schema:**
```sql
KG_NODE (NODE_ID, NODE_TYPE, NAME, PROPS:VARIANT, TS_INGESTED)
KG_EDGE (EDGE_ID, SRC_ID, DST_ID, EDGE_TYPE, WEIGHT, PROPS:VARIANT, EFFECTIVE_START, EFFECTIVE_END)
```

**MindGraph NebulaGraph Mapping:**
```
VERTEX TAG: {entity_type}(name STRING, description STRING)
EDGE TYPE: {relationship_type}(snippet STRING, relationship_type STRING)
```

**Key Differences:**
1. Snowflake uses flexible VARIANT for properties; MindGraph has fixed `name`/`description`
2. Snowflake supports temporal edges (`EFFECTIVE_START`, `EFFECTIVE_END`); MindGraph lacks this
3. Snowflake has edge weights; MindGraph does not track relationship weights

---

## 2. Ontology Metadata Layer Analysis

### 2.1 Snowflake's Metadata Tables

The Snowflake implementation uses 20+ metadata tables for rich ontology management:

**Core Ontology Registry:**
- `ONT_ONTOLOGY` - Ontology versioning and lifecycle
- `ONT_CLASS` - Class definitions with inheritance (`PARENT_CLASS_NAME`)
- `ONT_RELATION_DEF` - Relationship definitions with domain/range constraints

**Property System:**
- `ONT_PROPERTY` - Class-bound properties with data types
- `ONT_SHARED_PROPERTY` - Reusable property templates
- `ONT_DERIVED_PROPERTY` - Computed properties via SQL expressions

**Inference Engine:**
- `ONT_RULE` - Transitive closure, inverse relationships, property chains
- `REL_EDGE_INFERRED` - Materialized inferred relationships

**Access Control:**
- `ONT_ROLE`, `ONT_PERMISSION`, `ONT_ROLE_BINDING`

### 2.2 MindGraph's Current Metadata (schema.json)

```json
{
  "Person": {
    "node_type": "Person",
    "edge_types": {
      "name": "The name of the individual",
      "Works for": "Organizations the person is affiliated with",
      "Expert in": "Areas of expertise"
    }
  }
}
```

**Limitations:**
1. No class inheritance (no `PARENT_CLASS_NAME` equivalent)
2. No relationship cardinality constraints
3. No inverse relationship definitions
4. Properties and edge types conflated in same object
5. No versioning or lifecycle management

---

## 3. Recommended Enhancements for MindGraph

### 3.1 Enhanced Ontology Schema

Transform `schema.json` into a richer metadata structure:

```json
{
  "ontology": {
    "name": "mindgraph_core",
    "version": "2.0.0",
    "description": "MindGraph Knowledge Graph Ontology"
  },
  "classes": {
    "Person": {
      "parent": null,
      "is_abstract": false,
      "properties": {
        "name": {"type": "string", "required": true, "indexed": true},
        "description": {"type": "string", "required": false},
        "birth_year": {"type": "integer", "required": false},
        "death_year": {"type": "integer", "required": false}
      }
    },
    "Employee": {
      "parent": "Person",
      "is_abstract": false,
      "properties": {
        "employee_id": {"type": "string", "required": true},
        "hire_date": {"type": "date", "required": false}
      }
    }
  },
  "relations": {
    "Works_for": {
      "domain": ["Person", "Employee"],
      "range": ["Organization"],
      "cardinality": "many-to-many",
      "inverse": "Employs",
      "is_hierarchical": false,
      "properties": {
        "start_date": {"type": "date"},
        "end_date": {"type": "date"},
        "role": {"type": "string"}
      }
    },
    "Employs": {
      "domain": ["Organization"],
      "range": ["Person", "Employee"],
      "cardinality": "one-to-many",
      "inverse": "Works_for"
    }
  },
  "inference_rules": [
    {
      "rule_id": "transitive_works_for",
      "kind": "TRANSITIVE",
      "target_rel": "Works_for_transitively",
      "source_rel": "Works_for"
    },
    {
      "rule_id": "inverse_works_for",
      "kind": "INVERSE",
      "target_rel": "Employs",
      "inverse_of": "Works_for"
    }
  ]
}
```

### 3.2 Database Integration Enhancements

**Add to `base.py` abstract interface:**

```python
class DatabaseIntegration(ABC):
    # Existing methods...

    @abstractmethod
    def get_inferred_relationships(self, rel_type: str) -> list:
        """Get materialized inferred relationships."""
        pass

    @abstractmethod
    def run_inference(self, rule_type: str) -> int:
        """Execute inference rule and return count of new relationships."""
        pass

    @abstractmethod
    def get_entities_by_class_hierarchy(self, class_name: str) -> list:
        """Get all entities matching class or subclasses (polymorphic query)."""
        pass

    @abstractmethod
    def add_temporal_relationship(self, data: dict, effective_start: date, effective_end: date = None):
        """Add relationship with temporal bounds."""
        pass
```

### 3.3 Inference Engine Implementation

**New file: `app/integrations/inference/engine.py`**

```python
class InferenceEngine:
    """
    Implements inference patterns from Snowflake ontology:
    - Transitive closure (A->B, B->C => A->C)
    - Inverse relationships (A->B via R => B->A via R_inverse)
    - Property chains (A-[R1]->B-[R2]->C => A-[R1_R2]->C)
    """

    def __init__(self, db: DatabaseIntegration, schema: dict):
        self.db = db
        self.schema = schema

    def compute_transitive_closure(self, rel_type: str, max_depth: int = 5) -> list:
        """Compute transitive closure for hierarchical relationships."""
        # Cypher query for Neo4j-compatible backends:
        # MATCH path = (a)-[:REL_TYPE*1..{max_depth}]->(b)
        # WHERE a <> b
        # RETURN DISTINCT a, b, length(path) as depth
        pass

    def generate_inverse_relationships(self, rel_type: str) -> list:
        """Generate inverse relationships based on ontology definitions."""
        rel_def = self.schema['relations'].get(rel_type)
        if rel_def and rel_def.get('inverse'):
            inverse_type = rel_def['inverse']
            # Swap src/dst and create inverse edges
            pass
```

### 3.4 Graph Analytics Tools (Aligned with Cortex Agent)

The Snowflake agent has 8 tools. MindGraph should add equivalent graph analytics:

| Snowflake Tool | MindGraph Integration | Implementation |
|---------------|----------------------|----------------|
| `centrality_tool` | `graph_centrality.py` | NetworkX betweenness/degree/eigenvector |
| `community_detection_tool` | `graph_communities.py` | Louvain algorithm via NetworkX |
| `shortest_path_tool` | `graph_paths.py` | Dijkstra/BFS shortest path |
| `temporal_analysis_tool` | `graph_temporal.py` | Time-windowed subgraph analysis |
| `query_soccer_data` | Already exists | `natural_input.py` |
| `query_ontology` | New | `ontology_query.py` |
| `query_metadata` | New | `metadata_query.py` |

---

## 4. Neo4j MCP Memory Use Case Alignment

### 4.1 Current MindGraph MCP Patterns

MindGraph uses graph databases as a **persistent memory layer** for AI agents:

1. **Entity Memory**: Store discovered entities from conversations
2. **Relationship Memory**: Track connections between entities
3. **Context Retrieval**: Search for relevant entities/relationships
4. **Deduplication**: AI-powered entity matching to prevent duplicates

### 4.2 Enhanced MCP Memory with Ontology

**Ontology-Driven Memory Benefits:**

1. **Type Hierarchy for Polymorphic Retrieval**
   - Query "Find all Persons" returns Employees, Contractors, etc.
   - Snowflake pattern: `ONT_CLASS.PARENT_CLASS_NAME`

2. **Inferred Relationships for Richer Context**
   - If A works-for B and B subsidiary-of C, infer A related-to C
   - Snowflake pattern: `SP_INFER_TRANSITIVE`

3. **Temporal Memory**
   - Track when relationships were valid
   - Snowflake pattern: `KG_EDGE.EFFECTIVE_START/END`

4. **Constraint Validation**
   - Ensure data quality in memory
   - Snowflake pattern: `ONT_CONSTRAINT_VIOLATION`

### 4.3 Recommended MCP Memory Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    MCP Memory Layer                          │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ Ontology    │  │ Inference   │  │ Graph Analytics     │ │
│  │ Manager     │  │ Engine      │  │ Service             │ │
│  │             │  │             │  │                     │ │
│  │ - Classes   │  │ - Transitive│  │ - Centrality        │ │
│  │ - Relations │  │ - Inverse   │  │ - Communities       │ │
│  │ - Properties│  │ - Chains    │  │ - Paths             │ │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘ │
│         │                │                     │            │
│         └────────────────┼─────────────────────┘            │
│                          │                                   │
│  ┌───────────────────────▼───────────────────────────────┐  │
│  │              DatabaseIntegration                       │  │
│  │  (NebulaGraph / FalkorDB / NexusDB / InMemory)        │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Implementation Roadmap

### Phase 1: Enhanced Schema (Low Effort)
- [ ] Extend `schema.json` with class inheritance
- [ ] Add relationship cardinality and inverse definitions
- [ ] Update `natural_input.py` to use enhanced schema

### Phase 2: Inference Engine (Medium Effort)
- [ ] Implement transitive closure for NebulaGraph/FalkorDB
- [ ] Add inverse relationship generation
- [ ] Create inferred relationship storage

### Phase 3: Graph Analytics (Medium Effort)
- [ ] Add NetworkX-based centrality integration
- [ ] Implement community detection
- [ ] Add shortest path queries

### Phase 4: Temporal Support (Higher Effort)
- [ ] Add temporal columns to relationship storage
- [ ] Implement time-windowed queries
- [ ] Update AI prompts for temporal context

### Phase 5: Polymorphic Queries (Higher Effort)
- [ ] Implement class hierarchy traversal
- [ ] Add polymorphic search endpoints
- [ ] Update graph visualization for hierarchies

---

## 6. Key Takeaways

### From Snowflake Ontology:
1. **Metadata-driven design** - Define business meaning separately from storage
2. **Layered architecture** - Physical → Metadata → Views → Semantic → Intelligence
3. **Inference capabilities** - Derive new knowledge from existing relationships
4. **Access control integration** - Role-based permissions on ontology elements

### For MindGraph:
1. **Enhance schema.json** to support inheritance and constraints
2. **Add inference engine** for transitive/inverse relationships
3. **Integrate graph analytics** (centrality, communities, paths)
4. **Support temporal relationships** for memory context
5. **Leverage existing integration system** to add new capabilities modularly

---

## 7. References

- [ontology-on-snowflake Repository](https://github.com/sfc-gh-tjia/ontology-on-snowflake)
- MindGraph `schema.json`: Current ontology definition
- MindGraph `app/integrations/database/`: Database abstraction layer
- MindGraph `app/integrations/natural_input.py`: AI knowledge graph generation

---

*Research conducted: 2026-02-01*
*Author: Claude Code Research Agent*
