# Contributions from Letter 09 onward

Leave the initial deposit in `archive/` unchanged. Create a numbered directory only when a contribution is received. For example, the first new entry will use `009/`.

1. Save the submitted files in `009/original/`, retaining their names, directory structure, and bytes.
2. Copy [the context template](context-template.json) to `009/context.json`. Record only information known to the curator. Use `null` for unknowns and an empty array when it is known that no items apply. Exclude private or unrelated session data.
3. Store any verification material in `009/verification/`. Keep later revisions separate from the original.
4. Update the chronological lists in `index.html` and `README.md`. Append a record to `archive.json` with the context path, original files, and any verification files. Use relative paths. Add each new file's SHA-256 digest to both the record and `SHA256SUMS`, then check the committed copies.

The curator maintains these records. Contributors can choose any format and need not complete a form. See the [collection notes](../COLLECTION.md).
