---
# These are optional metadata elements. Feel free to remove any of them.
status: "{draft | proposed | deferred | planned | in-progress | blocked | passed | failed | waived}"
date: {YYYY-MM-DD when the requirement was last updated}
short name: easily readable short name like apk-mgm, tour-pln, vis-pln
---

# <!-- short title, representative of the requirement -->

## Statement
➥ Write a single, testable requirement statement that specifies observable behavior or conditions. Use clear and active language focused on "what" the system must do, not "how" it will be implemented.

The system shall...

💡 Tips:
- Use normative language (e.g., "shall") for mandatory requirements and avoid vague qualifiers like "reasonable" or "suitable."

## Rationale
💬 _Why the requirement exists — its value, intent, and the problem it addresses._

➥ Tie the requirement to business objectives, user needs, compliance obligations, or risk mitigation. Indicate key stakeholders and consequences of not meeting the requirement.

💡 Tips:
- Keep the rationale concise (one to three sentences) and avoid repeating the statement.
- Mention any assumptions/dependencies that affect the requirement’s necessity.

## User Journey
Describe the step-by-step experience of the user interacting with this specific requirement.

💡 Tips:
- Entry Point: Where does the user start?
- Action: What is the primary interaction?
- System Response: How does the system acknowledge the action?
- Outcome: What is the final state for the user?

## Data Flow Diagram (DFD)
Map the movement of data specifically for this requirement.

💡 Tips:
- Source: (e.g., User Input, External API)
- Process: (e.g., Validation, Transformation, Calculation)
- Data Store: (e.g., Database, Cache)
- Output: (e.g., UI Update, Webhook, File)

## Use Case Diagram
Describe the relationship between Actors and the System for this requirement.

## Acceptance Criteria
➥ List verifiable criteria that constitute success for the requirement. Specify observable outputs, numeric thresholds, timing constraints, and pass/fail conditions. Use a short table for clarity, and reference specific test cases or data when available.

💡 Tips:
- Make each criterion independently verifiable and unambiguous; prefer criteria that can checked with a yes/no result.
- Use precise units, tolerances, and sample sizes for non-functional attributes (e.g., latency, throughput, accuracy).
- Id format: Use short name with the suffix ac. Example, apk-mgm-ac1, apk-mgm-ac2, tour-pln-ac1

## Verification Method
Test | Analysis | Inspection | Demonstration | Other

➥ Briefly describe the verification approach. For Tests, reference test procedure IDs or suites; for Analysis, state models and assumptions; for Inspection or Demonstration, describe artifacts or scenarios to be examined.

💡 Tips:
- If multiple methods apply, indicate primary and secondary methods and their triggers.

## More Information
➥ Provide supporting context, links, and references that help implementers and verifiers understand the requirement.

💡 Tips:
- Note any open issues, assumptions, or pending decisions that could affect the requirement.
