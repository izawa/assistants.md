## Self-check for the ASSISTANTS.md spec

- Spec — the ASSISTANTS.md spec 1.1 (<pinned URL>)
- Product version — <version>
- Scope — <GUI, CLI, or library and display languages>
- Date checked — <date>

For each recommended requirement the product does not meet, delete the row or write “Not met” in the Result column, in either table. Keep the R10 row and give the reason if R10 does not apply. Delete it if R10 applies. Write “To be checked after publication” for items you will check after publication. If you checked R9 before publishing the tag, delete the R9 row from the table of checks after publication.

| Requirement | Result | Evidence |
|---|---|---|
| M1 `ASSISTANTS.md` at the repository root (including its opening) and instructions on how to ask for help | | |
| M2 Materials are matched to versions (for any independently versioned components that affect operations, the corresponding version or how to read the materials, and whether the author knows of any conditions under which the components and the main product do not work together). Before the tag is created, the URL pattern in the entry file works for retrieving the materials for the previous version or the development branch | | |
| M3 Materials can be found starting from a goal | | |
| M4 Names, the conditions for use, and the cases in which operations are refused can be verified in materials reachable from the entry file. The entry file states what takes precedence when materials disagree with one another or with the source code. If the design notes include the history of decisions or future plans, the entry file explains how to distinguish them from implemented features. If phrases such as “not covered” are used, their meanings are distinguished | | |
| M5 The entry file gives the rules for answering (which version the answer covers, actual names in the order of operations, conditions and the reasons an operation is unavailable, and evidence). It distinguishes three cases: the operation is found to be unavailable, the materials are insufficient to verify the answer, and a similar but different feature is recommended | | |
| M6 If there are generated materials, the release procedure includes a step to check that they match the results of regenerating them, or they are generated at release time from the same source code as the product. For materials written by hand, there is a published rule for when to update them | | |
| Example 1 traced from the entry file (a routine operation) | | |
| Example 2 traced from the entry file (an operation that is unavailable because its conditions are not met). Choose a nonexistent feature instead only if the product never refuses an operation based on conditions. | | |
| Recommended requirements the product meets | | |
| R1 Steps to get the request text and the location in the source code that generates it. If you checked the request text against the entry file's instructions for reading materials by version, the result | | |
| R9 Feature traced (name, version that introduced it, URL of the evidence). If you chose a feature whose changes are not published yet, the feature name and “To be checked after publication” | | |
| If R10 does not apply, the reason why (if the product creates or exports records, it is a good idea to list the fields in those records and explain why they do not contain secrets as part of how the product works, such as the absence of a field or argument that accepts secrets. If a record keeps the values it is given as they are, it is a good idea to add that a secret supplied to the product remains in the record) | | |

### Checks added after publication

- Location of the latest record — <URL>

| What to check | Date checked | Result |
|---|---|---|
| M2 The entry file for the published version can be retrieved. The materials in scope can be retrieved using the method stated in the entry file. For a component whose materials are read at a version different from the main product's, retrieve the materials for the component version being distributed at the time of the check and record that version | | |
| R1 Request text obtained from the distributed product for the version checked | | |
| R9 Result of tracing the feature marked “To be checked after publication” through the changes the entry file points to (feature name, version that introduced it, URL of the evidence) | | |
| Evaluation of the AI assistant's answers | | |
