# REVISION GUIDE: Addressing Professor's Two Critical Feedback Points
## With Detailed Before/After Examples

---

## PART 1: ADDRESSING ABSTRACT-RESULTS MISMATCH

### What Your Professor Meant
"The Abstract claims X, but your Results section only shows partial evidence for X, or shows something different."

### Problem Diagnosis

**Your CURRENT Abstract states:**
> "The findings indicate that takeover time alone is insufficient for evaluating takeover safety because non-driving-related tasks can impair safety margins, lane control, acceleration behaviour, and post-takeover stabilization even when initial response time is not strongly delayed."

**What Results ACTUALLY show:**

✅ **CONFIRMED**: 
- Visual NDRTs impair: safety margins, lane control, post-takeover stabilization ← Clear evidence (Zeeb 2016, 2017; Dogan 2019)
- "Takeover time insufficient" ← Clear evidence (multiple studies)

⚠️ **PARTIALLY CONFIRMED**:
- "Non-driving-related tasks" (generic) impair all these measures
  - **BUT** your Results section shows:
    - Visual tasks: HIGH impact on all measures
    - Cognitive tasks alone: "showed less uniform effects than visual tasks"
    - Motoric tasks: Specific impact on steering/manual response
    - Mixed tasks: Most problematic

❌ **UNSUPPORTED**:
- The abstract implies ALL NDRTs equally affect ALL metrics
- But your Results show effects are task-dependent and metric-dependent
- Example: Cognitive demand "may not always delay physical response"

### REVISION EXAMPLE 1: Abstract Specificity

#### BEFORE (Current - TOO GENERAL):
```
The findings indicate that takeover time alone is insufficient 
for evaluating takeover safety because non-driving-related tasks 
can impair safety margins, lane control, acceleration behaviour, 
and post-takeover stabilization even when initial response time 
is not strongly delayed.
```

**Problems:**
- Says "non-driving-related tasks" (all types)
- Implies they all impair all metrics equally
- Doesn't distinguish task types

#### AFTER (REVISED - MORE PRECISE):
```
The findings indicate that takeover time alone is insufficient 
for evaluating takeover safety. Visual and combined visual-cognitive-
motoric non-driving-related tasks significantly impair safety margins, 
lane control, and post-takeover stabilization even when initial 
response time is not strongly delayed. Cognitive NDRTs alone showed 
less uniform effects across these metrics.
```

**Improvements:**
- Specifies WHICH NDRTs (visual, visual-cognitive-motoric)
- Acknowledges cognitive tasks are different
- Still accurate to Results section

---

### REVISION EXAMPLE 2: Add Metrics Operationalization Finding to Abstract

#### BEFORE (Current):
```
The review classified non-driving-related tasks into test-based 
and naturalistic tasks and compared their visual, cognitive, motoric, 
productivity-oriented, and entertainment-oriented demands. The findings 
indicate that takeover time alone is insufficient...
```

**Missing:** Claims about metrics operationalization mentioned in title objective

#### AFTER (REVISED):
```
The review classified non-driving-related tasks into test-based 
and naturalistic tasks and compared their visual, cognitive, motoric, 
productivity-oriented, and entertainment-oriented demands. The findings 
indicate that takeover time alone is insufficient for evaluating takeover 
safety, and that objective takeover-performance metrics show inconsistent 
operationalization across studies (e.g., steering response defined as >2° 
vs. >10°/sec), limiting direct comparison.
```

**Improvements:**
- Now Abstract reflects actual Results synthesis of metrics operationalization
- Matches your Table 6 findings
- Answers RQ3 in Abstract

---

### REVISION EXAMPLE 3: Conclusion Should Match Abstract Claims

#### YOUR CURRENT ABSTRACT claims:
1. Takeover time insufficient ✓
2. Visual/manual NDRTs impair safety metrics ✓
3. Metrics show inconsistent operationalization → (need to add this)

#### YOUR CURRENT CONCLUSION claims:
- All the above ✓
- PLUS: "Subjective metric such as readiness is a reliable predictor" ← **This is NEW, not in Abstract**
- PLUS: "systems should provide safety control assistance" ← **This is a design recommendation, not a finding**

