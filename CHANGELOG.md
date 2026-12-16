# Changelog

[日本語](CHANGELOG.ja.md)

## 1.2 (unreleased)

The required items (M1–M6), the recommended items (R1–R10), and the criteria for determining whether a product meets them are unchanged. Based on reports from the author of the products that switched to 1.1 (Kagitaba 0.8.6 and Rawgenzo 0.4.2), the explanations in Chapters 3 and 6 and one row of the self-check table were revised. The following changes were made.

- An inconsistency in the explanation of R10 was corrected. Version 1.1 said that R10 applies if a record may contain secrets, and the same paragraph gave Rawgenzo as an example of not applying R10 on the grounds that no argument accepts secrets. Rawgenzo's record keeps the arguments the AI passes as they are, even though no argument accepts secrets. Version 1.2 applies R10 to data that may contain secrets as part of how the product works. For data that does not contain secrets as part of how the product works and ends up containing one only when it is supplied, because the values are recorded as they are, the author decides whether R10 applies (Chapter 3, self-check table).
- For checking the request text (R1) against the entry file, Chapter 3 now also recommends checking the case where the product cannot display a value the entry file's instructions call for.
- Chapter 6 now recommends reviewing other instructions in the entry file that name a tag when the instruction to reread is revised.

Declarations of conformance to 1.0 and 1.1 remain valid. There is no deadline for switching to 1.2. A product that conforms to either can switch to 1.2 without correcting its entry file or materials, apart from the spec version and its URL in the opening of the entry file. To claim conformance to 1.2, follow steps 1–4 for 1.1 below, reading “1.1” as “1.2”.

## 1.1 (2026-12-16)

The required items (M1–M6), the recommended items (R1–R10), and the criteria for determining whether a product meets them are unchanged. Based on reports from the author of the three products that had declared conformance to 1.0 (HanaLima, Kagitaba, and Rawgenzo), the explanations, the procedure in Chapter 7, the template, and the self-check table were revised. The explanations added outside the tables in Chapters 2 and 3 and the wording of the template are not part of the criteria. The following changes were made.

- Rereading the entry file now applies only to users of a distributed version. A product the user built from source may display the number of the previously distributed version, and reading that tag misses features added later (Chapter 6, template).
- Chapter 3 now describes checking the request text (R1) against the entry file's reading instructions and checking the request text with unit tests.
- The examples of components under M2 now include the browser an extension runs in and other software called only for particular operations. Software that has no version condition, where only its presence matters, is described under the conditions for use in M4 (Chapter 2, template).
- An example of a CLI tool that does not display its version was added (Chapter 2, template). A product has now declared conformance with a CLI tool in scope, so the description of what has been verified was revised (Chapters 1 and 5).
- Chapter 3 now covers how to search for message text (R5), deciding whether R10 applies from what is recorded, and how R2 relates to component tags.
- Chapter 7 and the self-check table now cover checking R9 after publication. They now state that a component's materials are retrieved for the component version being distributed at the time of the check. Chapter 7 also describes what to write when a declaration includes recommended requirements to be checked after publication.
- Chapter 7 now states that comparing the name list with the index shows only whether an operation in the list is missing from the index. It also calls for checking the conditions for operations that call other software.
- In the template, “features absent from the tag are unavailable” now applies only to features of the main product in a distributed version. A place to list materials that are not used as evidence for operations was added, and the example of what takes precedence in a discrepancy was revised.
- The M5 row of the self-check table now spells out the three distinctions, and the M2 row now includes the retrieval check before the tag is created.

Declarations of conformance to 1.0 remain valid. There is no deadline for switching to 1.1. A product that conforms to 1.0 can switch to 1.1 without correcting its entry file or materials, apart from the spec version in the opening of the entry file. To claim conformance to 1.1, follow these steps.

1. In the opening of the entry file, change the spec version to “the ASSISTANTS.md spec 1.1” (M1). If the entry file gives the spec URL, update it to point to 1.1 as well. You do not need to rewrite the entry file to match the template.
2. Repeat the self-check in Chapter 7 using the new self-check table.
3. Update the self-check record and the declaration in the README to refer to 1.1, and publish a product version with the corrected entry file. The record goes in that tag as described in Chapter 7. The declaration can go in that tag or be written on the development branch after publication. Leave published tags unchanged.
4. Add the checks after publication to the record on the development branch.

If the entry file explains how to read materials for users who built the product themselves, we recommend adding, when you switch, that the instruction to reread does not apply to those users. This is not a condition for conformance.

## 1.0 (2026-12-16)

