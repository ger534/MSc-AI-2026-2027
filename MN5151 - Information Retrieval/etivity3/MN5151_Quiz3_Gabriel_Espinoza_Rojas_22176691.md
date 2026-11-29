1. For the queries below,  can we still run through the intersection in time O(x+y), where x and y are the lengths of the postings lists for Brutus and Caesar? If not, what can we achieve?

Q1. Brutus AND NOT Caesar
Q2. Brutus OR NOT Caesar

Even professor Manning is asking us to think about this ourselves (video 7 5 The Boolean Retrieval Model 14 06 https://youtu.be/TIN_02pJU-Y?t=494):

In the absent of straight answers or hints, I find myself a bit lost, so I think walking through this might give me some insights.

Taking the values (borrowed from the book, Figure 1.3):

Brutus −→ 1 2 4 11 31 45 173 174
Caesar −→ 1 2 4 5 6 16 57 132

(posting lists sorted)

For Q1, we use "Brutus" and look for DocIDs that are not "Caesar". 1 is discarded, 2 is discarded, 4 is discarded. At DocID 11 things get more interesting, my intuition would be to advance the pointer at 'Caesar' to the next number equal or bigger than 11, if it is equal, 11 gets discarded, if not, it is the first element that fulfill the search conditions. In this case, I advance the "Caesar" pointer to 16, store [11] and advance the "Brutus" pointer to 31 and I repeat the previous statement until one of the postings is exhausted. So, I believe yes, the complexity is O(x+y)

For Q2, I don't believe it is that simple, to fulfill the condition 'OR NOT Caesar' looking at the postings lists for "Brutus" and "Caesar" is not enough, I would also need to look at all the other postings lists for all the other terms in the dictionary, take would make the complexity O(N) with N being the total number of documents.


2. Recommend a query processing order for “test” AND “tony” AND “george”, given the following postings lists:

posting list for the search term "tony":	 [0, 3]
posting list for the search term "blair":	 [0, 3]
posting list for the search term "test":	 [0, 1, 2, 3]
posting list for the search term "george": [3]

https://youtu.be/TIN_02pJU-Y?t=577

Following professor Manning's example in video 7 5 The Boolean Retrieval Model 14 06, we start with the term with the lower document frequency:

"george": [3]

and then we keep cutting further:

is the docID 3 in the posting list for the search term "tony"? -> yes

current result [3]

is the docID 3 in the posting list for the search term "test"? -> yes

At this point all the search terms have been processed and the final result is document with docID = 3


3. Explain why we keep the document frequency together with the word in the dictionary and in memory.

https://youtu.be/TIN_02pJU-Y?t=642
7 5 The Boolean Retrieval Model 14 06

It allows to do a very quick in memory look up to work out what's the best query optimization strategy (as we just did in the previous answer).


This is a first justification for keeping the frequency of terms in the dictionary:
it allows us to make this ordering decision based on in-memory data before
accessing any postings list.

4. What are the downsides of using bigrams (a.k.a biwords) Indices for matching longer queries.

https://youtu.be/QVVvx_Csd2I?t=328
7 6 Phrase Queries and Positional Indexes 19 45

The biggest downside is that the size of our vocabulary/dictionary increases in a way that is not sustainable (potentially the quatratic value of words). False positives is also another issue. However, Professor Manning also mentions that they can still be an important part of a phrase searching solution

5. What are the pros and cons of positional indices 

https://youtu.be/QVVvx_Csd2I?t=385
7 6 Phrase Queries and Positional Indexes 19 45

https://youtu.be/QVVvx_Csd2I?t=793
7 6 Phrase Queries and Positional Indexes 19 45

This method is more complex because instead of just storing terms and docIDs we also keep a record of the positions in where they appear. This allows for a great flexibility in information retrival, making phrase and proximity queries feasible. The downside to this is that the posting lists get 'a lot larger' due to the positions/offsets that now need to be stored. The index size then depends on the average document size. Conversationally, positional indexes take 2 to 4 times large in comparison with non-positional indexes and it can be 35-50% the volume of the original text. 
