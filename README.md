# Signals

This is a toy implementation of the [proposal to introduce signals into Javascript](https://github.com/tc39/proposal-signals).

It has an implementation of the 3 main components:
- stateful signals, constructed by `signal(init)`
- computed signals, constructed by `computed(fn)`
- reactive effects, constructed by `effect(fn)`

## Features

**Simple API**

There is no explicit method for subscribing to a signal, only computed signals and effects.

- Stateful signal has `getValue()` and `setValue(v)`
- Computed signal has `getValue()`
- Effect has no methods

```javascript
const signal1 = signal(1)

signal1.getValue() // 1

const computed1 = computed(() => signal1.getValue() + 1)
const computed2 = computed(() => computed1.getValue() * 7)

effect(() => console.log(computed2.getValue())) // logs 14

signal1.setValue(5) // logs 42
```

**Automatic dependency tracking**

Any signals (stateful or computed) that have their value accessed (via `getValue()`) by the functions passed to `computed(fn)` or `effect(fn)` are automatically tracked as a dependency.  If any of those underlying signals changes then the effect is re-evaluated.

**Consistent reads**

Effects are only invoked after the dependency graph invalidation has finished so that they always see a consistent set of values and never a partially updated graph.
