---
name: New Addon Suggestion
description: Suggest a new addon or feature for RLC-MyAddon
title: "[Suggestion]: "
labels: ["enhancement", "suggestion"]
body:
  - type: markdown
    attributes:
      value: |
        Thanks for taking the time to suggest a new addon! Please fill out the form below.
  - type: textarea
    id: description
    attributes:
      label: Description
      description: What should this addon do?
      placeholder: Describe the addon idea clearly...
    validations:
      required: true
  - type: textarea
    id: rationale
    attributes:
      label: Why is this needed?
      description: Explain the problem this addon solves or the value it adds to the RLC Hub experience.
      placeholder: e.g., "It would help players manage X more efficiently..."
    validations:
      required: true
  - type: textarea
    id: additional-context
    attributes:
      label: Additional Context
      description: Add any other context, mockups, or references here.
---
