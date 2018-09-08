### **CS5560 Knowledge Discovery and Management**
### **In Class Exercise #3**
<h2><p></p></h2>

### **1. overview**
<p>The objective for this exercise is to use OpenIE and WordNet to analyse the abstracts from the dataset.</p>

### **2. technique**
<p>1. OpenIE</p>
<p>It refers to the extraction of structured relation triples from plain text. </p>
<p>In general, we use the library from apache spark and CoreNLP to achieve this function. First, SparkContext is used to get the data from the text file of abstracts, we use the map function to get every line of the text file. And for each line, using CoreNLP to extract relation triples.</p>

<p>2. WordNet</p>
<p>a large lexical database of English. Nouns, verbs, adjectives  and adverbs are grouped into sets of cognitive synonyms (synsets), each expressing a distinct concept. </p>
<p>WordNet is different from OpenIE that it deals with words instead of sentences. We still use SparkContext to get lines of abstracts, and then use split function to split lines into words. For each word, we try to find it in WordNet. If it exists in the database, then we print all its synoymns.</p>

### **3. results**
<p>1. OpenIE</p>
<p>The output shows all the structured relation triples. And the structure is [noun, verb, noun, num], or [object, relation, subject, num]. The num represents confidence of the extraction. 1.0 means it's useful and meaningful.</p>
<p>Here's the screenshots:</p>
<p><img src="https://github.com/liyezhu/CS5560_LiyeZhu_ICPSubmission/blob/master/ICP3/screenshot/openie1.png" /></p>
<p><img src="https://github.com/liyezhu/CS5560_LiyeZhu_ICPSubmission/blob/master/ICP3/screenshot/openie2.png" /></p>

<p>2. WordNet</p>
<p>We can see that for each word, its synoymns are printed out.</p>
<p>Here's the screenshots:</p>
<p><img src="https://github.com/liyezhu/CS5560_LiyeZhu_ICPSubmission/blob/master/ICP3/screenshot/wordnet1.png" /></p>
<p><img src="https://github.com/liyezhu/CS5560_LiyeZhu_ICPSubmission/blob/master/ICP3/screenshot/wordnet2.png" /></p>
<p><img src="https://github.com/liyezhu/CS5560_LiyeZhu_ICPSubmission/blob/master/ICP3/screenshot/wordnet3.png" /></p>
<p><img src="https://github.com/liyezhu/CS5560_LiyeZhu_ICPSubmission/blob/master/ICP3/screenshot/wordnet4.png" /></p>
<p><img src="https://github.com/liyezhu/CS5560_LiyeZhu_ICPSubmission/blob/master/ICP3/screenshot/wordnet5.png" /></p>
<p><img src="https://github.com/liyezhu/CS5560_LiyeZhu_ICPSubmission/blob/master/ICP3/screenshot/wordnet6.png" /></p>
<p><img src="https://github.com/liyezhu/CS5560_LiyeZhu_ICPSubmission/blob/master/ICP3/screenshot/wordnet7.png" /></p>

<h2>
<p><a href="https://github.com/liyezhu/CS5560_LiyeZhu_ICPSubmission/tree/master/ICP3/source">Link to the source code</a></p>
</h2>
