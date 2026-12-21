# Toponymy API

**A step reads entries and writes entries. `Toponymy` runs a list of steps and returns the result.** Step and entry names in the examples are placeholders.

## Entries

- **`NodeEntry`**: one value per node (a cluster in the tree)
- **`ObjectEntry`**: one value per object
- **`CorpusEntry`**: one value for the corpus
- **`ModelEntry`**: one model

## Steps

A step declares `inputs`, `outputs` and how they're read and written, and has one method: `compute`, or `acompute` for async. Models are inputs like any other.

## Usage

```python
# 0: defaults
topo = Toponymy(llm=my_llm, embedder=my_embedder)

# 1: tweak a default
topo = Toponymy(..., overrides=[Exemplars(n=20)])

# 2: custom templates (parked)

# 3: replace or skip a default
topo = Toponymy(..., overrides=[MyExemplars(), Skip("keyphrases")])

# 4: full control
topo = Toponymy(..., steps=[*default_steps(), MyStep()])

result = topo.compute(objects, object_vectors)   # or: await topo.acompute(...)
result.topic_names
result.failures
result.store
```

## Rules

- An override replaces the default steps whose outputs it fully covers. No match or a partial match is an error.
- `Skip(name)` removes the step that writes that entry, unless a later step requires it.
- Use `overrides` or `steps`, not both.
- Steps that write per node run layer by layer, bottom up. Other steps run once, at their place in the list.
- The whole list is checked before any LLM call.

## Discovery

```python
topo.steps                      # what will run
available_steps()               # what can be replaced
available_steps("exemplars")    # built-in options for that entry
default_steps()                 # the default list
```


```
>>> available_steps("exemplars")
Steps that write 'exemplars':

  CentroidExemplars   default   Objects nearest each cluster's centroid
      options: n=10
      reads:   cluster_objects, cluster_object_vectors, cluster_centroid

  RandomExemplars               A random sample from each cluster
      options: n=10, seed=None
      reads:   cluster_objects

Use one:       Toponymy(..., overrides=[RandomExemplars(n=20)])
Write your own: a step with outputs = ["exemplars"]
```

```
def default_steps():
    return [Clusterer(), Exemplars(), Keyphrases(), TopicNames(), Disambiguate()]
```