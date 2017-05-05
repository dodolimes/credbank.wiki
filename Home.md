### Bag of word features
**bag_of_words_extractor.py** - builds a pickle file and dict file from the raw tweet files, extracts all the unigrams and bigrams, Outputs 

**bag_of_words_analyser.py** - builds a csv containing unigrams and bigrams ordered by their frequency, can be used to choose the most frequent n unigrams for training models. In the process stop words, words occur in event name, symbols and numbers are removed.

**bow_create_csv.py** - contains functions to build unigram and bigram feature files, which can be fed into classifiers. The csv has event name in the first column, followed by the all the features, then the credibility in the last column.
e.g

|         Event name     | at    | aim   | …..    | credibility class |

| attack_paris_police    | 123   | 1452  | …….    | 4                 |

….

To get the complete unigram and bigram feature file run **bag_of_words_analyser -> bag_of_words_extractor -> bow_create_csv**



### Speech tagging
The speech tagging code uses the CMU Tweet tagger with a simple Python wrapper, 
information of the tagger can be found here: http://www.cs.cmu.edu/~ark/TweetNLP/
wrapper livers here: https://github.com/ianozsvald/ark-tweet-nlp-python.

**ark-tweet-nlp-0.3.2.jar** is the tagger in Java

**CMUTweetTagger.py** is the Python wrapper

**pos_tags_extractor.py** - reads in raw tweet data and tags the tweet using the CMU tweet tagger. Extracts all unigrams, bigrams, trigrams, 4-grams and 5-grams from the tweets.

**bag_of_words_analyser.py** - Contains two main functions
1. _getMostCommonTags_: outputs a csv, ‘most_common_ngrams.csv’, containing the n most common n-gram speech tags, where n is passed in as a function parameter. 
2. _getFeaturesWithHighestVariance_: offers another way for feature selection, it outputs a file ‘top_ngrams_percentage_all.csv’ containing the n-gram speech tags with the highest variance across the for credibility classes. For example a tag having frequencies 1, 0, 2, 100 would have higher variance than another tag having frequencies 1000,1200,1000,1000. A lower threshold can be set to only include tags that occur in more than a certain percentage of the tweets.

**pos_tags_create_csv.py** - reads in the pickle file created by pos_tags_extractor.py and outputs a csv feature file ‘speech_tag_features.csv’ similar to bow_create_csv.py.



### Word embedding
Used tweet2vec model found here https://github.com/bdhingra/tweet2vec

**pre_process_tweets_for_embedding.py** - makes a simple text file for each event which gets fed into the encoder
/nethome/cli483/credbank/embeddings/tweetfiles
Models: