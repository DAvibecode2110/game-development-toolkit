# Workflow: Component Regeneration

Use only when the component is demonstrably independent.

1. Identify exact component, asset/file, and boundary.
2. Confirm dimensions, anchor/pivot, parent/container, export/import contract, and dependencies.
3. List neighboring and global properties that are immutable.
4. Specify only the allowed component changes.
5. Explicitly prohibit changes to parent layout, global style, and unrelated assets.
6. Ask Codex to return the replacement plus evidence that integration boundaries remain unchanged.
7. Check the component and its surroundings.
8. If any neighboring layout shifts or the boundary proves false, reject the component-only approach and use full regeneration.
