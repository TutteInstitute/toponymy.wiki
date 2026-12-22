WIP: The high-level API on the annotation branch

**An annotator reads entries and writes entries into the Store. `Toponymy` runs a list of annotators and stores the results.** 

## Store Entries

- **`NodeEntry`**: one value per node (a cluster in the cluster tree)
- **`ObjectEntry`**: one value per object
- **`CorpusEntry`**: one value for the corpus
- **`ModelEntry`**: one model, for storing the kind of LLM or embedder being used

## Annotators

Annotator declares `inputs`, `outputs` and how they're read and written, and has one method: `compute`, or `acompute` for async. 

## Tiers of API access by User expectations

### Tier 0
Just run. Don't want to know anything about it. Except that I'm accidentally spending \$$ on LLM calls and embeddings

### Tier 1
Want to change parameters or settings on a step that I care about.

Encourage them to know that they're annotating a (hierarchical) clustering, through the docs and the API. 

### Tier 2
Want to change the prompts and would like to change them (modify the template)

### Tier 3
Want to create my own custom step by replacing or providing an additional annotator

### Tier 4
Want to run with full control of my pipeline

## Usage

```python
# 0: defaults
topo = Toponymy(llm=my_llm, embedder=my_embedder)

# 1: tweak a default
topo = Toponymy(..., clusterer=KMeansClusterer(), overrides=[Exemplars(n=20)])

# 2: custom templates (parked until templates dealt with)

# 3: replace or skip a default
topo = Toponymy(..., overrides=[MyExemplars(), Skip("keyphrases")])

# 4: full control
topo = Toponymy(..., annotators=[*default_annotators(), MyAnnotator()])

topo.compute(objects, object_vectors)   # or: await topo.acompute(...)

topo.failures
topo.store
topo.compute(rerun="incomplete")
```


## Rules

- An override replaces the default steps whose outputs it fully covers. No match or a partial match is an error.
- `Skip(name)` removes the step that writes that entry. Errors if a later step requires it.
- Use `overrides` or `annotators`, not both.
- `compute` takes a rerun parameter that can rerun if the `objects` (and `object_vectors`) are in the store and would initially support `["all", "incomplete"]` where `all` reruns everything, and `incomplete` reruns anything not finished (empty/failed that needs computing ). More options can be added later.

## Discovery
Helpers to the user to let them learn how Toponymy works and how to modify it to their liking. 

```python
topo.annotators                           # what annotators will run
Toponymy.available_annotators()               # what can be replaced, all of them
Toponymy.available_annotators("exemplars")    # built-in options for that entry
Toponymy.default_annotators()                 # the default list of annotators
```

#### `topo.annotators`
 
 A description of what steps have been initialized so a user can update or change it before running. 
 
```
Runs all of these on one layer of nodes, then moves up to the next,
from the most specific topics to the broadest:

    1. DiverseExemplars              creates exemplars
    2. TopicNameAnnotator            creates topic_names

Change a step:   Toponymy(..., overrides=[...])
                 options: Toponymy.available_annotators("exemplars")
Change the full list: Toponymy(..., annotators=[...])
                 start from: Toponymy.default_annotators()
```

#### `Toponymy.available_annotators("exemplars")`
The helper `available_annotators` tells you what options exist to replace that class of annotators in the default pipeline and gives guidance on how to write your own (to indicate that you can). Passing empty, `topo.available_annotators()` will give all of the annotators organized by "what they create".

```
Annotators that write exemplars, sample objects that represent each cluster

  DiverseExemplarAnnotator (default)
      Picks the objects closest to the topic's center, skipping near-duplicates.
      Options: n_exemplars=4, diversify_alpha=1.0, method="centroid"

  SubmodularExemplarAnnotator
      Picks a set of objects that together cover the range of the topic.
      Options: n_exemplars=4, submodular_function="facility_location"

  RandomExemplarAnnotator
      Picks objects at random. Doesn't use object vectors.
      Options: n_exemplars=4

All three also accept object_to_text_function, which turns the chosen
objects into text. Use it if your objects aren't already strings.

To use one:
    from toponymy.annotators import RandomExemplarAnnotator
    Toponymy(..., overrides=[RandomExemplarAnnotator(n_exemplars=10)])

To write your own, output both: exemplars, exemplar_original_indices
```

#### `Toponymy.default_annotators`
Give the list of default toponymy annotators, so that the user can modify it easily, and also understand what is actually running without having to reference the docs. 

```
def default_annotators():
    return [
    DiverseExemplarAnnotator(),
    KeyphraseCorpusProducer(),
    KeyphraseVectorProducer(),
    InformationWeightedKeyphraseAnnotator(),
    CentralSubtopicAnnotator(),
    TopicNameAnnotator(),
    TopicDisambiguationAnnotator(),
]
```

