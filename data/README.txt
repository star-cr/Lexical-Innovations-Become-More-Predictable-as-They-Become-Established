Data guide

1. Folders

  analysis/        The only data needed for the main report (05).
  history/         Word histories used by 06 to build analysis/.
  frequency_data/  COHA and Google Books frequencies and COHA genre counts.
  derived/         Word labels, frequencies and surprisal scores used by 04.
  entropy_data/    Google Books co-occurrence matrices and PMI entropy.
  S4_1/            Benchmark inputs and results for Figure S4.1 only.

2. Files by location

Top level of data/
  kenlm_words.csv                    KenLM vocabulary and dictionary flags.
  new_old_COHA30.csv                 COHA labels and dates; Google early absence flag.
  semantic_similarity.csv.gz         Similarity to the 2000s and candidate change dates.

analysis/
  similarity_plot.csv.gz             Figure 1: distribution, trajectories and means.
  examples.csv                       Figure 2: histories of broadcast and gay.
  main_panel.csv.gz                  Figure 4 and Table 1: 11 waves per word per cohort.

history/
  history_1840_1920.csv.gz           Word records by decade, 1840 to 1920.
  history_1930_2000.csv.gz           Word records by decade, 1930 to 2000.

frequency_data/
  freq_1gram_COHA.txt                COHA frequencies by decade for classification in 03.
  google_2012.npz                    Google Books 2012 vocabulary, annual counts and totals.
  coha_genre_counts.csv              Figure S1.2: COHA genre counts and totals by decade.

derived/
  google_labels.csv                  Google word labels and emergence dates.
  google_frequency_by_decade.csv.gz  Historical Google frequencies by decade.
  kenlm_by_decade.csv.gz             Mean 3-gram surprisal and counts (COHA_estimates).
  gpt2_by_decade.csv.gz              Mean GPT-2 surprisal and counts.

entropy_data/Google_cooccurrence/
  1800_1809.npz to 2000_2008.npz     21 sparse matrices in google_2012.npz word order.
    Each file stores the upper triangle after summing both directions and
    retaining counts of at least 100. The diagonal is halved so 02 restores
    the symmetric counts by adding the transpose. Lower counts and separate
    directions are not recoverable.

entropy_data/PMI_entropy/
  PMI_entropy_500_coomin100.csv      Top-500 PMI entropy by word and decade.
    02 recomputes the values and compares them with this file, or creates it if absent.

S4_1/
  kenlm_benchmark.csv.gz             3-gram surprisal under six training conditions.
  gpt2_benchmark.csv.gz              GPT-2 surprisal for comparison.
  Figure_S4_1_points.csv             Figure S4.1: 600 correlations and sample sizes.
  Figure_S4_1.pdf                    PDF of Figure S4.1.
