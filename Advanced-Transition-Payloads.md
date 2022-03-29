# Transition Payloads

1. Transitions can have payloads.

1. Only one payload type can be set for the entire FSM instance.

1. Payload versions of transition methods accept either const or rvalue references.

---

## Tests

- [test_transitions_payloads](../blob/master/test/test_transitions_payloads.cpp)
- [test_plans_payloads](../blob/master/test/test_plans_payloads.cpp)

---

## [Instance Configuration](../wiki/Configuration-Instance)

1. Set payload type:

        using Config = ffsm2::Config::PayloadT<T>;

## Instance and `FullControl` / `GuardControl` methods

1. Default transition:

        void changeWith<TState>(const TPayload&)
        void changeWith<TState>(TPayload&&)
        void changeWith(StateID, const TPayload&)
        void changeWith(StateID, TPayload&&)
