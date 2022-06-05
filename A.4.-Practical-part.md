## A.4.1. Introduction

In this practical part we will learn to extract terms from a monolingual corpus using both the statistical and linguistic methodology. To do so, we will use some easy-to-use small programs with very simple GUI interfaces. These programs are based on [TBXTools](https://github.com/aoliverg/TBXTools).

### A.4.2. Corpora

To perform these activities you need a monolingual corpus of the language and subject of your interesest. If you need a corpus you can use the following resources:

* [Opus Corpus](https://opus.nlpl.eu/): This is the main repository of freely available parallel corpora. For this activity we need a monolingual corpus. You can download a parallel corpus of your interest in Moses format, and use only the part corresponding to your working language.
* [CCWikipedia](https://github.com/aoliverg/CCWikipedia): This is an easy-to-use tool to compile monolingual corpora from Wikipedia. Refer to the documentation on the [wiki](https://github.com/aoliverg/CCWikipedia/wiki) of the project. 

### A.4.3. Statistical term extraction

In this part we will use the [statistical_extractor](https://github.com/aoliverg/a_practical_course_on_terminology_extraction/tree/main/statistical_extractor) program. The instructions of use can be found in the [README.md](https://github.com/aoliverg/a_practical_course_on_terminology_extraction/tree/main/statistical_extractor#readme) file of the repository.

Before performing these exercices, read throroughly the theory about [terminology extraction](https://github.com/aoliverg/a_practical_course_on_terminology_extraction/wiki/A.1.-Introduction) and about [statistical terminology extraction](https://github.com/aoliverg/a_practical_course_on_terminology_extraction/wiki/A.2.-Statistical-terminology-extraction).

#### a. Basic procedure

Perform the basic statistical term extraction on your corpus. Use a *n_min* of 2 and a *n_max* of 3 or 4. You need a stop word list for your language. Some stopwords are provided in the distribution of statistical_extractor. You can donwload more stopwords from this [link](https://files.pythonhosted.org/packages/1c/cb/d58290804b7a4c5daa42abbbe2a93c477ae53e45541b1825e86f0dfaaf63/stop-words-2018.7.23.tar.gz).

In this basic procedure we will use only stop-words. The config-statistica-extractor.yaml should look something like:

```
project_name: statistical.sqlite
tokenizer: MTUOC_tokenizer_eng #Use the tokenizer for your languager or MTUOC_tokenizer_gen
   #tokenizer name or None
lang: en #write the code of your language
n_min: 2 
n_max: 3 #use 3 or 4
min_freq: 2
stopwords: stop-eng.txt #use the stopwords for your language
   # stopwords file or None
inner_stopwords: None
   # inner stopwords file or None
case_normalization: False
   # True or False
nest_normalization: False
   # True of False
regexp_exclusion: None
   # exclusion file or None
show_frequency: True
   # True of False
```

Run the program and manually evaluate the first **100** term candidates and calculate the % of precision.

#### b. Implementing some improvements

Now we are going to activate the available improvements of the extraction process, namely: inner stopwords, case normalization, nest_normalization and regular expression rejection list. As for the inner stopwords, if there is any available for your languages, create a text file with on word per line (think on conjunctions or other words that are not likely to be in the middle of a term). The config-statistica-extractor.yaml should look something like:

```
project_name: statistical.sqlite
tokenizer: MTUOC_tokenizer_eng #Use the tokenizer for your languager or MTUOC_tokenizer_gen
   #tokenizer name or None
lang: en #write the code of your language
n_min: 2 
n_max: 3 #use 3 or 4
min_freq: 2
stopwords: stop-eng.txt #use the stopwords for your language
   # stopwords file or None
inner_stopwords: YOUR_INNER_STOPWORDS_FILE_NAME
   # inner stopwords file or None
case_normalization: True
   # True or False
nest_normalization: True
   # True of False
regexp_exclusion: True
   # exclusion file or None
show_frequency: True
   # True of False
```

Run the program and manually evaluate the first **100** term candidates and calculate the % of precision.

#### c. Editing stop words, inner stopwords and regular expression rejection list.

Looking at the results, try to improve the results editing the stop words file, inner stop words file and regular expression rejection list. Once edited these files, run the extraction process again and manually evaluate the first **100** term candidates and calculate the % of precision.

### A.4.4. Linguistic term extraction

In this part we will use the [linguistic-extractor](https://github.com/aoliverg/a_practical_course_on_terminology_extraction/tree/main/linguistic-extractor) to perform automatic terminology extraction with the linguistic strategy.

Before performing these exercices, read throroughly the theory about [terminology extraction](https://github.com/aoliverg/a_practical_course_on_terminology_extraction/wiki/A.1.-Introduction) and about [linguistic terminology extraction](https://github.com/aoliverg/a_practical_course_on_terminology_extraction/wiki/A.3.-Linguistic-terminology-extraction).

#### a. Tagging the corpora

The first step to perform linguistic terminology extraction is to POS tag the corpus. Use one of the available POS taggers available in this course.

#### b. Manual creation of the POS pattern list

We need a set of POS patterns to extract the terms. These POS patterns will depend on the language and on the tag set used by the POS tagger. Try to write a list of terms and to express these using the POS patterns described in the theory. We will firstly use this list to perform an extraction process.

#### c. Extraction (I)

Perform a linguistic extraction process using the linguistic-extractor and the POS pattern list created in b. Run the program and manually evaluate the first **100** term candidates and calculate the % of precision.


#### d. Automatic learning of POS patterns

Use the program [POSPatternLearner](https://github.com/aoliverg/a_practical_course_on_terminology_extraction/tree/main/POSPatternLearner) to automatically learn a list of POS patterns. To do so, you'll need:

* Your tagged corpus.
* A list of terms for the language and subject. 

You can get a list of terms from:

* from [TermCat's Terminologia Oberta](https://www.termcat.cat/ca/terminologia-oberta)
* from [IATE](https://iate.europa.eu/). Remember that you can download glossaries from IATE: [https://iate.europa.eu/download-iate](https://iate.europa.eu/download-iate) 
* from a part of the term list obtained in A.4.3.a.

#### e. Extraction (II)

Perform a linguistic extraction process using the linguistic-extractor and the POS pattern learnt in d. Run the program and manually evaluate the first **100** term candidates and calculate the % of precision.

