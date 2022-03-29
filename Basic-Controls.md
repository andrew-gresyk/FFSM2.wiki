# Controls

1. `Control` is an argument passed into all [state methods](../wiki/Basic-State-Methods) to provide a point through which a state can interact with the FSM instance, e.g. initiating transitions to other states or regions.

1. There are three controls (`PlanControl`, `FullControl` and `GuardControl`), each of which has move allowed functionality than the previous one.

---

## State Methods and their Controls

1. `PlanControl`

        void enter(PlanControl&);
        void reenter(PlanControl&);
        void exit(PlanControl&);

1. `FullControl`

        void update(FullControl&);
        void react<TEvent>(const TEvent&, FullControl&);

1. `GuardControl`

        void entryGuard(GuardControl&);
        void exitGuard(GuardControl&);

---

## `PlanControl`

1. Query ID for a state type:

        static StateID stateId<TState>();

1. Access [context](../wiki/Basic-Context):

        Context& context();
        const Context& context() const;

1. Alternative access to [context](../wiki/Basic-Context):

        Context& _();
        const Context& _() const;

1. Access const [plan](../wiki/Advanced-Plans):

        CPlan plan() const;

1. Access mutable [plan](../wiki/Advanced-Plans):

        Plan plan();

1. Access current transition request:

        const Transition& request() const;

1. Access the [last processed transition](../wiki/Advanced-Transition-History):

        const Transition& previousTransitions() const;

## `FullControl` (includes everything from `PlanControl`)

1. Initiate a transition:

        void changeTo(const StateID);
        void changeTo<TState>();

1. Initiate a transition with a [payloads](../wiki/Advanced-Transition-Payloads):

        void changeWith(const StateID, const Payload&);
        void changeWith(const StateID, Payload&&);
        void changeWith<TState>(const Payload&);
        void changeWith<TState>(Payload&&);

1. Succeed or fail a task in a [plan](../wiki/Advanced-Plans):

        void succeed();
        void fail();

## `GuardControl` (includes everything from `FullControl`)

1. Access current and pending transition:

        const Transition& currentTransitions() const;
        const Transition& pendingTransition() const;

1. Cancel pending transition:

        void cancelPendingTransition();
