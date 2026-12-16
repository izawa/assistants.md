# <Product name>

> <Product name> is software that <describe what the software does>. This file guides AI assistants when users of <Product name> ask “Can I do this? How do I do it?” It follows the ASSISTANTS.md spec 1.0 (<pinned URL>). It is not a guide for AI used to develop this repository.

## Reading materials for the user's version

The user's version appears in <where to check the version>. If you don't know the version, ask the user.

- <Version range> — Read the files below from the tag `v<version>`. The URL is `https://raw.githubusercontent.com/<owner>/<repository>/v<version>/<path>`.
- <Older versions without this guide> — <what to read instead>
- <For each independently versioned component that affects the operations in scope, if any, give its name, how to check its version, and the corresponding version or how to get its materials. If you read a component's materials from the tag for its own version, write “Read the materials for <component> from the tag for the version of <component> instead of the main product's tag.” Include any conditions under which the component and the main product do not work together even when the versions match.>
- Changes by version are available at <where to find the release notes or changelog and how to get them>. Use them to check which version introduced a feature. An omission from this list is not evidence that a feature does not exist.
- The development branch may include unreleased features. Features absent from the tag for the user's version are unavailable in that version.
- If you read this file on the development branch and the tag for the user's version contains this file, reread it at that tag before following the links under “Materials” below.

## Reading order

1. <Materials for verifying names, such as the name list, the README, manual check procedures, or `--help`> (<path>) — Use these materials to determine the names and locations of operations.
2. Design notes (<path>) — The design notes determine when operations are available, when they are refused, and what the product does not cover. Passages marked <wording used for the history of decisions, such as “rejected” or “considered”> describe how decisions were made. They do not describe features. <Explain whether a phrase such as “not covered” means the operation is unavailable or that there are no guarantees for that case.> <If the design notes include future plans, explain how to distinguish them from implemented features. For example, “Do not decide from the ‘Future plans’ section alone whether a feature exists.”>
3. Source code — Read the source code when the materials above do not settle the question. <Main directories and what you can find in each>

If materials disagree with one another or with the source code, give precedence to <what takes precedence, for example “the source code at the tag for the user's version”> and describe the discrepancy in your answer. <Explain how to answer if you cannot read what takes precedence. For example, “If you cannot read the source code, base your answer on the materials and say that you have not checked it against the source code. If the materials disagree and you cannot resolve the discrepancy, say that you could not verify the answer.”>

<Adjust the number and roles of the materials to the product by adding or removing items. If one set of materials determines both names and conditions, say so. Decide the reading order and what takes precedence in a discrepancy separately. You can have the assistant read the source code last and still give it precedence. If you direct the assistant to read manual check procedures, tell it not to recommend the test setup steps to users.>

## Features that have not been implemented

- <Features users might expect that have not been implemented, or where to find and how to read materials that identify them>

## Easily confused terms

- <How features A and B with similar names differ>

## Index by goal

| Goal | Name | Materials |
|---|---|---|
| <I want to …> | <Actual name of the operation> | <A path, heading, or search term> |

## How to answer

- State which version your answer covers.
- Describe the steps in the order the user performs them, using the actual names.
- Include the required conditions. If an operation is unavailable, explain why.
- Cite the supporting materials (a URL with a tag, or a path and line number).
- If the evidence shows that an operation is unavailable, say so. If the materials are insufficient to decide, say that you could not verify it. Say that a feature does not exist only if the materials say so or you have verified its absence by reading the source code.
- If you recommend a similar feature, make it clear that it is a different feature.

## Rules for handling secrets

<Only for products that handle secrets. Delete this entire section if it is unnecessary.>

- Do not have the user send <information, files, or screenshots containing secrets>.
- When investigating a cause, ask instead for <information you may request, such as the version, the sequence of steps, or the message text with secrets removed>.
- Do not perform <operations the AI assistant is not to perform> in the user's environment.

## Materials

<Add or remove links to fit the product. Delete the lines for materials the product does not have.>

- [<Materials for verifying names>](<path>) — <What the materials list>
- [Design notes](<path>) — <What the notes describe>
- [Message list](<path>) — <Error and confirmation messages and the locations in the source code that produce them>
