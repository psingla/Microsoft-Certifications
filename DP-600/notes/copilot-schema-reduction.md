# Copilot: Schema Reduction and Answer Variability

**Clear metadata reduces ambiguity, not variability.**

- **Schema reduction:** When answering a question against a semantic model, Copilot narrows the model metadata to fields relevant to the question.
- Names, descriptions, measures, data types, synonyms, and relationships help Copilot interpret the question and select fields.
- Use clear business names, concise descriptions, correct types, reviewed measures, and unambiguous relationships.
- **AI data schema:** An author-selected subset of the model for supported Copilot question-answering experiences; distinct from question-specific schema reduction. It does not change the underlying model or replace security.
- **Nondeterministic answers:** Even with the same prompt and grounding data, Copilot can produce different outputs. Better metadata improves reliability but does not guarantee identical or correct answers.
- **Validate:** Test common questions and check the selected measure, filters, date basis, and results.

Sources: [Prepare a semantic model for AI](https://learn.microsoft.com/en-us/power-bi/create-reports/tutorial-copilot-power-bi-prepare-model) | [AI data schemas and limitations](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-prepare-data-ai-data-schema) | [Optimize a model for Copilot](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-evaluate-data).
