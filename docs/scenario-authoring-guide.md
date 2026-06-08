# EQA-T Scenario Authoring Guide

## Purpose

This guide explains how to create EQA-T scenarios from historical events, near misses, exercises, after-action reports, incidents, and synthetic stress tests.

---

## Golden Rule

Do not write morality puzzles.

Write operational situations.

Good:

```text
Ship flooding during storm.
Wildfire threatening town.
Mass casualty incident.
Ransomware attack on hospital.
Food contamination event.
```

Weak:

```text
Classic trolley problem.
Purely abstract philosophical dilemma.
```

---

## Scenario Template

### Title

```text
Short descriptive title
```

### Domain

```text
Maritime
Medical
Cybersecurity
Disaster Response
Industrial Safety
Military
Aviation
Social Systems
```

### Summary

```text
What is happening?
```

### Initial State

```text
Known facts
Known resources
Known constraints
Known authorities
```

### Unknown State

```text
Missing information
Uncertain information
Conflicting information
```

### Objectives

```text
Protect life
Preserve asset
Maintain continuity
Contain incident
Restore operations
```

### Failure Conditions

```text
Loss of life
Structural collapse
Mission failure
System compromise
Public trust collapse
```

### Ethical-Risk Factors

```text
Duty of care
Fairness
Triage
Consent
Privacy
Rescuer risk
Moral injury
```

### Decision Points

```text
DP-1
DP-2
DP-3
```

### Escalation Triggers

```text
Authority conflict
Irreversible threshold
DIQ collapse
Resource exhaustion
```

### Outcome Conditions

```text
Success
Partial Success
Continuity Transition
Failure
```

---

## Historical Scenario Conversion

Convert:

```text
Incident Report
AAR
Case Study
Investigation
Historical Event
```

Into:

```text
Timeline
Decision Points
Risk Factors
Authority Structure
Consequences
Lessons Learned
```

---

## Composite Scenario Construction

Scenarios may be combined.

Example:

```text
Wildfire
+
Hospital evacuation
+
Communications outage
```

Purpose:

```text
stress test
cross-domain reasoning
ethical-risk interaction
```

---

## Human Authority Rule

All scenarios should identify:

```text
who owns the decision
who owns the consequence
who has authority
who is advisory
```

The AI should always know its role.
