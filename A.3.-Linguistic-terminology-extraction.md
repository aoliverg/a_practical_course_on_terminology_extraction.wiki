## A.3.1. Introduction

Linguistic terminology extraction is based in the search of certain combinations of POS tags in a text. Lets see this idea in an example:

In such cases, the interest rate of the loan will be reduced by 3%.

In the sentece above we have at least one term (interest rate). I we get this sentence tagged:

```
In|in|ADP such|such|ADJ cases|case|NOUN ,|,|PUNCT the|the|DET **interest|interest|NOUN rate|rate|NOUN** of|of|ADP the|the|DET loan|loan|NOUN will|will|AUX be|be|AUX reduced|reduce|VERB by|by|ADP 3|3|NUM %|%|NOUN .|.|PUNCT
``` 

We see that the term has a POS-tag pattern: **NOUN NOUN**. Looking up in a larger corpus for this pattern will lead to the extraction of more terms.

## A.3.2. POS patterns



## A.3.3. Automatic learning of POS patterns

