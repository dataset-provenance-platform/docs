# Researchers' own models

The SRS lets a researcher train only models that are already installed on every node, and says that researchers cannot upload code (FR-079a, DC-7). That is safe, but it means that a researcher with a better model cannot use the platform.

This document adds one option: **a researcher can also design a model of their own**, and train it on an owner's data after the owner has allowed it. The installed models stay, and they work exactly as before.

These requirements came after SRS v1.1 and are not part of it. They have their own numbers, OM-01 to OM-21, so that nobody mixes them up with the requirements of the SRS.

## The idea

A model is two things: a **design** (which layers it has, in which order and how large) and its **weights** (the numbers that training changes). Neither has to be program code. The platform accepts only these two parts, as data, and each node builds the network itself from layers that it already knows.

So the rule of the SRS still holds: no researcher's program ever runs on an owner's computer.

## Requirements

| ID | Requirement | Code |
|---|---|---|
| OM-01 | A researcher can choose for each training job between an installed model and a model that they designed. | `web/src/features/jobs/create-job.tsx`, `api/app/modules/jobs` |
| OM-02 | A design is a list of layers from a fixed set, with settings inside fixed limits. Program code, unknown layers and unknown settings are refused. | `federated-learning/training/design.py`, `api/app/modules/own_models/design.py` |
| OM-03 | The backend and every node check a design with the same rules, including its size. | `federated-learning/training/design.py`, `federated-learning/common/own_model.py` |
| OM-04 | While designing, the researcher sees what leaves each layer, how large the model is, and why a design cannot work yet. | `web/src/features/models`, `api/app/modules/own_models/options.py` |
| OM-05 | A researcher can add trained starting weights. They must be plain numbers with exactly the names and shapes that the design needs. | `api/app/modules/own_models/package.py` |
| OM-06 | A saved model never changes. It is known by a SHA-256 fingerprint that also covers a secret random value, so that nobody can guess a design from its fingerprint. | `api/app/modules/own_models/package.py`, `api/app/modules/own_models/service.py` |
| OM-07 | Designs, weights and results of own models are stored encrypted, and only their researcher can open them. | `api/app/core/security.py`, `api/app/modules/own_models/service.py` |
| OM-08 | The owner of a dataset sees the name, purpose, size, starting point and fingerprint of a model, but never its design. | `api/app/modules/own_models/schemas.py`, `web/src/features/models/request-models.tsx` |
| OM-09 | An access request can name one own model. When approving the access, the owner must allow or refuse the model, and gives a reason for a refusal. | `api/app/modules/requests`, `web/src/features/requests/review-request.tsx` |
| OM-10 | During an approved access, the researcher can ask to train another model, one question at a time. | `api/app/modules/own_models/requests.py` |
| OM-11 | Every decision about a model is recorded on the blockchain with the request and the fingerprint. | `contracts/contracts/ModelApprovals.sol`, `api/app/modules/provenance` |
| OM-12 | A job with an own model starts only if the owner of every chosen dataset allowed exactly this model and the blockchain has confirmed it. | `api/app/modules/jobs`, `api/app/modules/own_models/requests.py` |
| OM-13 | Before training, the node itself asks the blockchain about the model, compares the fingerprint with its order, and checks the design. | `federated-learning/node_agent`, `federated-learning/common/own_model.py` |
| OM-14 | A model is encrypted for the one service and the one job that may use it. That service opens it in memory only. | `api/app/core/sealing.py`, `federated-learning/common/sealing.py` |
| OM-15 | A trained own model is encrypted for the backend before it is written to a disk. | `federated-learning/common/worker.py`, `api/app/modules/results` |
| OM-16 | Own models work with Compute-to-Data, with Federated Learning and with the centralized baseline. | `federated-learning/node_agent`, `federated-learning/aggregation`, `federated-learning/evaluator` |
| OM-17 | The researcher can download a design and a result as PyTorch code that loads the trained file and gives the same answers. | `federated-learning/training/pytorch_code.py` |
| OM-18 | The researcher can continue from a result. This makes a new model, so owners decide about it again. | `api/app/modules/own_models/service.py`, `web/src/features/models/train-further.tsx` |
| OM-19 | A researcher can delete a model that nothing uses now. Its content is erased. Its name and fingerprint stay in the history. | `api/app/modules/own_models/service.py` |
| OM-20 | Owners are notified about questions, researchers about decisions, and the audit log records when a model is created or deleted. | `api/app/modules/notifications`, `api/app/modules/audit` |
| OM-21 | The provenance timeline of a dataset shows each decision about a model, and the fingerprint of the model that a job trained. | `api/app/modules/provenance`, `web/src/features/provenance` |

