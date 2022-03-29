# Transition History

1. This API can be used for implementing iterative replication.

---

## Tests

- [test_replication](../blob/master/test/test_replication.cpp)

---

## [Feature Macros](../wiki/Configuration-Feature-Macros)

1. Enable transition history support:

        #define FFSM2_ENABLE_TRANSITION_HISTORY

---

## [Instance Methods](../wiki/Basic-Instance-Methods)

1. Query last transition:

        const Transition& previousTransition() const;

1. Replay a transition, skips guards:

        bool replayTransition(const StateID);
