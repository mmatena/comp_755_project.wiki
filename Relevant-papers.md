# Relevant papers

## Reinforcement learning

### [World Models](https://arxiv.org/pdf/1803.10122.pdf)
This covers the basic set up of our experiments. They learn a VAE to encode individual frames of a task. Then they train an RNN to predict the next encoded frame given the current frame and the action taken. Then they learn a policy using evolutionary strategies that is a linear mapping from the concatenation of the VAE latent and RNN hidden state.