**ACTION**: 
- Keep Conclusion findings aligned with Abstract
- Move design recommendations to "Future Research" / "Implications" section
- Remove claims about subjective readiness unless explicitly in included studies

---

## PART 2: ADDRESSING NDRT DEFINITION VS. CLASSIFICATION INCONSISTENCY

### What Your Professor Meant
"You're using NDRT without defining it clearly, and you're classifying NDRTs multiple ways without explaining how these classification schemes relate to each other. Is your paper about DEFINING NDRT or CLASSIFYING types of NDRT?"

### Current Problem: Multiple Classification Schemes Without Hierarchy

Your paper uses these three classification systems **simultaneously but without clear relationships**:

```
SYSTEM 1 (Design Type):
├─ Test-based (n-back, SuRT, arrow detection)
└─ Naturalistic (email, texting, video watching)

SYSTEM 2 (Resource Demand):
├─ Visual demand
├─ Cognitive demand
├─ Motoric/manual demand
└─ Mixed (visual-cognitive-motoric)

SYSTEM 3 (Task Purpose):
├─ Productivity (email, document editing)
└─ Entertainment (video watching, reading)
```

**Confusing because**: A task like "email writing" is:
- Naturalistic (System 1)
- Visual-cognitive-manual (System 2)
- Productivity (System 3)

But you never explicitly show these relationships!

---

### REVISION EXAMPLE 4: Add NDRT Definition + Classification Framework to Introduction

#### BEFORE (Current Introduction):
```
In SAE Level 3 automation, this allows the human driver to physically 
and psychologically detach from the driving task and engage in 
non-driving related tasks (NDRTs) such as reading, texting, or 
watching videos. However, the driver must remain available as a 
"fallback-ready user"...
```

**Problems:**
- "such as reading, texting, or watching videos" = Examples, not definition
- No formal definition of NDRT provided
- No explanation of how different NDRT types are classified

#### AFTER (REVISED - Add Definition Section):
```
In SAE Level 3 automation, this allows the human driver to physically 
and psychologically detach from the driving task and engage in 
non-driving related tasks (NDRTs). For this review, NDRTs are defined as 
any task that:
  (1) is not essential to the dynamic driving task,
  (2) is performed during automated driving, and
  (3) demands sensory, cognitive, or motoric resources that could 
      otherwise be allocated to vehicle monitoring and control.

Examples include reading, texting, watching videos, document editing, 
and completing professional work. However, the driver must remain available 
as a "fallback-ready user"...

**Classification Framework for NDRTs:**
NDRTs studied in takeover research vary along three independent dimensions:
- Design Type (test-based vs. naturalistic)
- Resource Demand (visual, cognitive, motoric, or combinations)
- Task Purpose (productivity vs. entertainment)

To address differences in how NDRT effects are measured, this review 
emphasizes resource-demand-based classification (visual, cognitive, motoric) 
as the primary analytical framework, while also documenting design type 
(test-based vs. naturalistic) to assess ecological validity of findings.
```

**Improvements:**
- **Defines NDRT** formally with three criteria
- **Clarifies hierarchy**: Primary classification (resource demand) vs. secondary (design type, purpose)
- **Explains why**: Notes that resource-demand framework better explains performance effects

---

### REVISION EXAMPLE 5: Methods Section - Explicit Classification Architecture

#### BEFORE (Current Methods):
```
The investigation was guided by three research questions:
RQ1. What types of NDRTs have been investigated in takeover-performance 
     studies involving conditionally automated driving?
RQ2. How do different NDRT demands influence objective takeover-performance 
     outcomes?
RQ3. Which objective performance metrics are used to evaluate takeover 
     performance?
```

**Problems:**
- RQ1 doesn't specify WHAT "types" means (design? demand? purpose?)
- RQ2 says "demands" but doesn't clarify which dimensions

