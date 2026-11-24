1. For the queries below,  can we still run through the intersection in time O(x+y), where x and y are the lengths of the postings lists for Brutus and Caesar? If not, what can we achieve?

Q1. Brutus AND NOT Caesar
Q2. Brutus OR NOT Caesar



2. Recommend a query processing order for “test” AND “tony” AND “george”, given the following postings lists:

posting list for the search term "tony":	 [0, 3]
posting list for the search term "blair":	 [0, 3]
posting list for the search term "test":	 [0, 1, 2, 3]
posting list for the search term "george": [3]



3. Explain why we keep the document frequency together with the word in the dictionary and in memory.



4. What are the downsides of using bigrams (a.k.a biwords) Indices for matching longer queries.



5. What are the pros and cons of positional indices 



