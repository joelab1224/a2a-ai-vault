# Sales KPI Question Flow Example
## A2A AI Vault MCP Server in Action

**User Question:** *"What were our Q3 sales numbers compared to Q2, and which product line performed best?"*

---

## Simple Flow Overview

```
User Question → MCP Server → AI Processing → Data Retrieval → Response
```

---

## Detailed Step-by-Step Flow

### Step 1: User Input & Authentication
```
User: "What were our Q3 sales numbers compared to Q2, and which product line performed best?"

MCP Server receives request via API call
├── Tool Router identifies this as a complex analytical question
├── Auth Manager validates user session (JWT token)
└── Session Manager loads user context and permissions
```

**Components Used:**
- **Identity Domain**: `authenticate_user` tool validates session
- **System Domain**: `health_check` ensures all systems operational

---

### Step 2: Memory & Context Retrieval
```
MCP Server checks user's memory and context

Memory Domain activates:
├── retrieve_memory("sales discussions", user_id, limit=5)
├── get_working_memory(user_id) → finds recent KPI conversations
└── search_memories("Q3", "Q2", "sales", "KPI")

Results Found:
├── "User asked about Q2 sales last month"
├── "User's role: Sales Director, ACME Corp"
└── "Previous context: Focus on product line performance"
```

**Components Used:**
- **Memory Domain**: `retrieve_memory`, `get_working_memory`, `search_memories`
- **Persona Domain**: `analyze_behavior` → knows user prefers detailed analytics

---

### Step 3: Knowledge & Data Search
```
MCP Server searches for relevant data sources

Knowledge Domain activates:
├── semantic_search("Q3 sales numbers Q2 comparison", user_company)
├── search_documents("sales reports", "KPI dashboards", collection="acme_corp")
└── query_graph("sales_data", "product_lines", timeframe=["Q2_2024", "Q3_2024"])

Data Sources Found:
├── "Q3_Sales_Report.pdf" (confidence: 0.95)
├── "Product_Performance_Dashboard.xlsx" (confidence: 0.92)
├── "Q2_vs_Q3_Analysis.docx" (confidence: 0.88)
└── Database: sales_transactions table with Q2/Q3 data
```

**Components Used:**
- **Knowledge Domain**: `semantic_search`, `search_documents`, `query_graph`
- **Provenance Domain**: `track_source` for each data source found

---

### Step 4: AI Reasoning & Analysis
```
MCP Server processes the complex analytical question

Cognition Domain activates:
├── reason_about("Compare Q3 vs Q2 sales and identify best product line")
│   ├── Step 1: Extract Q2 sales data = $2.4M
│   ├── Step 2: Extract Q3 sales data = $2.8M  
│   ├── Step 3: Calculate growth = +16.7%
│   ├── Step 4: Analyze by product line:
│   │   ├── Product A: Q2=$800K → Q3=$950K (+18.8%)
│   │   ├── Product B: Q2=$900K → Q3=$1.1M (+22.2%) ← BEST
│   │   └── Product C: Q2=$700K → Q3=$750K (+7.1%)
│   └── Step 5: Generate insights and recommendations

multi_agent_think() coordinates:
├── Analyst Agent: "Numbers show strong growth, Product B leading"
├── Business Agent: "Product B growth likely due to new features launched in Q3"
└── Consensus: Product B is clear winner with 22.2% growth
```

**Components Used:**
- **Cognition Domain**: `reason_about`, `multi_agent_think`, `problem_decomposition`
- **System Domain**: `get_metrics` for processing performance tracking

---

### Step 5: Response Generation & Personalization
```
MCP Server crafts personalized response

Persona Domain activates:
├── analyze_behavior(user_id) → "Prefers visual data + actionable insights"
├── adapt_personality(context="business_analytics") → "Professional, data-driven tone"
└── communication_style = "executive_summary_with_details"

Response Generation:
├── Format: Executive summary + detailed breakdown
├── Tone: Professional and confident
├── Include: Charts mention, actionable recommendations
└── Length: Comprehensive but concise (user preference)
```

