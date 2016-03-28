This .NET library is a part-of-speech tagging and lemmatization system. This is a two-layer approach: The first layer proposes possible features for each word form in a sentence, the second layer takes into account the context of the word forms in the sentence and elects the most probable, which then become the keys for estimating the lemmata corresponding to the forms.

The library is language-agnostic, as it depends on providers honoring the contract [Gramma.LanguageModel](https://github.com/grammophone/Gramma.languageModel) to define the available languages and corresponding training sets.
