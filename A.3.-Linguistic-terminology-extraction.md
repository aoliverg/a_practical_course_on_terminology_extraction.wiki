## A.3.1. Introduction

Linguistic terminology extraction is based in the search of certain combinations of POS tags in a text. Lets see this idea in an example:

In such cases, the interest rate of the loan will be reduced by 3%.

In the sentece above we have at least one term (interest rate). I we get this sentence tagged:


In|in|ADP such|such|ADJ cases|case|NOUN ,|,|PUNCT the|the|DET **interest|interest|NOUN rate|rate|NOUN** of|of|ADP the|the|DET loan|loan|NOUN will|will|AUX be|be|AUX reduced|reduce|VERB by|by|ADP 3|3|NUM %|%|NOUN .|.|PUNCT
 

We see that the term has a POS-tag pattern: **NOUN NOUN**. Looking up in a larger corpus for this pattern will lead to the extraction of more terms.

## A.3.2. POS patterns

The tools that we'll use in the practical part are based on TBXTools. These tools use a very rich formalism for linguistic pattern expression. This formalism uses three fields (one for the word form, one for the lemma and one for the POS tag). In each field strings as well as regular expressions can be used. The use of regular expressions, however, is usually restricted to the field corresponding to the POS tag. The symbol **#** is used to express the field that will be used in the term (word form, or lemma). In the following table we present some examples of patterns along with the explanation:

#||NOUN |#|NOUN	A noun (taking the word form) followed by a noun (taking the lemma)
#||ADJ |#|NOUN	An adjective (taking the word form) followed by a noun (taking the lemma)
|#|NOUN #|of|ADP |#|NOUN	A noun (taking the word form) followed by *of* (with tag Adposition) followed by a noun (taking the lemma).

Of course, the POS tags in the patters depend on the POS tagger and language. As you can see, the formalism is able to get the word form or the lemma of the components of a term candidate. It allows us to extract the lemmata of the terms. But for some taggers and languages some problems for lemmatization may arise. For example, for Spanish a typical POS pattern would be |#|NOUN |#|ADJ. If we have the following sentence in Spanish:

Los abogados de organizaciones públicas y privadas deben comprender la ley parlamentaria y asesorar a sus clientes en consecuencia.

And we tag it we get:

Los|el|DET abogados|abogado|NOUN de|de|ADP organizaciones|organización|NOUN públicas|público|ADJ y|y|CCONJ privadas|privado|ADJ deben|deber|AUX comprender|comprender|VERB la|el|DET **ley|ley|NOUN parlamentaria|parlamentario|ADJ** y|y|CCONJ asesorar|asesorar|VERB a|a|ADP sus|su|DET clientes|cliente|NOUN en|en|ADP consecuencia|consecuencia|NOUN .|.|PUNCT

where the tagger gives us as a lema of *parlamentaria* (feminine singular adjective) the masculine form *parlamentario*, and the extracted term candidate is *ley parlamentario* with an error of concordance between ley (feminine name) and parlamentario (masculine adjective).


So a tipical set of POS patters, for English, using Spacyas a tagger and representing term that are bigram or trigrams would be:

```
|#|NOUN |#|NOUN
|#|ADJ |#|NOUN
|#|NOUN |#|NOUN |#|NOUN
|#|ADJ |#|NOUN |#|NOUN
|#|ADJ |#|ADJ |#|NOUN
|#|NOUN of|of|ADP |#|NOUN
```

## A.3.3. Automatic learning of POS patterns
















