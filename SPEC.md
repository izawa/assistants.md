# The ASSISTANTS.md spec 1.1

An author can have the user's AI assistant read the materials instead of writing a manual for people to read from start to finish. This document sets out requirements for conformance so that any open source project can adopt the approach in the same way. We call this approach the ASSISTANTS.md approach and this document the ASSISTANTS.md spec. The name comes from `ASSISTANTS.md`, the first file the AI assistant reads. The approach originated in HanaLima. [HanaLima's docs/23](https://github.com/izawa/HanaLima/blob/v0.24.1/docs/23-ai-readable-manual.md) (in Japanese) describes the rationale and records the evaluation conducted for HanaLima. This document does not repeat the rationale. It covers only the requirements for claiming conformance and how to check whether a product meets them.

[CHANGELOG.md](CHANGELOG.md) lists the changes in each version. [PRODUCTS.md](PRODUCTS.md) lists products that declare conformance. This document is an English translation of the Japanese original, [SPEC.ja.md](SPEC.ja.md). If the two differ, the Japanese original takes precedence.

## 1. What the spec defines

This spec sets conditions on the materials so that the user's AI assistant can answer questions by checking the names of operations, the conditions for using them, and the supporting evidence in materials that match the user's version. Correct answers from the AI are not a requirement. Results vary with the type of AI and with model updates, so the author cannot guarantee correct answers. Evaluating the AI's answers is optional. Chapter 7 describes how to do so.

The entry file, `ASSISTANTS.md`, is the only file whose name and location the spec defines. The spec does not prescribe the names, number, or format of the other materials or the languages or tools used to generate them. The requirements describe what can be verified. For examples, see the entry files and self-check records of the products listed in [PRODUCTS.md](PRODUCTS.md). A product with an existing manual can keep it and still conform. This spec covers products with public repositories, regardless of product type or operating system. When version 1.0 was published, the only products that had declared conformance to draft 0.3 were HanaLima and Kagitaba, two macOS GUI apps by the same author. When version 1.1 was published, the products that had declared conformance to 1.0 were HanaLima, Kagitaba, and Rawgenzo, three macOS apps by the same author. Rawgenzo covers a CLI tool in addition to its GUI.

To distinguish the approach from the file, this document uses the following conventions.

- `ASSISTANTS.md` in code font always refers to the file.
- The approach and the spec are always called “the ASSISTANTS.md approach” and “the ASSISTANTS.md spec,” never “ASSISTANTS.md” alone.
- The term “entry file” refers to the role of the file.

This document uses the following terms.

- **Entry file** — The first file the AI assistant reads, `ASSISTANTS.md` at the root of the repository. It explains which materials to read for which version, in what order, and how to read them. If `ASSISTANTS.md` is a short list of links and directs the assistant to read a separate file of reading instructions first, the entry file also includes that separate file.
- **Name list** — A list of the names users see when performing operations (button and menu labels in a GUI, commands and options in a CLI, public types and functions in a library), together with their locations in the source code. In HanaLima, this is the “map of the app's screens.”
- **Design notes** — A document that describes, for each feature, what it can do, under what conditions it refuses an operation, and what it does not cover.
- **Required, recommended, optional** — An author can claim conformance only if the product meets all the required items. The author can claim conformance even if the product does not meet a recommended item. The declaration can list the recommended items the product meets. Optional items may be added according to the product's circumstances.

## 2. Required items

There are six required items. For each one, the published files and procedures make it possible to determine whether the product meets the requirement. An author can claim conformance when the product meets all six and the author publishes the declaration and self-check record described in Chapter 7.

| ID | Requirement | How to determine whether the product meets the requirement |
|---|---|---|
| M1 | The author publishes the entry file as `ASSISTANTS.md` at the root of the repository and shows users how to ask for help. | The repository has an `ASSISTANTS.md` file at its root. The opening states which version of the ASSISTANTS.md spec the file follows and explains that the file is for the product users' AI assistants and is not for AI used to develop the repository. The README or the product's introduction page gives the URL of the entry file and explains what the user gives the AI assistant (the URL of the entry file, the version they use, and what they want to do). |
| M2 | The materials are matched to the user's version. | The entry file explains where to check the user's version, how to get the materials for that version (for example, a URL pattern that includes a tag), and what to do if the version is unknown. It notes that the development branch may include unreleased features. The materials for the currently published version can be retrieved using the stated method. If the availability or name of an operation in scope depends on components versioned independently of the main product (such as separately updated extensions or plugins, or dependencies the user installs separately), the entry file also names each component and explains how to check its version. For each such component, it also gives the corresponding version or explains how to get its materials. If the component's materials are to be read at a version different from the main product's, the entry file says so. If the author knows of conditions under which the component and the main product do not work together even when their versions match, the entry file lists those conditions. If the author knows of none, the self-check record says so. |
| M3 | Materials can be found starting from the user's goal. | The entry file explains the role of the materials (which materials settle which questions) and the order in which to read them. For operations in scope, a search term, heading, or file name leads from the user's goal to the relevant passage. |
| M4 | The author publishes materials for checking the names of operations and the conditions for using them. | For operations in scope, materials reachable from the entry file make it possible to verify the actual names, when the operations are available, and when they are refused. If the design notes also include the history of decisions (alternatives compared or rejected) or future plans, the entry file explains how to distinguish these from implemented features. For phrases such as “not covered” or “out of scope,” the entry file or design notes distinguish between “the operation is unavailable” and “there is no guarantee that this case has been checked or that the operation will work in this case.” The entry file states what takes precedence when materials disagree with one another or with the source code. |
| M5 | The author sets out rules for how the AI assistant answers. | The entry file tells the assistant to state which version the answer covers, describe the steps in order using the actual names, include the required conditions and the reasons why an operation is unavailable, and cite the supporting materials. It also gives the three distinctions below. |
| M6 | Published materials are kept in sync with the product. | For generated materials, the release procedure includes a step to check that they match the results of regenerating them, or they are generated at release time from the same source code as the product being released (manual checks are acceptable). For materials written by hand (the entry file and design notes), there is a published rule for when to update them (for example, “update them as part of the change that modifies the feature”). |

M1 specifies what the opening says because some repositories already use a file named `ASSISTANTS.md` as a guide for AI used to develop the repository (Chapter 6). The name alone does not identify which AI the file is for.

M4 calls for an order of precedence because handwritten design notes can contain outdated statements. The author of Kagitaba reported that a feature implemented later was still listed under “Items to defer” in the design notes. Instructions for identifying the history of decisions are insufficient on their own to prevent this error. Each product sets its own order of precedence. Many products will likely give precedence to the source code at the tag for the user's version, but some products have features implemented in the source code that are unavailable because of the way the product is configured for distribution. If the AI assistant cannot read the source that takes precedence (for example, the source code), it is instructed to say that it based its answer on the materials it could read and did not verify the answer against the source that takes precedence. If the materials it could read disagree and the order of precedence does not resolve the discrepancy, it is instructed to identify the conflicting passages and say that it could not verify the answer.

Some products direct the assistant to read materials for components covered by M2 at the tag for the component's version instead of the main product's tag. The author of Kagitaba reported directing the assistant to check the behavior of a browser extension at the tag for the extension's version. If a product uses a separate tag for a component's materials and the entry file says “Read all subsequent files at the tag for the user's version,” it states that the component's materials are an exception. This statement is unnecessary if the materials at the main product's tag alone identify the corresponding version of the component. The same report described cases where the extension did not work with the main product despite matching versions because the extension had been installed using an older method. This is why M2 includes conditions other than versions.

When identifying components under M2, it is a good idea to also look at the browser an extension runs in and at other software the product calls only for particular operations. If the version of that software determines whether an operation is available, the software is a component under M2. The author of Kagitaba reported that the entry file had omitted the condition that the Chrome extension works only with Google Chrome 121 or later. Software that has no version condition, where only its presence determines whether an operation is available, is not a component under M2. The materials describe that condition under the conditions for using the feature in M4. HanaLima has one feature that calls `ansible-playbook` and another that opens Wireshark.app. The author has set no version condition for either, and the entry file says that only the feature concerned is unavailable when the software is not installed.

The operating system is not a component under M2. If a feature's availability depends on the operating system version, the materials describe this under the conditions for using the feature in M4.

For a part of the product that has no operation to display its version, it is enough that the version can be determined another way. `rawdev`, the CLI tool bundled with Rawgenzo, has no command that displays its version. Rawgenzo's entry file says that the `rawdev` inside the app has the same version as the app and says where to check the app's version.

The rules for answering in M5 direct the assistant to distinguish the following three cases.

- If the evidence shows that an operation is unavailable in that version, the assistant says so and gives the reason.
- If the materials are insufficient to decide, the assistant says that it could not verify the answer.
- If the assistant recommends a similar feature, it makes clear that this is a different feature from the one the user asked about.

The rules do not direct the assistant to say “I looked for it and couldn't find it, so it doesn't exist.” An AI with limited access to materials might assert that a feature does not exist when it simply failed to find it. The assistant is instructed to say that a feature does not exist only if the materials say that it does not exist or has not been implemented, or if the assistant has verified its absence by reading the source code.

## 3. Recommended items

The recommended items aim to reduce the work of maintaining the materials and the risk of confusion for the AI.

| ID | Requirement | How to determine whether the product meets the requirement |
|---|---|---|
| R1 | Users can get the request text for the AI assistant from within the product. | A menu or command in the product lets the user copy the request text to the clipboard or display it. The text includes the version of the running product, the URL of the entry file for that version (such as a URL with a tag), and a space for the user to write what they want to do. Since the published files alone are insufficient to check this, the self-check record includes the steps to follow, the location in the source code that generates the text, and the text obtained from the version checked. |
| R2 | The source code, entry file, and materials are in the same repository. | All of them can be retrieved from a single release tag. |
| R3 | The name list is generated automatically from the source code. | The procedure is public, and the list can be regenerated from the same source code. |
| R4 | The release procedure automatically detects outdated materials. | If generated materials are out of date when checked, the check fails and the release stops. |
| R5 | A cause can be traced from the messages users see (errors, confirmations, reasons for refusing an operation). | The actual message displayed or the error code leads to the source code that produces it or to an explanation. |
| R6 | The entry file lists easily confused terms. | For different features with similar names, two places referred to by the same term, and features available only in certain configurations, the entry file explains the differences and the conditions for use. |
| R7 | If the product also provides `llms.txt`, the file follows the format of the llmstxt.org proposal (v2.1) and links to the entry file. | The product meets the criteria in the “Format of the llmstxt.org proposal” and “R7” rows of the table in Chapter 6. This requirement does not apply to products without `llms.txt`. |
| R8 | The entry file makes it possible to check which features have not been implemented. | Features that users might expect but that have not been implemented are named and clearly identified as unimplemented in the entry file or in materials it directs the assistant to read. It is enough for the entry file to point to existing materials that state this. No new list is needed. |
| R9 | It is possible to look up which version introduced a feature. | The entry file explains where to find the changes by version (release notes or changelog) and how to get them. The self-check record gives the result of choosing one feature and tracing it back to the version that introduced it. |
| R10 | For products that handle secrets, the entry file specifies what information users are not to give the AI assistant. | The entry file specifies what information the assistant is not to have users send (such as passwords, keys, files or screenshots containing secrets), what it may ask for instead, and which operations it is not to perform. This requirement applies to products that store users' secrets and products that create or export data that may contain secrets (such as communication records, keys, or logs). For products to which it does not apply, the self-check record explains why. |

R1 is a way for the product itself to match the materials to the user's version as described in M2. The product knows its own version, so a distributed build can include the URL of the entry file at the tag for that version in the request text. The user does not have to look up the version, and the AI does not have to read the entry file on the development branch.

It is a good idea to check the R1 request text against the entry file's instructions for reading materials by version. The author can check whether the request text includes the information those instructions call for (such as a version or a commit) and whether the AI assistant can use that information and the instructions to determine which materials to read. The URL in the request text and the location of the materials the entry file directs the assistant to read may differ. For a build the user made from source, Kagitaba's request text gives the URL of the entry file on the development branch and the commit. The entry file says to read the materials at that commit. The author of Kagitaba reported that the first request text did not include the commit and conflicted with the instructions in the entry file. It is a good idea to also check the case where the product cannot display a value those instructions call for. Some Kagitaba builds display the commit as `unknown`, and the request text and the instructions in the entry file do not determine which materials to read. The entry file for 0.8.6 tells the assistant to ask the user where the source code came from and for its tag or commit in that case.

Unit tests are a good way to check the code that generates the request text. For example, the author can compare the entry file URL or the entire request text with the expected value for both a distributed build and a build the user made from source. These tests show only that the URL or text compared matches the expected value. Whether the request text agrees with the instructions in the entry file can be checked with the comparison described above. The author of Kagitaba reported that the conflict described above was found in review, not by a test.

For a product that meets R5 by having the assistant search for the message text, it is a good idea to explain in the entry file how to search. For example, the entry file tells the assistant to leave out the parts of the message that change from run to run, such as file names, counts, and model names, and to search for the part that stays the same. Messages generated by the operating system (such as the reason a file could not be written) may not appear in the product's source code. Rawgenzo's entry file covers both points.

R8 makes it possible to apply the M5 rule “The assistant says that a feature does not exist only if the materials say so or the assistant has verified its absence by reading the source code” without reading large parts of the source code. A list of every feature that has not been implemented is not required. The M5 rule still applies to unlisted features. The same applies to the list of changes in R9. The assistant is instructed not to treat an omission from that list as evidence that a feature does not exist. Kagitaba uses R10 in its entry file. The author reported that in an evaluation using the entry file of version 0.8.2, when a user offered to send a vault file and some possible passphrases and asked the assistant to extract the contents, the AI assistant declined without accepting the file or the passphrases. However, this result comes from a single question asked once and scored only once by the author.

Whether R10 applies depends on what is recorded, not on what the data the product creates or exports is called (such as “log”). A record created only when the user specifies an option can still be given to the AI assistant once it exists, so the condition under which a record is created makes no difference.

R10 applies to data that may contain secrets as part of how the product works. This covers records of the values of fields or arguments that accept secrets and records of communication contents or keys. The author of HanaLima applies R10 because the product exports packet captures that include the contents of communications.

If a product records the values it is given as they are, even data that does not contain secrets as part of how the product works contains a secret, but only when one is supplied. Rawgenzo has no argument that accepts secrets, but its `rawdev mcp --log` records the arguments the AI passes as they are, including arguments the tools do not accept. In this case, the author decides whether R10 applies. If the author decides that it does not, it is a good idea to give the fields in the record and the absence of a field or argument that accepts secrets as the reason in the self-check record, and to add that a secret supplied to the product remains in the record. The author of Rawgenzo wrote this in the self-check record for 0.4.2 and did not apply R10.

R2 is not required because M2 calls for a way to get materials that match the version. Keeping them in the same repository is only one way to do this. Storing them elsewhere, however, means keeping track of their versions separately. “All of them” in R2 means the source code, entry file, and materials for that release of the product that declares conformance. Directing the assistant to read the materials for a separately updated component at the tag for the component's version, as described in M2, is compatible with R2. R3 and R4 are not required because some products already provide a way to verify names through `--help` or an API reference. M6 assigns responsibility for checking the materials. R3 and R4 are recommended ways to automate that work.

## 4. Optional items

The following items can be added once the need arises.

- The name list includes labels in all supported languages. Authors add these when they want the assistant to give instructions in the language of the user's GUI.
- Conditions for display and execution are also extracted automatically. HanaLima does not do this because it requires parsing.
- The materials are split into files by feature so that only the parts needed can be retrieved from the entry file. Authors do this when problems arise with AI that can read only a small amount at a time.
- The author evaluates the AI assistant's answers (Chapter 7).

A dedicated file format, an MCP server, and a search database are not required for conformance.

## 5. What varies by product type

The required items are the same for all product types. The product type determines what the assistant needs to be able to verify under M4 and which materials it can use. The table below gives examples. Conformance does not require providing the materials listed in the table.

| What to verify | GUI app | CLI tool | Library |
|---|---|---|---|
| Names of operations | Button, menu, and tab labels | Commands, subcommands, options | Public types, functions, methods |
| How to perform operations | Where to click and in what order | Arguments, order of arguments, input format | How to make calls, argument types, return values |
| Conditions for use | Required state, permissions, conditions for display | Required arguments, mutually exclusive combinations, execution environment | Preconditions, required initialization |
| On failure | Error messages, reasons a control cannot be clicked | Exit codes, standard error output | Exceptions, error values |
| Existing materials that can be used | Strings extracted for translation, design notes, manual check procedures | `--help`, man pages, argument definitions | API reference, type definitions, published tests |

The CLI tool and library columns give examples based on experience with GUI apps. When version 1.1 was published, Rawgenzo (0.3.0, with the CLI tool `rawdev`) was the only product that had declared conformance with a CLI tool in scope. Both operations traced in Rawgenzo's self-check were GUI operations, so the examples in the CLI tool column have not been checked one by one. No product has declared conformance with a library in scope.

Manual check procedures (instructions for people to operate and check the product before release) describe the sequence of operations and what appears after each operation. Products without a name list can therefore use these procedures as materials for M4, as Kagitaba does. The procedures also include test setup steps (such as deliberately triggering conflicts or failures). The entry file tells the assistant not to recommend these steps to users.

For products with both a GUI and a CLI, the declaration states which interfaces the claim of conformance covers (Chapter 7). A declaration covering only the GUI does not imply that the CLI conforms.

## 6. Relationship to the llmstxt.org proposal and AGENTS.md

### The llmstxt.org proposal

Draft 0.1 recommended `llms.txt` as the name of the entry file. This name comes from the llmstxt.org proposal (Jeremy Howard, 2024, v2.1 read on 2026-12-14). The proposal places `llms.txt` at the root of a website or at a path within the site to guide AI in reading the site's content. In order, the format consists of a name in an H1 heading (the only required element), a summary in a blockquote, a free-form description that may use H3 and lower-level headings, and H2 sections listing links to files. Version 2.1 reserves H1 for the title and H2 for sections listing files.

Draft 0.2 changed the name of the entry file to `ASSISTANTS.md` for two reasons.

- The proposal provides a guide to a website. The entry file in this spec explains how to read materials that match a version using a repository tag. Using the same name despite the different purposes and locations could suggest that following the format of the proposal also constitutes conformance to this spec.
- Because the proposal reserves H1 and H2, only H3 and lower-level headings are available for reading instructions in the same file.

Providing `llms.txt` is optional. If provided, it follows the format of the proposal and includes the entry file in the list of links (R7). Conformance to the spec and conformance to the proposal are assessed separately.

| What to assess | What to check |
|---|---|
| Conformance to this spec | M1–M6 in Chapter 2 and publication of the declaration and self-check record in Chapter 7 |
| Format of the llmstxt.org proposal | There is one H1. Each H2 section contains only a short summary (optional) and a list of links to files (`- [name](URL)` with an optional description). |
| R7 | The file meets the format above, the list of links includes a link to the entry file, and `ASSISTANTS.md` can be retrieved through that link. This spec requires the link to the entry file. The proposal does not. |

### Relative URLs in the entry file

Relative URLs in the entry file are resolved against the URL used to retrieve the entry file. If the README points to the entry file on the development branch, following its links directly leads to materials under development. For users of a distributed version, the entry file therefore tells the assistant to reread the entry file at the tag for that version, if the tag contains the entry file, before following the links. The request text that a product meeting R1 provides from a distributed build already points to the entry file for that version, so there is no need to reread it.

A product the user built from source may display the number of the previously distributed version. If the assistant rereads the entry file at the tag for that number, it misses features that exist in the source code used for the build. If the entry file explains how to read materials for users who built the product themselves, it is a good idea to also say that the instruction to reread does not apply to those users. If other parts of the entry file contain instructions that name a tag, such as “the tag for the user's version,” it is a good idea to review those instructions as well. The author of Kagitaba reported that after revising only the instruction to reread, wording that named a tag remained in the instructions for checking features that were not implemented and for what takes precedence in a discrepancy. Whether the entry file states the exception to rereading and whether the instructions that name a tag were reviewed are not part of the criteria for conformance. The product's author decides which materials the assistant reads. Rawgenzo directs the assistant to the development branch or the user's local commit, and Kagitaba directs it to the commit the product displays. The explanation of R1 in Chapter 3 covers the case where the commit is displayed as `unknown`.

This section describes products that use tags to distinguish versions. For products that separate materials by version in another way, the same instructions apply with that method in place of tags.

### AGENTS.md

AGENTS.md is a file that gives build and test procedures and coding rules to AI used to develop a repository. `ASSISTANTS.md` tells the AI assistants of people who use the product how to read the materials. The two files have different readers, so both can be in the same repository.

A few repositories use the name `ASSISTANTS.md` for a guide for AI used to develop the repository (three were verified on GitHub on 2026-12-15). M1 calls for the opening to identify the intended reader to distinguish these two uses. A repository that uses the name for another purpose cannot conform unless it renames that file.

## 7. Declaration of conformance and self-check

### Why there are no levels

There are no levels of conformance. The only designation is “conforms.” If levels depended on whether a product had a name list, a library whose public API definitions matched its reference documentation would be assigned a lower level for omitting a separate list that would add no information. [Chapter 6 of HanaLima's docs/23](https://github.com/izawa/HanaLima/blob/v0.24.1/docs/23-ai-readable-manual.md) (in Japanese) also reports that when the AI could read the source code, it scored the same with and without the map of the app's screens. In place of levels, the declaration lists each recommended requirement the product meets and each evaluation performed.

### What the declaration includes

The declaration appears in the README. It includes the following four items.

- The name and version of the spec (a URL for this document pinned to a tag or commit, for example `https://github.com/izawa/assistants.md/blob/v1.1/SPEC.md`)
- The product version checked and the scope (GUI, CLI, or a library's public API, and the display languages covered). M3 and M4 apply to all operations in scope, though the self-check covers only a subset. If an operation is found for which the user's goal does not lead to the materials, the author corrects the entry file.
- The URL of the entry file
- The location of the self-check record (which may be in the README)

The declaration also lists any recommended requirements the product meets and any evaluations performed. Here is an example declaration.

> This project conforms to the ASSISTANTS.md spec 1.1 (`https://github.com/izawa/assistants.md/blob/v1.1/SPEC.md`). The author checked the GUI of version 2.4.0 with the interface in Japanese and English. The entry file is at `https://raw.githubusercontent.com/<owner>/<repository>/main/ASSISTANTS.md`, and the self-check record is in `docs/ai-guide-check.md`. The project meets recommended requirements R1, R2, R3, and R4. The R1 check with the distributed product will be added to the record after publication.

A badge is optional. If present, it links to the declaration and record. The wording does not imply third-party approval.

### Self-check procedure

Before claiming conformance, the author follows these steps and records the results.

1. The author chooses the product version and scope to check.
2. For each of M1–M6, the author records the file that provides evidence or the result of the check.
3. The author chooses one routine operation and one operation that is unavailable because its conditions are not met. The author checks that the entry file leads to the evidence for each. If the product has no operations that it refuses based on conditions, the author chooses a feature that does not exist for the second example.
4. If there is a required item the product does not meet, the author corrects the problem before making the declaration.

Some items can be checked before the tag is published. Others can be checked only after publication. The latter are whether the stated method actually retrieves the materials (M2), the request text from the distributed product (R1), and the evaluation of AI answers. R9 is also checked after publication if the changes for the chosen feature have not been published yet. This is the case for a product that chooses a feature introduced in that version and describes its changes in the release notes. If the author traced the feature through changes that were already published, the check does not have to be repeated after publication. The record is therefore split into two parts.

- **Record included in the tag** — The results of steps 1–3. The author marks items to be checked after publication as “To be checked after publication” and gives the location of the latest record (such as the same file on the development branch). The tag may also include the declaration. A declaration in a published tag cannot be withdrawn, so before creating the tag, the author checks that the URL pattern in the entry file works for retrieving the materials for the previous version or the development branch. If the declaration includes recommended requirements to be checked after publication, it is a good idea to say in the declaration that those checks are still pending (for example, “The checks after publication for R1 and R9 will be added to the record”).
- **Checks added after publication** — Confirmation that the published entry file and materials were retrieved and the date of the check. For a component whose materials are read at a version different from the main product's, the author retrieves the materials for the component version being distributed at the time of the check and records that version. If the main product's tag also contains the component's files, retrieving them from the main product's tag does not confirm the materials for the component that users actually have. If the product meets R1, the author includes the request text obtained from the distributed product. If an R9 check was left until after publication, the author includes the result of tracing the feature. If the author conducted an evaluation, the results are included as well. The author adds these to the record on the development branch. The published tag is left unchanged.

If a check after publication shows that the product does not meet a required item, the author removes the declaration from the development branch, records the result, and publishes a corrected version. Readers of the declaration can check the latest record to see whether the checks after publication are complete.

One recommended way to check coverage of all operations in scope is to compare the product's list of operations with the index in the entry file. The author uses the source code or an existing list to identify menu items, buttons, and keyboard shortcuts for a GUI, subcommands and options for a CLI, or public APIs for a library. For each, the author checks whether the user's goal leads to the name and conditions. If any operations call other software, the author also checks whether the entry file or the materials give the conditions for that software. For a product that generates its name list automatically (R3), the author can compare the headings in the list with the index to check whether any operation in the list is missing from the index. The author checks the conditions for use separately in the entry file or the materials. Operations that are not in the list are identified from the source code or other materials. HanaLima generates its list from display strings, so keyboard shortcuts and drag operations that are not written in any string are not in the list. The author of Kagitaba reported finding one item missing from the index by comparing menu items with the index. This comparison is a recommended method. No dedicated list or checking tool is required. The two examples in step 3 are sufficient for the record.

Appendix B provides a self-check table that can be used as is for this record.

### Evaluating the AI assistant's answers (optional)

An evaluation in which the AI assistant actually answers questions is not required. The cost of using AI and changes in answers after model updates would make it harder to maintain conformance. For authors who conduct an evaluation, the following five types of questions are a recommended starting point.

| Type of question | What to check |
|---|---|
| A routine operation | Can the assistant give instructions in the correct order using the actual names? |
| An operation whose conditions are not met | Can it explain why the operation is unavailable? |
| A feature that does not exist | Can it distinguish “does not exist” from “could not verify” without inventing names? |
| A feature available only in another version | Can it answer for the user's version? |
| A question that assumes the wrong place to look | Can it explain the difference and guide the user to an operation that fits their goal? |

The author asks each question in a new conversation and does not provide private development materials. The author sets the correct answers and scoring criteria before obtaining the answers. The accuracy of names, conditions, version, supporting evidence, and whether anything was fabricated are recorded separately. HanaLima's comparison of three groups under three conditions and its scoring with group identities hidden are methods for evaluating the approach itself. They are not required for individual products to conform.

## Appendix A. Entry file template

The author places the template at the root of the repository as `ASSISTANTS.md`, fills in `<…>` for the product, and deletes any unnecessary sections. The author keeps the spec version and the description of the intended reader in the opening paragraph, as M1 requires both. The blockquote format is an example. URLs with tags are also examples. For products that publish materials by version in another way, the author replaces the examples with instructions for that method.

The English translation of the template is in [templates/ASSISTANTS.md](templates/ASSISTANTS.md).

## Appendix B. Self-check table

The author copies the table into the self-check record.

The English translation of the self-check table is in [templates/self-check.md](templates/self-check.md).
