## A.2.1. Introduction

The basic process of statistical terminology extraction is based in:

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


