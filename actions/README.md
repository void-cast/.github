# Organization Custom Actions

This directory contains reusable composite actions for the Void Cast organization.

## How to Use

Reference an action from any repo in the org:

```yaml
steps:
  - name: Example
    uses: void-cast/.github/actions/example-composite@main
    with:
      name: 'World'
```

## Adding a New Action

1. Create a new directory under `actions/` (e.g., `actions/my-action/`).
2. Add an `action.yml` file defining the action's inputs, outputs, and steps.
3. See [GitHub docs on composite actions](https://docs.github.com/en/actions/creating-actions/creating-a-composite-action) for details.

## Available Actions

| Action | Description |
|--------|-------------|
| `example-composite` | Minimal example composite action (for reference) |
