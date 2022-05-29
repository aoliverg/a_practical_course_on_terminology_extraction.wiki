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

```
scientific and technical
natural or legal
reconstituted but undiluted
```

Wecan filter them out with a list of inner stop words, that is, a list of words that can not appear inside a term candidate. This list can contain words as: and, or, the, is, are, will, shall, do, does, to, don't, but... (for English)

### A.2.3.b. Case normalization

Sometimes we get term candidates as the following :

```
9    employment policies
2    Employment policies
```

That are in fact the same term and we would like to get (please, note that the frequencies are summed):

```
11   employment policies
```

Or the following example:

```
19   growth potential
1    GROWTH POTENTIAL
```

Willing to get:

```
20   growth potential
```
This strategy is implemented in mostof the automatic term extraction tools, as we will see in the practical part.
 
### A.2.3.c. Nesting detection

Sometimes we get candidates like these:

```
4 protection systems
4 social protection systems
```

The first one is in fact a part of the second one and we would like to get (please, note that the frequencies are not added in this case):

```4 social protection systems```
 
Or as in the following example:

```
3 market segmentation
3 labour market segmentation
```

When we would like to get:

```
3 labour market segmentation
```

In the practical part we will see the implementation of this technique.

### A.2.3.d. Regular expression rejection list

Sometime we get term candidates as the following:

```
15   resources ''
9    elements [ 6
```

These cases are difficult to deal with using stop words lists. TBXTools allows to define a series of [regular expressions](https://docs.python.org/3/howto/regex.html#regex-howto) indicating terms that should be deleted. A list of exclusion regular expressions can contain some expressions as the following:

```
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
```

In the practical part we will see the implementation of this technique and how it influences the results.