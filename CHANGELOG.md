# Changelog

[日本語](CHANGELOG.ja.md)

## 1.0 (release candidate)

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
