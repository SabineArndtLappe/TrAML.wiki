# Example of an input to TrAML

We will use the following classification task as an example. Please refer to the following publication when citing the data:
Sabine Arndt-Lappe. 2014. Synchronic and Diachronic Analogy in Suffix Rivalry: The Case of -ity and -ness in English. English Language and Linguistics 18.3: 497–548.

Imagine you would like to model how speakers of English form novel nouns from adjectives by suffixation. They have a choice between adding _-ity_ and adding -_ness_ (and some others, which we ignore here). The following words illustrate novel -_ity_ and -_ness_ words that have been created in the 20th century, according to the Oxford English Dictionary: _achievability_, _additionality_, _optimality_; _overdressiness_, _poshness_, _splashiness_.

Here is the model setup:

**CLASS:** The class we are interested is the suffix that is predicted to be used on the basis of existing words ending in -ity and -ness. The class 'suffix' has two values: 'ity' and 'ness'.

**FEATURES:** The features are the properties on which we want to compare our words. We choose the sounds that make up the last two syllables of the base (and two other features, cf. below). Empty cells are filled by '=' (Note that empty cells MUST be filled this way)

**IDENTIFIER:** We choose an orthographic representation of the word as a convenient label. 

For convenience, we use a single file as a lexicon and a test set. Here is a screenshot of the required format.

![dataformat](https://user-images.githubusercontent.com/35956933/115263376-aba52e80-a135-11eb-9434-7ac20ee23c84.png)

