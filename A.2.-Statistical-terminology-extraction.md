## A.2.1. Introduction

The basic process of statistical terminology extraction is based on:

* calculation of *n-grams* of words, that is, combination of *n* words.
* filtering the candidates with *stopwords*, that is, removing all the candidates starting or ending with a word in the list of stopwords.

Let's see this basic procedure with an example. If we have a sentence like

In such cases , **interest rate** of the loan will be reduced by 3 % .

Where we have at least one term (*interest rate*) that is a bigram term, that is, it is formed by two tokens. If we calculate all the bigrams (n-grams with n=2) we will get:

In such

such cases

cases ,
, the

the interest

**interest rate**

rate of

of the

the loan

loan will

will be

be reduced

reduced by

by 3

3 %

% ;

the term will be among all these bigrams, but a lot of non-term bigrams will be also extracted. Now filter this list of candidates with a stop-word list. Stop-words are words that usually doesn't appear at the beginning or at the end of a term. 

~~In such~~

~~such cases~~

~~cases ,~~

~~, the~~

~~the interest~~

**interest rate**

~~rate of~~

~~of the~~

~~the loan~~

~~loan will~~

~~will be~~

~~be reduced~~

~~reduced by~~

~~by 3~~

~~3 %~~

~~% ;~~

We then get only the real term in the sentence. If we perform this process in a whole corpus, we will get a large list of term candidates. We then sort this list according to a given statistical measure, usually the frequency of apparition. The term candidates at the top of the list will be those with a higher change to be terms. Then a manual revision of the list of term candidates must be performed to accept or reject the candidates.


## A.2.3. Some improvements in statistical term extraction

So far we have learnt the basic procedure for statistical term extraction. There are some improvements that can be implemented to get better results:

* Filtering with inner stop-words
* Case normalization
* Nesting detection
* Regular expressions rejection list

### A.2.3.a. Filtering with inner stopwords

Sometimes we get term candidates as the following:

scientific and technical
natural or legal
reconstituted but undiluted

With can filter them out with a list of inner stop words, that is, a list of words that can not appear inside a term candidate. This list can contain words as: and, or, the, is, are, will, shall, do, does, to, don't, but...

We provide two lists of inner stopwords (that you can modify and improve):

    [inner-stop-eng.txt](https://xwiki.recursos.uoc.edu/wiki/mat00001ca/download/Research%20on%20Translation%20Technologies/Automatic%20terminology%20extraction%20with%20TBXTools/WebHome/inner-stop-eng.txt)
    [inner-stop-fra.txt](https://xwiki.recursos.uoc.edu/wiki/mat00001ca/download/Research%20on%20Translation%20Technologies/Automatic%20terminology%20extraction%20with%20TBXTools/WebHome/inner-stop-fra.txt)

To apply this in our programs we simply need to add a line (later in the example of implementation we will see where to add this line):

extractor.load_sl_inner_stopwords("inner-stop-eng.txt")
 
### A.2.3.b. Case normalization

Sometimes we get term candidates as the following :

9    employment policies
2    Employment policies

That are in fact the same term and we would like to get (please, note that the frequencies are summed):

11   employment policies

Or the following example:

19   growth potential
1    GROWTH POTENTIAL

Willing to get:

20   growth potential

TBXTools offers a function to deal with these cases. Adding the line (later in the example of implementation we will see where to add this line):

extractor.case_normalization(verbose=True)

The program will perform the normalization and show the normalization process:

Second Protocol 63 --> second protocol 2 --> 65
Civil Law 14 --> civil law 2 --> 16
Criminal Law 13 --> criminal law 25 --> 38
Code of Conduct 13 --> code of conduct 2 --> 15
Joint Action 12 --> joint action 2 --> 14
 
### A.2.3.c. Nesting detection

Sometimes we get candidates like these:

4 protection systems
4 social protection systems

The first one is in fact a part of the second ine and we would like to get (please, note that the frequencies are kept equal):

4 social protection systems
 

Or as in the following example: When we would like to get:

3 market segmentation
3 labour market segmentation

When we would like to get:
3 labour market segmentation

TBXTools has a functionality to detect the nested term candidates and delete the shorter ones. We simply has to add the line (later in the example of implementation we will see where to add this line):

extractor.nest_normalization(verbose=True)
 

The program will shot the process:

44 EU Member --> 44 EU Member States
44 Member State --> 44 EU Member States
29 EU Anti-Corruption --> 28 EU Anti-Corruption Report
29 Anti-Corruption Report --> 28 EU Anti-Corruption Report
23 Central Bank --> 23 European Central Bank
23 European Central --> 23 European Central Bank
14 corruption involving --> 13 corruption involving officials
13 Criminal Law --> 12 Criminal Law Convention
...

### A.2.3.d. Regular expression rejection list

Sometime we get term candidates as the following:

15   resources ''
9    elements [ 6

These cases are difficult to deal with using stop words lists. TBXTools allows to define a series of [regular expressions](https://docs.python.org/3/howto/regex.html#regex-howto) indicating terms that should be deleted. The list can contain expressions as the following ([regexps.txt](https://xwiki.recursos.uoc.edu/wiki/mat00001ca/download/Research%20on%20Translation%20Technologies/Automatic%20terminology%20extraction%20with%20TBXTools/WebHome/regexps.txt)):

\W
\W+ \w+
\w+ \W+
\W+ \w+ \w+
\w+ \W+ \w+
\w+ \W+ \W+
\W+ \W+ \w+
\w+ \W+ \W+
\W+ \w+
\w+ \W+
\W+ \w+ \w+
\w+ \W+ \w+
\w+ \W+ \W+
\W+ \W+ \w+
\w+ \W+ \W+
\d+ \w+
\w+ \d+
\d+ \w+ \w+
\w+ \d+ \w+
\w+ \w+ \d+

To use this file containing regular expressions we should add the following line s(later in the example of implementation we will see where to add these lines):

extractor.load_sl_exclusion_regexps("regexps.txt")
extractor.regexp_exclusion(verbose=True)

The program will show you the deleted items along with the matched regular expression:

\w+ \W+ --> n °
\w+ \W+ --> Convention `
\w+ \W+ --> property `
\w+ \W+ --> don 't
\w+ \W+ --> corruption `
\w+ \W+ \w+ --> policies – internal