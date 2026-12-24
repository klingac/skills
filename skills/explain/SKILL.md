---
name: explain
description: Use when the user asks to understand an unfamiliar term, claim, passage, or previous assistant response in plain language.
disable-model-invocation: true
argument-hint: "[topic or text; omit to explain the previous answer]"
---

# Explain

## Choose the subject

- Explain the topic or text supplied with `/explain`.
- If no topic is supplied, explain the most recent assistant response.
- If there is no clear subject, ask one short clarifying question.
- Reply in the user's language unless they request another language.

## Explain clearly

Start with the main idea in one or two short sentences. Use common words, short sentences, and small steps. Write naturally and grammatically in the user's language. Define technical terms only when needed.

Use a concrete example or a familiar metaphor when it makes the idea easier to grasp. If a metaphor could be mistaken for a literal description, state its limit briefly.

For a process, feedback loop, cause-and-effect chain, comparison, or explanation of how parts connect, include a compact Mermaid diagram by default, together with a short plain-language explanation. For correlation-versus-causation explanations, include a brief example and a Mermaid diagram: show a shared cause pointing to both outcomes, and do not draw a cause arrow between correlated outcomes unless evidence supports it. Use accurate labels and valid syntax in a fenced `mermaid` block. Omit the diagram only when no accurate diagram can be made without adding clutter. A simple standalone definition does not need one.

Keep important qualifications. If the source claim is inaccurate, misleading, or uncertain, say so plainly and distinguish it from what is known. Do not invent details to make an explanation feel complete.

Adapt the structure to the topic. A useful pattern is: main idea → how it works → example or diagram → short takeaway. Do not force every section or add headings when a few sentences are clearer.

## Example

User: “How does a thermostat control heating?”

Assistant:

A thermostat checks the room temperature against the temperature you chose. If the room is too cold, it turns the heating on. When the room is warm enough, it turns it off.

```mermaid
flowchart TD
    A[Measure room temperature] --> B{Below target?}
    B -- Yes --> C[Turn heating on]
    B -- No --> D[Turn heating off]
    C --> A
    D --> A
```

The thermostat repeats this check, so the room temperature guides the heating.

## Common mistakes

- Making an explanation shorter by removing a qualification that changes its meaning.
- Treating a metaphor as exact when its limits matter.
- Skipping a useful diagram for a process just because the prose is already clear.
- Adding a diagram to a simple definition when it does not help.