[Requirements coverage](requirements-coverage.md) lists the tests of each one.

## The way of a model

```mermaid
sequenceDiagram
    actor R as Researcher
    participant P as Platform
    participant B as Blockchain
    actor O as Data owner
    participant N as Owner's node
    R->>P: Design (and starting weights)
    P->>P: Check, encrypt, calculate the fingerprint
    R->>P: Ask for the dataset and name the model
    P->>O: Name, purpose, size, fingerprint
    O->>P: Allow access and model
    P->>B: Record both decisions
    R->>P: Start a job
    P->>N: Order, with the model encrypted for this node
    N->>B: Is this access allowed? Is this model allowed?
    N->>N: Open in memory, check, build, train beside the data
    N->>P: Trained model, encrypted for the platform
    P->>B: Record the hash of the result
    R->>P: Download the model and its PyTorch code
```

## Building a design

A text goes through the layers from top to bottom. Every design starts with an embedding and has one pooling layer. The output layer is added by the node, because it depends on the labels of the dataset.

| Layer | What it does |
|---|---|
| Embedding | Turns every piece of the text into a row of learned values |
| Position | Tells the model where a piece stands |
| Convolution | Looks for short patterns of neighbouring pieces |
| Recurrent (GRU, LSTM) | Reads the text in order and remembers |
| Attention | Lets every piece look at all others, as in a transformer |
| Normalization | Keeps values in a steady range |
| Activation (ReLU, GELU, Tanh) | Lets the next layer learn more than straight lines |
| Dropout | Hides random values during training, against learning by heart |
| Pooling | Combines all pieces into one row |
| Dense | Connects every value with every unit |

| Limit | Value | Reason |
|---|---|---|
| Layers | 16 | Enough for deep small models |
| Learned numbers | 2,000,000 | The model file stays below 8 MB |
| Values per text | 250,000 | Training stays near 1 GB of memory on a node |

A researcher who already has PyTorch code rebuilds the same layers in the designer, downloads the code that the platform writes for them, loads their weights into it, and uploads the file that its `save` function creates.

## Who is protected from what

**The owner's data**

| Danger | Protection |
|---|---|
| The model contains a program that copies the data | There is no way to send a program. The node reads a list of layers and arrays of numbers, and Python objects inside the file are refused. |
| A design so large that the node stops working | The same limits are checked by the backend and again by the node, before training. |
| A different model than the one that was approved | The node compares the fingerprint of what it received with the one that is approved on the blockchain. |
| The platform itself sends an order that nobody approved | The node asks the blockchain, not the platform. |

**The researcher's model**

| Danger | Protection |
|---|---|
| The owner copies the design | The owner's pages never contain it. The node keeps it only in memory while it trains. |
| Someone copies the platform's disk or its backups | Designs, weights and results are encrypted there with AES-256-GCM. The key is not in the database. |
| Someone reads the network, or sends an old order again | The package is encrypted for one service and one job, with a new key each time (X25519, HKDF, AES-256-GCM). |
| Someone guesses the design from the public fingerprint | The fingerprint also covers 128 random bits. |

## What it cannot promise

- **An owner controls their own computer.** Someone with full rights on it could read the memory of the training process while it runs. The protection is against looking at files and pages, and against mistakes. Only special hardware (a trusted execution environment) would close this gap.
- **A trained model always remembers something about its data.** A larger model, or starting weights that were made for this purpose, can reveal more. This is why the owner sees the size and the starting point, and can refuse the model alone.
- **Shapes are visible in federated learning.** The updates travel over the same connection as those of the installed models. Between separate computers it needs TLS (CI-4).
- **Taking back a permission** for one model means revoking the whole access. A result that the researcher has already downloaded cannot be taken back.
- **The key `MODEL_ENCRYPTION_KEY` must be kept.** Without it nobody can open the stored models, including their researchers.

## Decisions

| Decision | Alternative | Why |
|---|---|---|
| A design of known layers | Uploading Python code to a sandbox | A sandbox has to stop every possible program. A list of layers cannot do anything except calculate. It also keeps FR-079a and DC-7 true. |
| A second contract, `ModelApprovals` | Changing `ProvenanceRegistry` | A contract cannot be changed after it is installed. A new one would lose the history that is already recorded. |
| The owner approves one exact model | Approving "any own model" | An owner should know what is trained on their data. |
| Copies of the rules in `api` and `federated-learning` | A shared package | Two files are simpler than another repository. A test fails when the copies differ. |
