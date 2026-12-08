# Today's chunking session

Unzip this folder. Open Todays_Chunking_Session.ipynb beside the texts folder. Run cells in order.

The notebook follows the requested lesson: recap, basic chunking and overlap, a real document with a fixed-window failure, paragraph-by-paragraph recursive explanation, recursive retrieval and question/settings exercises, a second real document for semantic splitting, a pronoun-heavy biography for propositions, and a final document for parent–child retrieval. The final appendix contains chunking-only library snippets.

Install the packages listed in requirements.txt if needed. The BGE embedding model downloads on first use. CPU execution is supported. No API key is needed. The optional proposition-regeneration cell downloads a separate Qwen model only if REGENERATE is set to True. Its draft must be reviewed before indexing.

All retrieval comparisons use embedding matrices and NumPy similarity directly. No vector database or generated-answer chain is involved. The demonstrations are selected examples, not a benchmark proving a universal ranking of chunkers. Failure means missing required source evidence in the top retrieved chunk; inspect the actual text and try larger top-k.

The source files are substantial real texts; see SOURCES.md for provenance and transformations. Proposition records are explicitly source-derived, reviewed rewrites. They are not output from a sentence splitter. Source quotations and paragraph links are retained.

Saved outputs were produced by executing cells in order through an in-process IPython shell. This host restricts Jupyter socket startup; interactive kernel startup was not verified here. The main examples and library calls were run, while the optional regeneration flag stays off and the Haystack appendix remains a reference snippet.
