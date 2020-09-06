# Relevant papers

## Reinforcement learning

### [World Models](https://arxiv.org/pdf/1803.10122.pdf)
This covers the basic set up of our experiments. They learn a VAE to encode individual frames of a task. Then they train an RNN to predict the next encoded frame given the current frame and the action taken. Then they learn a policy using evolutionary strategies that is a linear mapping from the concatenation of the VAE latent and RNN hidden state.

## NLP

### [Attention Is All You Need](https://papers.nips.cc/paper/7181-attention-is-all-you-need.pdf)
This is the paper that introduces the transformer. The transformer is a stack of interleaved attention layers that combine information across the sequence and pointwise feedforward networks. The attention layers allow a mask to prevent certain positions from attending to information at other positions. For example, you can use a mask that prevents the model from attending to "future" sequence positions to create an autoregressive model.

Here they use an encoder-decoder architecture. They have an encoder that consumes an input text and outputs a sequence of latent vectors. You then have a decoder that attends over the entire encoder output and autoregressively over its own output. You can also have an encoder only architecture (e.g., BERT) or a decoder only architecture (e.g., a language model).