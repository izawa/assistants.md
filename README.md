# The ASSISTANTS.md spec

[日本語](README.ja.md)

Instead of writing a manual for people to read from start to finish, a product author can have the user's AI assistant read materials in the product's repository and answer questions. We call this the ASSISTANTS.md approach. The user gives the AI assistant the URL of the entry file `ASSISTANTS.md`, the version they use, and what they want to do. The AI assistant follows the directions in the entry file, reads the materials and source code for that version, and answers.

This repository publishes the ASSISTANTS.md spec, which sets out the requirements a product meets when it adopts this approach. The spec sets conditions on the materials. It does not require the AI to answer correctly.

For an introduction with a worked example from HanaLima and a diagram of the materials, see [the introduction page](https://izawa.github.io/assistants.md/).

- [SPEC.md](SPEC.md) contains the English translation of the spec.
- [templates/ASSISTANTS.md](templates/ASSISTANTS.md) is the entry file template.
- [templates/self-check.md](templates/self-check.md) is the self-check table.
- [PRODUCTS.md](PRODUCTS.md) lists products that declare conformance.
- [CHANGELOG.md](CHANGELOG.md) lists the changes in each version.

The current version is 1.1.

## How to adopt the approach for your product

1. Read Chapter 2 of [SPEC.md](SPEC.md) (required items M1–M6).
2. Copy [templates/ASSISTANTS.md](templates/ASSISTANTS.md) to the root of your product's repository as `ASSISTANTS.md` and fill in the `<…>` placeholders.
3. In the README, give the URL of the entry file and explain what users give their AI assistant.
4. Copy [templates/self-check.md](templates/self-check.md), follow the self-check procedure in Chapter 7 of the spec, and publish the results.
5. Write a declaration of conformance in the README. Refer to the spec with a URL pinned to a tag or commit. The tag URL for 1.1 is `https://github.com/izawa/assistants.md/blob/v1.1/SPEC.md`.

Copy the templates from the raw files. GitHub's rendered view hides some of the `<…>` placeholders.

Authors declare conformance themselves. Neither the maintainers of this repository nor anyone else reviews or certifies products.

## Versions and tags

- Tags take the form `v1.0`. Published tags are never moved. Versions before 1.0 were drafts (0.1–0.3).
- The first number increases (for example, from 1.0 to 2.0) if a change to the requirements or to how they are judged means that products that conformed to the previous version cannot conform without correcting their entry file or materials. A change that only calls for updating the spec version and repeating the self-check does not count.
- For all other changes, the second number increases (for example, from 1.0 to 1.1). These changes include adding recommended requirements, expanding explanations, and revising the template and self-check table.
- Typos and factual errors are corrected on `main`. The corrections are recorded in the changelog and included in the next version.
- Declarations of conformance to earlier versions or drafts remain valid. Before the move to this repository, draft 0.3 was published in the HanaLima repository. [CHANGELOG.md](CHANGELOG.md) lists the previous URLs.

## Languages

The Japanese documents are the originals. The English documents are translations. If the two differ, the Japanese documents take precedence.

## Background and evaluation

The approach originated in [HanaLima](https://github.com/izawa/HanaLima), a macOS app. [HanaLima's docs/23](https://github.com/izawa/HanaLima/blob/v0.24.1/docs/23-ai-readable-manual.md) (in Japanese) describes the rationale and records the evaluation of AI answers. [Chapter 9 of HanaLima's docs/25](https://github.com/izawa/HanaLima/blob/v0.24.1/docs/25-ai-guide-spec.md) (in Japanese) summarizes what the evaluation does and does not show. Only HanaLima has run an evaluation that compares groups, and no such evaluation has been run for CLI tools or libraries.

## Feedback and changes

To give feedback, open an issue in this repository. For feedback on a requirement, include its ID (such as M2 or R8), the product and operation that caused difficulty, and why the current wording does not let you determine whether the product meets the requirement. The author decides whether to accept the change and explains the decision in the issue. Accepted changes are recorded in the changelog.

To list a product that declares conformance in [PRODUCTS.md](PRODUCTS.md), open an issue or a pull request. Listing is not required for conformance.

## License

The text of the spec (the files outside `templates/` in this repository) is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The template and self-check table in `templates/` are published under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), so you can copy and modify them without attribution.