Version 1.0 is the first formal version and is based on draft 0.3. The required items (M1–M6), the recommended items (R1–R10), the criteria for determining whether a product meets them, and the self-check procedure in Chapter 7 are unchanged. The following changes were made.

- Chapters 1 and 5 now describe what has been verified. The two products that had declared conformance were macOS GUI apps. The CLI tool and library examples have not been verified with actual products. The spec places no restrictions on product type.
- The self-check table now matches the text of the spec. The M4 and M6 rows list all the conditions in the text, and the instructions for choosing the second example now match the procedure in Chapter 7. A row for the R1 steps and source code location was added, along with instructions for recording recommended requirements the product does not meet. The M2 row for checks after publication now also works for products that separate materials by version without using tags.
- Authors of products without a name list or design notes can now fill in the entry file template (reading order, index columns, links to materials). The template now includes a place to explain how to distinguish future plans from implemented features.
- An error in the explanation of R10 was corrected. In the Kagitaba evaluation, the AI refused to accept secrets the user offered to send (Chapter 3).
- Chapter 7 now explicitly calls for recording the request text for R1 in the checks added after publication. It also adds a library as an example of the scope a declaration can cover.

Declarations of conformance to draft 0.3 remain valid, including those that refer to URLs from before the move. There is no deadline for switching to 1.0. To claim conformance to 1.0, follow these steps.

1. In the opening of the entry file, change the spec version to “the ASSISTANTS.md spec 1.0” (M1). If the entry file gives the spec URL, update it to point to 1.0 as well. You do not need to rewrite the entry file to match the template.
2. Repeat the self-check in Chapter 7 using the new self-check table. Before creating the tag, also check that the URL pattern in the entry file works for retrieving the materials for the previous version or the development branch.
3. Update the self-check record and the declaration in the README to refer to 1.0, and publish a product version with the corrected entry file. The record goes in that tag as described in Chapter 7. The declaration can go in that tag or be written on the development branch after publication. Leave published tags unchanged.
4. Add the checks after publication to the record on the development branch. If they show that the product does not meet a required item, remove the declaration from the development branch and publish a corrected version as described in Chapter 7.

## Draft 0.3 (2026-12-15)

Draft 0.3 moved to this repository on 2026-12-16. Only the division of the text into documents and the links changed. The requirements (M1–M6 and R1–R10), the procedure in Chapter 7, the template, and the self-check table stayed the same. The chapter on HanaLima as an example (Chapter 8) and the chapter on what the evaluation shows (Chapter 9) remain in the HanaLima repository.

Before the move, draft 0.3 was published at the following locations. Chapters 1–7 and the appendices are the same at both locations. Declarations of conformance that refer to either URL remain valid.

- `https://github.com/izawa/HanaLima/blob/103eb84962124434a77a6c6022a896f58d1f7dba/docs/25-ai-guide-spec.md` (in Japanese) is cited in the declaration for Kagitaba 0.8.3.
- `https://github.com/izawa/HanaLima/blob/v0.24.1/docs/25-ai-guide-spec.md` (in Japanese) is cited in the declaration for HanaLima 0.24.1.

Draft 0.3 incorporates the results of checking draft 0.2 against two products (HanaLima and Kagitaba). The following changes were made since draft 0.2.

- Products whose scope includes independently versioned components match each component's version to its materials (M2).
- The entry file states what takes precedence when materials disagree with one another or with the source code (M4).
- Three recommended requirements were added. They cover checking which features have not been implemented (R8), looking up the version that introduced a feature (R9), and, for products that handle secrets, specifying what information users are not to share with the AI assistant (R10). The numbering and content of R1–R7 stayed the same.
- Manual check procedures were added as an example of materials (Chapter 5).
- The self-check was split into a record included in the tag and checks added after publication. An example of how to check coverage of all operations in scope was added (Chapter 7).

Declarations of conformance to draft 0.2 remain valid. Authors claim conformance to draft 0.3 only after repeating the self-check (Chapter 7) on a version that meets the revised requirements in M2 and M4. There is no deadline for switching drafts.

## Draft 0.2 (2026-12-15)

Draft 0.2 was published in the HanaLima repository at `https://github.com/izawa/HanaLima/blob/v0.24.0/docs/25-ai-guide-spec.md` (in Japanese). Compared with draft 0.1, draft 0.2 gave the approach a name, made the name, location, and opening of the entry file required (M1), added a requirement for users to get the request text from within the product (R1), and stopped using `llms.txt` as the name of the entry file (Chapter 6).

## Draft 0.1

This was an unpublished draft. It recommended `llms.txt` as the name of the entry file. No products declared conformance.