**Components Used:**
- **Persona Domain**: `analyze_behavior`, `adapt_personality`
- **Conversation Domain**: `send_message` with personalized formatting

---

### Step 6: Memory Storage & Learning
```
MCP Server stores interaction for future learning

Memory Domain stores:
├── store_memory("Q3 sales: $2.8M vs Q2: $2.4M (+16.7%)", type="semantic")
├── store_memory("Product B top performer Q3 (+22.2%)", type="episodic")  
├── store_memory("User interested in product-line analysis", type="procedural")
└── consolidate_memories() → Links to previous sales discussions

Provenance tracking:
├── reasoning_chain(reasoning_id) → Full audit trail saved
├── track_source() → Links to all data sources used
└── confidence_score = 0.92 (high confidence in data accuracy)
```

**Components Used:**
- **Memory Domain**: `store_memory`, `consolidate_memories`
- **Provenance Domain**: `reasoning_chain`, `track_source`, `confidence_score`

---

## Final Response to User

```
📊 Q3 Sales Performance Summary

Overall Performance:
• Q3 Total Sales: $2.8M (vs Q2: $2.4M)
• Growth: +16.7% quarter-over-quarter
• Status: Exceeded Q3 target by 12%

Product Line Breakdown:
🥇 Product B: $1.1M (+22.2%) - TOP PERFORMER
   • Strongest growth driven by new features launched in July
   
🥈 Product A: $950K (+18.8%)  
   • Solid performance, consistent with market trends
   
🥉 Product C: $750K (+7.1%)
   • Slower growth, may need strategic review

💡 Key Insights:
• Product B's 22.2% growth significantly outpaced others
• Overall portfolio showing healthy growth trajectory
• Recommend doubling down on Product B strategies

📈 Recommendation: Focus Q4 marketing budget on Product B expansion

Sources: Q3_Sales_Report.pdf, Product_Performance_Dashboard.xlsx
Confidence: 92% | Generated in 2.3s
```

---

## Component Summary

| Component | Role in This Flow | Tools Used |
|-----------|-------------------|------------|
| **Identity** | User authentication & permissions | `authenticate_user` |
| **System** | Health monitoring & performance | `health_check`, `get_metrics` |
| **Conversation** | Message handling & response delivery | `send_message`, `manage_context` |
| **Memory** | Context retrieval & learning storage | `retrieve_memory`, `store_memory`, `consolidate_memories` |
| **Knowledge** | Data source discovery & search | `semantic_search`, `search_documents`, `query_graph` |
| **Cognition** | Complex reasoning & analysis | `reason_about`, `multi_agent_think`, `problem_decomposition` |
| **Persona** | Response personalization | `analyze_behavior`, `adapt_personality` |
| **Provenance** | Transparency & audit trails | `reasoning_chain`, `track_source`, `confidence_score` |

---

## Technical Flow Summary

```yaml
Request Processing Time: ~2.3 seconds
Components Activated: All 8 domains (70+ tools available)
Data Sources Accessed: 3 documents + 1 database
Memory Operations: 5 retrievals + 4 storage operations  
AI Reasoning Steps: 5 logical steps with multi-agent validation
Confidence Score: 92% (high confidence)
User Satisfaction: Personalized response matching preferences
```

## Key Benefits Demonstrated

1. **Intelligent Context**: System remembered user's role and preferences
2. **Multi-Source Data**: Combined documents, databases, and previous conversations
3. **Complex Reasoning**: Performed multi-step analysis with validation
4. **Personalized Response**: Adapted to user's communication style
5. **Full Transparency**: Complete audit trail of reasoning and sources
6. **Continuous Learning**: Stored insights for future interactions

This example shows how all 8 domains work together seamlessly to transform a simple question into an intelligent, personalized, and actionable business insight.