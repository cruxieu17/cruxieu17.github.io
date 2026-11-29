# Kartik Shinde

**[cruxieu17.github.io](https://cruxieu17.github.io)** · M.S. Candidate, Artificial Intelligence, University of Washington

I build multi-agent LLM systems, and study whether they actually know what they're saying.

- **Graduate student** at the University of Washington, and collaborator with Oak Ridge National Laboratory
- **120M+ profile** retrieval shipped to production
- **10 peer-reviewed papers**, 3 shared-task wins · ACM SIGHPC student travel grant, SC 2026

## What's on the site

The portfolio is built to be used, not just read. Everything runs locally in the browser; nothing is generated, so nothing about me can be made up.

- **Check me against your role.** Paste a job description; agents split it into requirements and match each to evidence from my record, with receipts where I fit and plain answers where I don't.
- **Try to make it lie.** Type any claim about me; a retriever, verifier and skeptic decide whether to assert, hedge or refuse.
- **What the model actually reads.** The real GPT-2 and GPT-4o (o200k) tokenizers, with a live comparison of what the same sentence costs across languages.
- **One agent, or a team?** A re-enactment of the finding in *Recall Is Not Honesty* (SC 2026): refusal depends on whether agents exchange results; recall depends on whether those exchanges are typed.

## Contact

[kartik@uw.edu](mailto:kartik@uw.edu) · [LinkedIn](https://www.linkedin.com/in/kartik-shinde) · [Google Scholar](https://scholar.google.com/citations?user=nNCDswUAAAAJ&hl=en) · [Résumé](https://drive.google.com/file/d/1eWymXtN1Jo58Vz8A98tLo-Le9badEl51/view?usp=sharing)

---

Single-file static site: `index.html` plus `tok.js` (OpenAI's GPT-2 and o200k tokenizer vocabularies, bundled from [js-tiktoken](https://github.com/dqbd/tiktoken)).
