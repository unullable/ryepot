# ryepot

A low interaction honeypot written in Rye.

### Supported protocols
1. Telnet
2. SSH
3. HTTP

### Model
Ryepot uses a *single-layer* and *single-class* perceptron as a model to classify domains found in requests as **malicious** or **benign**.
The perceptron exposes an API that other ryepot peers can use to perform the following operations:
- *fit*: train the model given a feature vector.
- *predict*: make a prediction given a feature vector.
- *weights*: see current model weights.

#### TODO: Use an mlp instead of a single-layer perceptron.

## Installation
```bash
# Compile for arm64 linux
[larp@sahur ~]$ ./bin/l.rye http arm64-linux

# Compile for x86_64 linux
[larp@sahur ~]$ ./bin/l.rye http amd64-linux
```

## Contributors
[unullable](https://github.com/unullable) - creator and maintainer
