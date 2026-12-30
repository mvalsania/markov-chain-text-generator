# Markov chain text generator

Next-word prediction with a first-order Markov chain, written from scratch in Python. Trained on the mission statements of 100+ tech companies, NGOs and consulting firms, it writes new mission statements one word at a time.

## How it works

1. **Learn the transitions.** `createDictionary` reads the corpus and builds a table: for every word, the list of words that followed it. A `$` token marks the start of a sentence.
2. **Generate.** `generateText` starts from a sentence opener, then repeatedly picks the next word at random from the list for the current word. Words that followed more often appear more often in the list, so they are more likely to be picked.

```python
text = get_text("mission_statements.txt")
d = createDictionary(text)
generateText(d, 50)
```

Sample output:

> Our mission is to make the most elemental ingredients and appreciate it.
>
> To facilitate change while maintaining our broad depth of business for social and pitchers, and events.

## Why this is interesting: the ancestor of a language model

A large language model does the same job as this script: given what came before, choose the next token. The differences are in scale and method.

| | This Markov chain | A large language model |
|---|---|---|
| Context | The previous word only | Thousands of tokens |
| What is learned | A lookup table of counts | Billions of neural network weights |
| Unseen situations | Fails on any word it has not seen | Generalises from similar contexts |
| Output | Locally plausible, globally meaningless | Coherent over long passages |

The sample sentences show the limit clearly. Each pair of neighbouring words makes sense, but the sentence wanders, because the model forgets everything except the last word. Lengthening the context and replacing the table with a learned function is the path from here to modern models.

## Files

- `markov_text_generator.py`: the generator, plus word-count and vocabulary helpers.
- `mission_statements.txt`: the training corpus.
