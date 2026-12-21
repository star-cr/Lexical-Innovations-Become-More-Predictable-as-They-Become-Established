Lexical innovation: code guide

01_COHA_3gram_surprisal.ipynb
  Trains a 3-gram model on each half of COHA, scores the other half and
  summarizes surprisal by word and decade. Training requires licensed COHA
  text; the aggregated scores are included.

02_PMI_entropy.ipynb
  Computes contextual diversity from the 21 included Google Books co-occurrence
  matrices. For each word and decade, it calculates entropy from the normalized
  weights of up to 500 highest positive PMI values.

03_find_new_words.ipynb
  Uses COHA and Google Books frequencies to classify words, estimate emergence
  dates and summarize historical Google Books frequencies by decade.

04_build_data.ipynb
  Combines frequencies, surprisal, contextual diversity, semantic similarity
  and word labels into a word-by-decade history.

05_main.Rmd
  Reads data/analysis/ to reproduce Figures 1, 2 and 4 and fit the mixed-effects
  models in Table 1.

06_preparation_and_supplement.Rmd
  Selects newly emerged forms, semantic-change words and stable controls,
  aligns their timelines, builds the data for 05 and reproduces the supplement.

07_Figure_S4_1.ipynb
  Plots correlations between 3-gram and GPT-2 surprisal across six training
  conditions for Figure S4.1.