#### AFTER (REVISED):
```
The investigation was guided by three research questions:

RQ1. What types of NDRTs have been investigated in takeover-performance 
     studies, as classified by design approach (test-based vs. naturalistic) 
     and resource-demand dimensions (visual, cognitive, motoric)?

RQ2. How do NDRTs with different resource-demand profiles (visual, cognitive, 
     motoric, mixed) influence objective takeover-performance outcomes, and 
     do these effects differ between test-based and naturalistic task designs?

RQ3. Which objective performance metrics are used to evaluate takeover 
     performance, and how consistently are these metrics operationalized 
     across studies?

**NDRT Classification Framework:**
NDRTs are classified using three complementary dimensions (Table X):

1. DESIGN TYPE (laboratory control vs. ecological validity):
   - Test-based: Standardized tasks (n-back, Subitizing, arrow detection) 
     designed to isolate specific resource demands
   - Naturalistic: Real-world activities (email, texting, video watching) 
     reflecting actual driver behavior

2. RESOURCE DEMAND (sensory/cognitive load profile):
   - Visual demand: Requires gaze redirection from road
   - Cognitive demand: Requires information processing/decision-making
   - Motoric/manual demand: Requires hand/body engagement
   - Mixed demand: Combination of above (e.g., texting = V+C+M)

3. TASK PURPOSE (work vs. leisure context):
   - Productivity: Work-related, goal-oriented (email, document editing)
   - Entertainment: Leisure, passive consumption (video watching)

Where relevant, multiple classifications apply to single task. For example, 
email writing is a naturalistic task with visual-cognitive-manual demand 
and productivity purpose. This framework enables comparison across studies 
using different NDRT paradigms.
```

**Improvements:**
- **Clarifies RQ1**: Now explicitly asks about classification dimensions
- **Clarifies RQ2**: Now asks about demand dimensions AND test-based vs. naturalistic differences
- **Adds classification table**: Provides explicit framework for readers
- **Shows nesting**: Explains how single task can fit multiple classifications

---

### REVISION EXAMPLE 6: Results Structure - Organize by Classification Framework

#### BEFORE (Current Results subsections):
```
Types of NDRT Used
├─ Test-based tasks (one paragraph)
└─ Naturalistic tasks (one paragraph)

Effects of NDRT Demands on Takeover Outcomes
├─ Visual demand effects (3 pages)
├─ Cognitive demand effects
├─ Manual/motoric demand effects
├─ Mixed visual-cognitive-motoric demand
├─ Entertainment vs. productivity tasks
└─ Post-automation impairment

Metrics of Takeover Performance
└─ [Lists metrics with operationalization differences]
```

**Problems:**
- NDRT classification (test-based vs. naturalistic) separate from demand analysis
- Hard to see: "How do test-based vs. naturalistic tasks compare across demand types?"
- Productivity vs. entertainment analysis buried mid-section

#### AFTER (REVISED Structure):
```
Types and Classification of NDRTs

3.1 Design Approach: Test-Based vs. Naturalistic Tasks
  3.1.1 Test-Based Tasks: Characteristics and Strengths
  3.1.2 Naturalistic Tasks: Characteristics and Strengths
  3.1.3 Comparison of Ecological Validity vs. Experimental Control

3.2 Resource-Demand Analysis: Effects on Takeover Performance

  3.2.1 Visual-Demand NDRTs
    - Mechanism of impairment
    - Effects on reaction-speed metrics (TOT, TTTRT)
    - Effects on safety-margin metrics (TTC)
    - Effects on lane-control metrics (SDLP)
    - Effects on stabilization metrics
    - Comparison across design types (test-based vs. naturalistic)

  3.2.2 Cognitive-Demand NDRTs
    - Mechanism of impairment
    - [Same metric structure]
    - Comparison across design types

  3.2.3 Motoric/Manual-Demand NDRTs
    - [Same structure]

  3.2.4 Mixed Demand (Visual-Cognitive-Motoric) NDRTs
    - [Same structure]

3.3 Task Purpose: Productivity vs. Entertainment
  - Work-related NDRTs vs. leisure NDRTs
  - Comparison across demand profiles

3.4 Operationalization and Measurement

3.4.1 Reaction-Speed Metrics
3.4.2 Safety-Margin Metrics
3.4.3 Lane-Control and Stabilization Metrics
[etc.]
```

