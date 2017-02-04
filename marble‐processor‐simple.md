## Type

Processor.

## Function

This processor assigns a polarity value to each message related to a specific topic.

To calculate this value, it uses a bag-of-words approach, based on the [senticnet 3](http://sentic.net/senticnet-3.pdf) corpus. The steps performed are the following:

1. Split the message into sentences, by the following characters: `[\\.,;!?]`.
2. For each sentence, form groups of 4 to 1 words, and look up the value in the senticnet corpus.
3. If the word previous to a group matches `no[t]?`, the result is reversed.
4. All polarity values are added up, and represent the polarity of the sentence.
5. The total polarity of a message is the average of all the sentence's polarities.

## Usage

###Options available

*ignoreNeutralSentences*: Ignores sentences with neutral (0) polarity in the average calculation.

###Example call

```json
{
    "name": "processor-simple",
    "options": {
      "relatedWords": [
        "camera"
      ]
    }
  }
```