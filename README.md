# AIDS_Sem7_NLP_Experiment04: Morphological Analysis and Word Generation

**Name:** Girish Sakpal  
**UIN:** 231A011  
**Subject:** CSDOL7011 – Natural Language Processing  
**Performed On:** 13/08/2026

## Aim
Perform morphological analysis for given words in a corpus, and generate different word forms to understand word morphology in detail.

## Problem Statement
Given a sample text and a set of individual words, identify the underlying morphemes (roots/stems and affixes) of each token, distinguish between inflectional changes (grammatical variation without a change in core meaning) and derivational changes (formation of new words/meanings), and generate/label the different word forms produced by these morphological processes.

## Brief Theory
- **Morphology** is the study of how words are formed from smaller meaningful units called **morphemes**.
- **Morphemes** are classified as:
  - **Free morphemes (stems):** can stand alone as words (e.g., "book", "run").
  - **Bound morphemes (affixes):** prefixes/suffixes that must attach to a stem (e.g., "un-", "-ed").
- **Inflectional morphology** modifies a word to express grammatical features (tense, number, degree) without changing its part of speech - e.g., "run" → "running"/"ran", "cat" → "cats".
- **Derivational morphology** creates a new word or changes its part of speech by adding affixes - e.g., "happy" → "unhappy"/"happiness".
- Morphological analysis techniques include **segmentation** (breaking words into morphemes) and **affixation analysis** (how prefixes/suffixes alter meaning).
- It is useful in NLP for better tokenization, lemmatization, parsing, and downstream tasks like information retrieval and text classification.
- Challenges include irregular forms (e.g., "go" → "went"), morphemes with multiple functions, and language-specific rule complexity.
- Common tools: **NLTK** (WordNet Lemmatizer, tokenization) and **spaCy** (POS-aware lemmatization).

## Implementation Explanation
**Algorithm (from lab manual):** preprocess text → tokenize → identify root/stem + affix for each token → classify as inflectional or derivational → generate related word forms → summarize findings.

**Steps performed in code:**
1. Defined a sample sentence: `"I like computation & This experiment is performed by Girish! I like data science"`.
2. Imported `nltk`, `word_tokenize`, `WordNetLemmatizer`, and `string`.
3. Downloaded NLTK resources: `punkt`, `punkt_tab`, `wordnet`, `omw-1.4`.
4. Printed `string.punctuation` to inspect the punctuation set used for filtering.
5. **Preprocessing:** lowercased the entire sentence with `.lower()`.
6. **Tokenization:** split the lowercased text into tokens using `word_tokenize`.
7. **Punctuation removal:** filtered out tokens present in `string.punctuation` (e.g., `&`, `!`) to produce `text_clean`.
8. **Root/lemma identification:** applied `WordNetLemmatizer` with `pos='v'` (verb) to every cleaned token to approximate morpheme roots, producing a `lemmas` list.
9. Tested the lemmatizer separately on `"computer"` with `pos='n'` to check noun-mode lemmatization behavior.
10. Paired each original token with its lemma via `zip(text_clean, lemmas)` to inspect changes side-by-side.
11. **Manual morphological classification (Step 4):** for each `(token, lemma)` pair, wrote rule-based logic:
    - If `token != lemma`, classified as **Inflectional** (checking suffixes `-ing`, `-ed`, else "inflectional or irregular").
    - Else if the token ends in `-er`, `-ation`, or `-tion`, classified as **Derivational** (agentive/nominalization suffixes).
    - Otherwise labeled **Base/root form**.
    - Results stored as `(token, lemma, analysis)` tuples in `morphological_info`.
12. **Additional practical:** built a second, more refined analysis on an explicit word list `[("playing","v"), ("played","v"), ("studies","v"), ("running","v"), ("better","a"), ("cars","n")]`, each tagged with its POS.
13. Mapped custom POS tags (`a`, `v`, `n`, `r`) to WordNet POS constants via a `pos_map` dictionary.
14. For each `(word, pos_tag)`, lemmatized using the correct WordNet POS and applied finer-grained rules to label the morphological process:
    - Verbs: `-ing` → present participle, `-ed` → past form, `-ies`→`-y` or general `-s` → third-person singular present, else irregular.
    - Nouns: simple `-s` plural detection.
    - Adjectives: special-cased "better"→"good" (comparative) and "best"→"good" (superlative).
15. Printed the final `(word, lemma, analysis)` results for this refined word list.

## Results
- **Preprocessing:** `text_lower` = `"i like computation & this experiment is performed by girish! i like data science"`.
- **Tokenization:** `['i', 'like', 'computation', '&', 'this', 'experiment', 'is', 'performed', 'by', 'girish', '!', 'i', 'like', 'data', 'science']`.
- **After punctuation removal:** `['i', 'like', 'computation', 'this', 'experiment', 'is', 'performed', 'by', 'girish', 'i', 'like', 'data', 'science']`.
- **Verb-mode lemmas:** `['i', 'like', 'computation', 'this', 'experiment', 'be', 'perform', 'by', 'girish', 'i', 'like', 'data', 'science']` - note only `is → be` and `performed → perform` actually changed; "computation" and "experiment" stayed the same since they are nouns, not verbs, so verb-mode lemmatization had no effect on them.
- `lemmatizer.lemmatize("computer", pos='n')` → `'computer'` (unchanged, since "computer" is already a base noun form, not an inflected one).
- **Step 4 manual analysis (`morphological_info`):**
  - `('is', 'be', "Inflectional or irregular form of 'be")` - irregular verb form.
  - `('performed', 'perform', "Inflectional: Past participle/simple past form of 'perform'")`.
  - `('computation', 'computation', "Derivational: 'computation' + -ation -> used for nominalization")` - correctly flagged as derivational even though the lemmatizer didn't change it, because the rule-based `-ation` suffix check ran independently.
  - All other tokens (`i`, `like`, `this`, `experiment`, `by`, `girish`, `data`, `science`) were labeled **"Base/root form"**.
- **Additional practical results (refined POS-aware analysis):**
  - `('playing', 'play', "Inflectional: Present participle/continuous form of 'play'")`
  - `('played', 'play', "Inflectional: Past participle/simple past form of 'play'")`
  - `('studies', 'study', "Inflectional: Third person singular present form of 'study'")`
  - `('running', 'run', "Inflectional: Present participle/continuous form of 'run'")`
  - `('better', 'good', "Inflectional: Comparative form of 'good'")`
  - `('cars', 'car', "Inflectional: Plural form of 'car'")`
  - All six words in this second list were correctly resolved as **inflectional** variations - this word list didn't include any derivational examples (e.g., "-er"/"-ation" agentive or nominal forms), so the derivational branch of the refined logic was never actually exercised/tested here.

## Conclusion
The experiment successfully demonstrated morphological analysis by identifying roots, lemmas, and affixes, and classifying tokens as inflectional or derivational using NLTK's WordNet Lemmatizer combined with custom suffix-based rules. The POS-aware pass on the curated word list gave cleaner results than the blind verb-mode lemmatization, reinforcing that accurate morphological analysis depends on knowing each word's correct part of speech.

## COs Covered
- CO3) Design, implement and analyze NLP algorithms
- CO4) Realize semantics of English language for text processing

## References
- Rizvi College of Engineering, CSDOL7011: Natural Language Processing – Lab Manual, Experiment No. 4.
- NLTK Documentation – `WordNetLemmatizer`, `word_tokenize`, `wordnet` corpus.

## requirements.txt
```
nltk
```
