# Adaptation-Engine
## Aim
I want to implement a TGG-Interpreter using nools engine to synchronize the context model to the UI-model. Interpreting TGG-Rules@run.time with a self invented DSL to describe tgg-rules.
## Current State
For now i split that logic into two different components: a nools wraper for typescript (to use autocomplete), and a adaptation engine.
### Ruleengine Wraper (Nools)
Finding out which context ist given and which adaptation should be triggered.
### Adaptation-Engine
The adaptation engine uses a visitor pattern to call each node and search for nodes with specific tags on which it can do 3 different thinks (based on the instanciated Visitor). For now that is style adaptation and adding or removing a subtree of the UI-model. If i decide to follow that adaptation logic there could be more visitors implemented.

