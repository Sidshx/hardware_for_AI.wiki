# Multi-Layer Perceptron Neural Networks

## Multi-Layer Perceptrons

- A perceptron is a single neuron model that was a precursor to larger neural networks.
- Multi‑Layer Perceptron (MLP) is stack of perceptrons arranged in layers; most widely used neural‑network architecture.
- Hierarchy of features is such that lower layers detect simple patterns, while higher layers combine them into more abstract features, enabling strong predictive power.

## Neurons

- Building blocks for neural networks are artificial neurons.
- These are simple computational units that have weighted input signals and produce an output signal using an activation function.

<img src="https://github.com/user-attachments/assets/f19f6ba1-3b67-4474-a444-b9794b6e2068" width="20%">

### 1. Neuron Weigths
- Like linear regression, each neuron also has a bias which can be thought of as an input that always has the value 1.0, and it, too, must be weighted.
- For example, a neuron may have two inputs, which require three weights—one for each input and one for the bias.
- Initialization – start weights at small random values (e.g., 0 – 0.3) to break symmetry; more advanced schemes exist.
- very large weights make the model complex and brittle; keep them small via regularization to improve generalization.

### 2. Activation
- The weighted inputs are summed and passed through an activation function, sometimes called a transfer function.
- Decides when the neuron fires and how strongly.
- Step vs. non‑linear: early models used a binary step (on/off). Modern networks use smooth, non‑linear functions so layers can model complex, non‑linear relationships.

#### Common Activation Functions

| Function | Output Range | Shape / Behavior | Typical Use |
|----------|--------------|------------------|-------------|
| **Sigmoid (Logistic)** | 0 → 1 | Smooth S‑curve | Historical choice for output layers (e.g., binary classification) |
| **Tanh** | –1 → +1 | Zero‑centered S‑curve | Sometimes used in hidden layers; keeps activations centered |
| **ReLU** (Rectified Linear Unit) | 0 → ∞ (0 for negatives) | Piece‑wise linear | Default for hidden layers in modern deep nets (fast & mitigates vanishing‑gradient) |

## Networks of Neurons

- A row of neurons is called a layer, and one network can have multiple layers.
<img src="https://github.com/user-attachments/assets/ca8be596-437f-469f-a1bf-185fe1cca9c0" width="30%">

### 1. Input or Visible Layers
- The bottom layer that takes input from your dataset is called the visible layer.
- It is the exposed part of the network.
### 2. Hidden Layers
- They are not directly exposed to the input.
- Having many hidden layers => “deep learning.”

### 3. Output Layer
- Final hidden layer.
- Responsible for outputting a value or vector of values that correspond to the format required for the problem.
#### Output‑Layer Configurations

| Task | Output‑layer setup | Interpretation |
|------|-------------------|----------------|
| **Regression** | 1 neuron, *linear* (no activation) | Direct numeric prediction |
| **Binary classification** | 1 neuron, *sigmoid* | Probability in [0, 1]; threshold 0.5 → class 0/1 |
| **Multi‑class classification** | *k* neurons (one per class), *softmax* | Class‑probability vector; highest‑prob neuron ⇒ predicted class |

## Training Networks

1. Prep the data

    - Turn text or categories into numbers (e.g., one‑hot).

    - Scale numbers to the same range (0‑1 or standardize).

2. Train with SGD

    - Show the net one sample (or a small mini‑batch).

    - Net makes a guess (forward pass).

    - Compare guess to truth → get error.

    - Push error backward and tweak weights (back‑prop).

    - Repeat for many passes (epochs).

3. Weight‑update knobs

    - Learning rate (η): how big each tweak is.

    - Momentum: smooths the tweaks, speeds things up.

    - Decay: gradually shrink η to fine‑tune near the end.

4. Predicting

    - Keep the final weights + layout.

    - Feed new data forward once → get the prediction.