**Improvements:**
- **Clear hierarchy**: Design type first, then demand dimensions, then purpose
- **Parallel structure**: Can directly compare (e.g., visual demand in test-based vs. naturalistic)
- **Metrics organized by type**: Not by study, but by functional purpose
- **Easier to map to RQs**: RQ1→Section 3.1; RQ2→Section 3.2-3.3; RQ3→Section 3.4

---

## PART 3: QUICK REFERENCE TABLE

### Checklist for Addressing Professor Feedback

#### **FEEDBACK 1: Abstract-Results Mismatch**

- [ ] **Step 1**: List ALL claims in Abstract
  - Abstract claim: "NDRTs can impair safety margins, lane control, acceleration, post-takeover stabilization"
  
- [ ] **Step 2**: Find explicit evidence in Results for EACH claim
  - Safety margins: ✓ (Visual tasks confirmed)
  - Lane control: ✓ (Visual tasks confirmed)
  - Acceleration: ? (Need to check Results)
  - Post-takeover stabilization: ✓ (Confirmed)

- [ ] **Step 3**: Note where Results show DIFFERENT/LIMITED findings
  - Cognitive tasks: "less uniform effects" → NOT all NDRTs affect all metrics equally
  
- [ ] **Step 4**: Revise Abstract to match actual Results
  - Change "non-driving-related tasks" → "visual and manual NDRTs"
  - Add caveat: "cognitive tasks showed less uniform effects"

- [ ] **Step 5**: Ensure Conclusion doesn't ADD claims not in Abstract
  - Current Conclusion mentions "subjective readiness" → Check if in Results
  - Current Conclusion makes design recommendations → Should be "Future Directions" not "Findings"

#### **FEEDBACK 2: NDRT Definition vs. Classification**

- [ ] **Step 1**: Write a formal DEFINITION of NDRT
  - Currently: Only examples ("reading, texting, watching videos")
  - Should be: Formal definition with 2-3 criteria (what makes a task an NDRT?)

- [ ] **Step 2**: Identify ALL classification systems you use
  - System 1: Test-based vs. naturalistic
  - System 2: Visual, cognitive, motoric, mixed
  - System 3: Productivity vs. entertainment
  - System 4: [Any others?]

- [ ] **Step 3**: Clarify hierarchy
  - Which is PRIMARY classification? (Should be System 2: resource demand)
  - Which are SECONDARY? (Should be Systems 1 & 3)
  - How do they interact? (Show with examples)

- [ ] **Step 4**: Create explicit framework/table
  - Add Table showing the three classification dimensions
  - Show how single task (e.g., email) fits multiple dimensions
  - Cite where each classification comes from (which author proposed it?)

- [ ] **Step 5**: Revise RQ1 and RQ2 to reference framework
  - RQ1: "What types of NDRTs... as classified by [your framework]?"
  - RQ2: "How do different NDRT demands [referring to resource-demand dimension]..."

- [ ] **Step 6**: Reorganize Results to follow framework
  - Start with design-type comparison (test-based vs. naturalistic)
  - Then analyze by resource-demand dimensions
  - Then by task purpose
  - Show all comparisons across design types

---

## PART 4: RED FLAGS TO AVOID IN REVISION

### When you see this... → It's probably a mismatch problem

| Red Flag | What to Check |
|---|---|
| **Abstract says "all NDRTs" but Results only show "visual NDRTs"** | Revise Abstract to specify task types |
| **Conclusion makes recommendations not based on included studies** | Move to "Future Research" section |
| **You use "classification" and "definition" interchangeably** | Clarify: Definition = what is NDRT? Classification = what types exist? |
| **Results section organized by study instead of by framework** | Reorganize by classification dimensions (visual demand, cognitive demand, etc.) |
| **You say "NDRT classification differs across studies"** | Yes! That's the problem. Propose standard framework. |
| **Introduction lists NDRT examples but never defines NDRT** | Add formal definition statement |
| **Methods RQs don't mention classification dimensions** | Revise RQs to explicitly reference your classification framework |
| **Different sections use different NDRT terminology** | Standardize: Use "resource-demand dimensions" consistently |

---

**END OF REVISION GUIDE**
