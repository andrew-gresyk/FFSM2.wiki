# State Access

1. States themselves are contained within an FSM instance, and the following API allowes access to their data.

---

## Tests

- [test_access](../blob/master/test/test_access.cpp)

---

## [Instance Methods](../wiki/Basic-Instance-Methods)

1. Access state data:

        TState& access<TState>();
        const TState& access<TState>() const;
