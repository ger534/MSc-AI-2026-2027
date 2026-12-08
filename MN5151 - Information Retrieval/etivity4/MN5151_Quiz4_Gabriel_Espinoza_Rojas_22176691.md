1. How can the "feast or famine" problem with Boolean search be explained in terms of precision and recall measures.

In video 8 1 Introducing Ranked Retrieval 4 27 (https://www.youtube.com/watch?v=ZrNmCtSrL48) Professor Manning explains that ranked retrieval comes as a solution to the "feast or famine" problem, that is, flooding the user with too many documents (thousands, by using the operator OR between terms) or starving them with too few (nearly zero, by using the operator AND between terms). When the feast is on, recall is high but precision is negatively impacted. In the famine situation, precision tends to be higher because the search is more refined but the recall will be lower because fewer results will reach the user. 

I wanted to use an example to drive the point home. After working with the BBC dataset for months now, I think our sample query could be useful for this here. Let's assume a user has an information need for articles involving both Tony Blair and George Bush. We know 6 documents in the corpus are relevant (if we consider that troublesome "W" between George and Bush).


$$\text{Precision} = \frac{TP}{TP + FP} \qquad \text{Recall} = \frac{TP}{TP + FN}$$

With TP being the relevant documents retrieved, FP the irrelevant documents retrieved, and FN the relevant documents missed.

Feast situation:

The OR query '"tony blair" | "george bush"' returns 158 documents, which include all 6 relevant ones (TP = 6, FP = 152, FN = 0):

$$\text{Precision} = \frac{6}{6 + 152} \approx 3.8\% \qquad \text{Recall} = \frac{6}{6 + 0} = 100\%$$

Recall is high, but precision is quite low.

Famine situation:

The AND query '"tony blair" & "george bush"' returns just 2 documents, both relevant (TP = 2, FP = 0, FN = 4):

$$\text{Precision} = \frac{2}{2 + 0} = 100\% \qquad \text{Recall} = \frac{2}{2 + 4} \approx 33.3\%$$

Precision is high, but the recall is significantly lower.

2. Why does the Jaccard Coefficient favour shorter documents (when all else is equal)

From video 8 2 Scoring with the Jaccard Coefficient 5 06 (https://www.youtube.com/watch?v=MiX8_JVP6PE):

$$\text{jaccard}(A,B) = \frac{|A \cap B|}{|A \cup B|}$$

The short answer: because the denominator is smaller for shorter documents, so the coefficient will be higher.

Professor Manning uses the following example:
- Query (Q): ides of march
- Document 1 (D1): caesar died in march
- Document 2 (D2): the long march

$$Q \cap D_1 = Q \cap D_2 = \{\text{march}\} \quad\Rightarrow\quad |Q \cap D_1| = |Q \cap D_2| = 1$$

$$Q \cup D_1 = \{\text{ides}, \text{of}, \text{march}, \text{caesar}, \text{died}, \text{in}\} \quad\Rightarrow\quad |Q \cup D_1| = 6$$

$$\text{jaccard}(Q, D_1) = \frac{|Q \cap D_1|}{|Q \cup D_1|} = \frac{1}{6} \approx 0.17$$

$$Q \cup D_2 = \{\text{ides}, \text{of}, \text{march}, \text{the}, \text{long}\} \quad\Rightarrow\quad |Q \cup D_2| = 5$$

$$\text{jaccard}(Q, D_2) = \frac{|Q \cap D_2|}{|Q \cup D_2|} = \frac{1}{5} = 0.20$$

<!--
$$ |Q \cap D_1| = |Q \cap D_2| = (\text{march}) = 1$$

$$ |Q \cup D_1| = (\text{ides}, \text{of}, \text{march},\text{caesar}, \text{died}, \text{in}) $$


$$\text{jaccard}(Q, D_1) = \frac{|Q \cap D_1|}{|Q \cup D_1|} = \frac{1}{6} \approx 0.17 $$

$$|Q \cup D_2| = (\text{ides}, \text{of}, \text{march},\text{the}, \text{long}) $$


$$\text{jaccard}(Q, D_2) = \frac{|Q \cap D_2|}{|Q \cup D_2|} = \frac{1}{5} = 0.20 $$

cap -> intersection 
cup -> union
-->

3. In Lesson 5 of MN5001, we learned about the BoW assumption in the context of the Naive Bayes classifier, and its effect on the classification performance. Explain the limitation of the BoW model in the context of IR. (***)

In video 8 3 Term Frequency Weighting 5 59 (https://www.youtube.com/watch?v=9UXM2NXVYY0) Professor Manning explains that the BoW in a way is a step back because with the positional index (as we explained for the previous quiz), we could distinguish between sentences that the BoW will see as equal. Professor Manning uses the example:

    John is quicker than mary and Mary is quicker than John.

To explain that using the limited model BoW, the sentences are the same. I remember using the expressions "Dog bites man" and "Man bites dog" to explain this very point. Clearly those two sentences have very different meanings, but for the model BoW they are the same.


4. Why do we use log TF (Term Frequency) instead of raw TF in the BoW model. (***)

In Video 8 3 Term Frequency Weighting 5 59 (https://www.youtube.com/watch?v=9UXM2NXVYY0) Professor Manning explains that "relevance goes up with the number of mentions but not linearly". 

$$w_{t,d} = \begin{cases} 1 + \log_{10} \text{tf}_{t,d}, & \text{if } \text{tf}_{t,d} > 0 \\ 0, & \text{otherwise} \end{cases}$$


5. What's the rationale for using the IDF (Inverse Document Frequency) weighting.
	
Video 8 4 Inverse Document Frequency Weighting 10 16 (https://www.youtube.com/watch?v=7nWlI_TVid0) goes over this. The rationale for using the inverse document frequency is that the rarer a term is, the more informative it is. Another way of looking at this is: the more common a term is, the less meaningful it is. 

This might sound obvious but I remember losing points in one of the quizzes for the previous module (MN5001) when we were working with the clouds of words, in particular, with the cloud that had no stop words. When asked "what word should be removed from the cloud?" I said "report" because I thought it held less meaning, but the right answer was "climate" because, despite the importance that I was placing on it in my mind, the whole cloud was about climate change, so "climate" appeared in nearly every submission and couldn't tell one apart from another, which is exactly what a low IDF captures.

ATTACH PICTURE OF CLOUD 2 (I'll add this later)

Also, tying this with the previous question (why using logs?):

$$\text{idf}_t = \log_{10}\left(\frac{N}{\text{df}_t}\right)$$

Let's imagine a document collection with N = 10, if the word 'the' is in each document (document frequency = 10), that means the inverse document frequency is zero.

$$ \text{idf}_{\text{the}} = \log_{10}\left(\frac{10}{10}\right) = \log_{10}(1) = 0 $$


6. Why do we use the Document Frequency and not the Collection Frequency?

In video 8 4 Inverse Document Frequency Weighting 10 16 (https://www.youtube.com/watch?v=7nWlI_TVid0) Professor Manning uses a table to explain this:

Word            collection frequency        Document frequency
insurance               10440                           3997
try                     10422                           8760

With the query "try to buy insurance", he explains that, using the collection frequency, the ranking would fail to prioritise 'insurance' over 'try' seeing them as equal. But that the document frequency clearly prioritises insurance as the most relevant word. 








