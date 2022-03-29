# State Methods

1. All state methods are optional

1. All state methods take three different types of **control**s, each of which has different allowed functionality on it.

1. Event reaction methods have to cover all event types.

---

## Tests

- [test_contexts](../blob/master/test/test_contexts.cpp)

---

## State Methods

1. Activation / deactivation, executed upon successful transition:

        void enter(PlanControl&)
        void reenter(PlanControl&)
        void exit(PlanControl&)

1. Update active states:

        void update(FullControl&)

1. Let active state to react to event:

        template <typename TEvent>
        void react(const TEvent&, FullControl&)

1. Guards, invoked before a transition is actualized:

        void entryGuard(GuardControl&)
        void exitGuard(GuardControl&)

1. [Plans](../wiki/Advanced-Plans) success / failure reactions for region;

        void planSucceeded(FullControl&)
        void planFailed(FullControl&)
