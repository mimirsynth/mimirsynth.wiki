**English** · [Español](Corrector-de-tipos)

# Type corrector

The **Type corrector** tab of [[Vocabulary]] (brain administrators only). It reclassifies **entities left with a generic type** (Object, Organization, Location…) that are really something else.

## Why it exists
Graphiti does not change the type of entities that already exist. If an application was classified once as "Organization" (a typical mistake), it stays that way for ever, even if the ontology improves. The corrector has the **decider** review each entity, with the ontology's types as options, and propose the right one. **You approve**, and the change is **reversible**.

## Requirements
- An **ontology** applied to the brain (otherwise you see a notice: [[Ontology]]).
- A **decider** configured ([[AI providers]]).

## How to use it
1. Under **Entities to analyse** say how many to review (1–1000) and press **Analyse**. A background job is launched (see [[Jobs]]); if it fails, the last error is shown.
2. When it finishes, filter by **State**:
   | State | What is there |
   |---|---|
   | **Proposed** | The decider proposes a type with enough confidence |
   | **Doubtful** | Names that do not look like a concrete entity (paths, options, sentences, versions…). There is no point typing them; you may dismiss them |
   | **No suitable type** | No ontology type fits. If there are many of the same kind, **a type is missing from the ontology** |
   | **Applied** | Already corrected |
   | **Rejected** | The ones you dismissed |
   | **Already correct** | The decider confirms the current type |
3. Adjust **Minimum confidence** with the slider to see only the surest proposals.
4. **Select** the ones you want (there is "select all") and **Apply** or **Reject**.
5. If you make a mistake, **Undo** reverts what was applied.

## Tips
- Start with small batches (50–100) and high confidence (0.9) to trust the decider's judgement; lower the threshold gradually.
- Look at "No suitable type": it is the best clue to which types to add to the ontology.
- If you get many "Doubtful", the ingestor is creating low-quality entities: improve the extraction instructions.
