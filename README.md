# Wrenfield: chart review

**Live: https://jamesming.github.io/wrenfield-review/**

A review screen for an AI agent that checks a patient's chart before a visit. The agent finds overdue tests and conditions the records may support. A doctor decides what to approve, and a second person signs off on anything that changes a diagnosis.

What you can do on the page:

- Approve or decline each suggestion on its own. The second reviewer only sees what the doctor approved.
- Read the evidence behind each suggestion, including where an outside fax disagrees with the doctor's own note.
- Try to add a diagnosis the chart doesn't support, and see it refused.
- Watch the graph behind the screen run, node by node.

The patients are synthetic, and the page replays a recording of a real run of the graph. It is not medical software and gives no medical advice.

Built with React and TypeScript, bundled to this one HTML file.
