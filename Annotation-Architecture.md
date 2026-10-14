# Annotation Architecture

> **Tentative.** This page sketches the direction of the v0.6 refactor and will
> change as the work lands. It evolves the earlier proposal in
> [Toponymy Architecture](Toponymy-Architecture), which should be read as the
> previous vision. Work happens on the `annotation` branch.

## Why a new framing

The earlier architecture gave each stage its own kind of component: feature
extractors, layer-dependent feature extractors, templates, namers, and a
`TopicModel` that collected the results. That was a real improvement over shared
mutable state, but it still hard-codes the shape of the pipeline. Adding a new kind
of per-cluster information, or a step that depends on another step, means deciding
where it fits among the existing component types and how the orchestrator should
sequence it.

The annotation framework replaces those stage-specific types with one idea:
**every derived fact about a cluster is a named annotation, computed by a small
annotator that declares what it reads and what it writes.** An executor runs
annotators and records the results, including failures, in one inspectable store.
The practical advantages are:

- **Extensibility.** A domain-specific step, such as the custom evidence and
  prompting that cyber corpora need, is another annotator. It does not require a
  new component type or changes to the main pipeline.
- **Dependencies are declared, not hard-coded.** "Needs the names of the clusters
  below it" becomes an input that reads descendants. The executor derives the
  ordering, instead of the orchestrator special-casing a layer-dependent stage.
- **Partial progress is visible.** Results belong to individual nodes and carry a
  state: not computed, computed, or failed. One failed cluster no longer hides
  the rest, and it is clear what remains to be done.
- **One place to look.** Exemplars, keyphrases, prompts, names and summaries are
  all annotations in the same store, which makes inspection, audit,
  visualization and export uniform.
- **Simple algorithms.** Wiring, ordering and failure handling live in the
  executor, so each annotator stays a small piece of computation.
- **Incremental migration.** Existing wrappers and layer-shaped interfaces can
  adapt to the new pieces one feature family at a time.

## Broad architectural choices

**Nodes are the unit.** A cluster is identified by `NodeId(layer, cluster)`, and
`AnnotationTree` validates how nodes nest. Results are facts about nodes. A layer
is just a collection of nodes, not a separate kind of value.

**Annotations are named and stateful.** An `Annotation` maps each node to a value
and tracks whether it is `EMPTY`, `COMPUTED` or `FAILED`.

**The store holds node facts. Source data stays outside it.** An `AnnotationStore`
holds the annotations for one tree: member indices, centroids, exemplars,
keyphrases, prompts, names. Large shared data, such as the original objects and
the full embedding matrix, stays as shared context, and annotations refer to it by
index rather than copying it.

**Annotators compute and declare.** An annotator lists its `inputs` and `outputs`
and implements `annotate`. Parameters go in the constructor and results go in the
store. It does not reach into the pipeline for data.

**The executor does the mechanics.** It checks the annotator's contract, maps
names to store annotations, decides the order of work, gathers inputs, writes
results, and records per-node failures while the other nodes continue.

**A few dependency shapes cover the real cases.** Most work reads the value at a
node and writes the value at that node. Where the problem needs more, inputs can
read descendants (bottom-up), operate on groups of nodes, or run a preparation
step once per run. These exist for genuine dependency shapes, not to make simple
per-cluster work more abstract.

**Clustering stays separate.** As in the earlier vision, a clusterer produces only
clustering structure and holds no topic state. It supplies two things: the
hierarchy, which builds the `AnnotationTree`, and each cluster's membership, which
becomes a member-indices annotation. Annotators then read membership like any
other input. The adapter that imports both from a fitted clusterer is planned.

**Compatibility is deliberate.** Existing wrappers and layer-based interfaces
stay valid during migration and are adapted to the new pieces. There must be one
source of truth for any computed value.

## How it compares

| Earlier proposal | Annotation framework |
|---|---|
| `TopicModel` collects per-cluster results | `AnnotationStore` holds node-scoped results |
| `FeatureExtractor` and `LayerDependentFeatureExtractor` are separate types | One annotator contract; "layer-dependent" is a descendants input |
| The orchestrator sequences stages and layers | The executor orders work from declared dependencies |
| Results are aligned to layers and clusters | Results are keyed by node and carry a state |
| New kinds of information need a place in the component types | New kinds of information are new annotators |

## A small example

```python
from toponymy.annotation import (
    Annotation, AnnotationStore, AnnotationTree, Executor, NodeId,
)

# (2, 0) is the root; nodes are (layer, cluster). With a fitted clusterer, use
# AnnotationTree(clusterer.cluster_tree_) or AnnotationTree.from_clusterer(clusterer).
tree = AnnotationTree({
    (2, 0): [(1, 0), (1, 1)],
    (1, 0): [(0, 0), (0, 1)],
    (1, 1): [(0, 2)],
})

# Membership normally comes from the clusterer; it is filled in by hand here.
members = Annotation("members", tree)
members[NodeId(0, 0)] = [0, 1, 2]
members[NodeId(0, 1)] = [3, 4]
members[NodeId(0, 2)] = [5]
members[NodeId(1, 0)] = [0, 1, 2, 3, 4]
members[NodeId(1, 1)] = [5]

store = AnnotationStore(tree, [members])


class SizeAnnotator:
    inputs = ("members",)
    outputs = ("size",)
    algorithm_type = "node-node"      # read this node, write this node

    def annotate(self, node, *, members):
        return {"size": len(members)}


failures = Executor(store).run(SizeAnnotator())   # {} when nothing failed
store.node(NodeId(1, 0))   # {'members': [0, 1, 2, 3, 4], 'size': 5}
```

The example builds each piece by hand to show what exists. With a fitted clusterer,
the intended shortcut builds the tree and the `members` annotation together from
the same fit. This constructor is planned, and its name and arguments are still
being settled:

```python
store = AnnotationStore.from_clusterer(clusterer)
```

## Where things stand

**Built:** the tree, annotations, store, annotator contract and executor, along
with the first migrated algorithms (random, diverse and submodular exemplar
selection). Naming has been prototyped through the executor in the example
notebooks.

**Planned:** building the tree and the `members` annotation together from a
fitted clusterer, exporting the store as a node-by-annotation table, running
exemplar selection through the executor from `Toponymy`, then migrating
keyphrases, prompts, naming, subtopics and disambiguation one family at a time.
The exact spelling of the annotator contract is still settling.

## Open questions

- How the store relates to the serialized `TopicModel` and any user-facing topic
  objects.
- What shared execution context looks like for documents, vectors and custom
  domain data.
- Whether a failed node should mark its dependents as failed.
- How uncomputed and failed nodes should appear in table exports.

## Getting involved

We would welcome small, focused contributions. Please open an issue or discuss
an idea before starting anything large, and target the `annotation` branch.
