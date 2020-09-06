# Relevant papers

## Reinforcement learning

### [World Models](https://arxiv.org/pdf/1803.10122.pdf)
This covers the basic set up of our experiments. They learn a VAE to encode individual frames of a task. Then they train an RNN to predict the next encoded frame given the current frame and the action taken. Then they learn a policy using evolutionary strategies that is a linear mapping from the concatenation of the VAE latent and RNN hidden state.

## NLP

### [Attention Is All You Need](https://papers.nips.cc/paper/7181-attention-is-all-you-need.pdf)
This is the paper that introduces the transformer. The transformer is a stack of interleaved attention layers that combine information across the sequence and pointwise feedforward networks. The attention layers allow a mask to prevent certain positions from attending to information at other positions. For example, you can use a mask that prevents the model from attending to "future" sequence positions to create an autoregressive model.

Here they use an encoder-decoder architecture. They have an encoder that consumes an input text and outputs a sequence of latent vectors. You then have a decoder that attends over the entire encoder output and autoregressively over its own output. You can also have an encoder only architecture (e.g., BERT) or a decoder only architecture (e.g., a language model).

### [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://arxiv.org/pdf/1810.04805.pdf)
_Note: At least in out first pass, I think we'll use a language model style architecture instead of a BERT-style architecture. You probably don't have to read this paper, but it's an important NLP paper and might provide useful background._

Prior to BERT, most NLP transfer learning tasks involved pretraining a language model (LM) that predicted the next token in a sentence given the previous tokens. BERT introduced a new task where instead they masked some words in a sentence and predicted the masked words given the unmasked words. They achieved then state of the art on many NLP tasks by fine-tuning their pretrained model.

Going back to the masks, the major advantage of BERT pretraining vs LM pretraining is that BERT doesn't need a mask while an LM uses an autoregressive mask. Each position in the transformer can combine information from all other positions in BERT as opposed to only past positions in an LM

### [GENERALIZATION THROUGH MEMORIZATION: NEAREST NEIGHBOR LANGUAGE MODELS](https://arxiv.org/pdf/1911.00172.pdf)
One of the initial contributions of this project will be adapting the nearest neighbor language modelling of this paper to RL world models.

Their baseline is training a transformer LM to predict the next token in a sentence given the previous tokens (also known as the context). Their evaluation metric is perplexity, which is a measure of the probability assigned by the model to sentences in a validation corpus.

Their innovation is extracting a representation of the context in an LM and then find the nearest neighbors in context space of that input from a large corpus. They then make a prediction based on a combination of the LM's original prediction and the words that follow each of the nearest neighbors.

### [REALM: Retrieval-Augmented Language Model Pre-Training](https://arxiv.org/pdf/2002.08909.pdf)
This is another paper that finds a way to use a large corpus of documents to improve the performance of a transformer. Here I think they focus on open-domain question answering instead of language modelling. This is a bit more involved that the nearest neighbor language models, so I'd like to try it after we get those working.

The authors train a separate retrieval network that takes an input and returns relevant documents. The retrieval mechanism is based on nearest neighbors for efficiency purposes. They then have an encoder network that attends over the original input and retrieved documents. Their pretraining task is very similar to BERT. They also train the retrieval network to retrieve more useful documents.