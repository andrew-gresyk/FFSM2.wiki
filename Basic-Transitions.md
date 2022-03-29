# Transitions

1. Transition methods are available on:

    - FSM instance (all roots)
    - Controls: `FullControl` and `GuardControl`

1. Transition destinations arguments can be either state type or StateID:

        void changeTo<TState>();
        void changeTo(StateID);

1. Transitions can have [payloads](../wiki/Advanced-Transition-Payloads)

---

## Tests

- [test_transitions](../blob/master/test/test_transitions.cpp)
- [test_transitions_payloads](../blob/master/test/test_transitions_payloads.cpp)
- [test_transitions_verbose](../blob/master/test/test_transitions_verbose.cpp)

---

## Instance and `FullControl` / `GuardControl` Methods

1. Default transition:

        void changeTo<TState>()
        void changeTo(StateID)
