# Real texts used in this session

1. **Darwin, On the Origin of Species, first edition (1859), Chapter I, Variation under Domestication.** A continuous opening extract (34 paragraph blocks, about 8,400 words). Original paragraph order and text retained; line wraps within paragraphs normalized to spaces. Source: https://www.gutenberg.org/files/1228/1228-h/1228-h.htm . Plain-text source downloaded from https://www.gutenberg.org/cache/epub/1228/pg1228.txt . Used for fixed, overlapping and recursive chunking.

2. **NOAA JetStream, Types of Thunderstorms.** Substantive article prose, headings and lists, about 1,130 words; navigation, download links and image captions omitted. The readable file preserves paragraph breaks. The flat version changes only whitespace and retains exactly the same word sequence. Source: https://www.noaa.gov/jetstream/tstrmtypes . Retrieved 8 December 2026. Used for recursive versus semantic splitting. This is a federal educational source, not generated weather prose.

3. **Sarah Knowles Bolton, Famous Men of Science (1889), Sir Isaac Newton chapter.** The whole chapter (about 5,000 words) and a continuous opening childhood excerpt (about 620 words) are supplied. Source: https://www.gutenberg.org/cache/epub/35489/pg35489-images.html . Plain-text source: https://www.gutenberg.org/cache/epub/35489/pg35489.txt . Line wrapping normalized inside paragraphs. The propositions are source-derived rewrites, clearly separated from the historical source. Each reviewed proposition includes an exact supporting source quote and paragraph number. A raw Qwen draft and its prompt are retained separately; the draft was incomplete and did not consistently resolve references, so it was corrected and supplemented for class.

4. **Darwin, On the Origin of Species, first edition (1859), Chapter III, Struggle for Existence.** Whole chapter, about 6,200 words. Same source as item 1. Used for parent–child retrieval and the cats–mice–humble-bees–red-clover chain. This is a historical source account, not a current scientific fact-checking exercise.

## Chunking API references

- LlamaIndex semantic splitting: https://developers.llamaindex.ai/python/examples/node_parsers/semantic_chunking/
- LlamaIndex hierarchical chunks: https://developers.llamaindex.ai/python/framework-api-reference/node_parsers/hierarchical/
- LlamaIndex token and sentence splitters: https://developers.llamaindex.ai/python/framework/module_guides/loading/node_parsers/modules/
- LangChain RecursiveCharacterTextSplitter: https://reference.langchain.com/python/langchain-text-splitters/character/RecursiveCharacterTextSplitter
- Haystack DocumentSplitter: https://docs.haystack.deepset.ai/docs/documentsplitter

The Haystack snippet is reference-only and is not required or executed in the main lesson. Proposition regeneration is optional; the main run uses explicitly reviewed records.
