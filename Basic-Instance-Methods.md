# Instance Methods

1. Access [context](../wiki/Basic-Context):

        Context& context();
        const Context& context() const;

1. Set [context](../wiki/Basic-Context):

        void setContext(const Context&);
        void setContext(Context&& context);

1. Query `StateID` for a state type:

        StateID stateId<TState>();

1. Access `TState` data:

        TState& access<TState>();
        const TState& access<TState>() const;

1. Trigger recursive update cycle on active states, and execute any queueued transitions:

        void update();

1. Trigger recursive event reaction cycle on active states, and execute any queueued transitions:

        void react(const TEvent&);

1. Query currently active state's ID:

        StateID activeStateId() const;

1. Query if a state is active:

        bool isActive<TState>() const;
        bool isActive(const StateID) const;

1. Enqueue a [transition](../wiki/Basic-Transitions) (won't be executed until the next `update()` or `react()`):

        void changeTo<TState>();
        void changeTo(const StateID);

1. Enqueue a [transition with payloads](../wiki/Advanced-Transition-Payloads)

        void changeWith<TState>(const TPayload&)
        void changeWith<TState>(TPayload&&)
        void changeWith(StateID, const TPayload&)
        void changeWith(StateID, TPayload&&)

1. [Serialization](../wiki/Advanced-Serialization):

        void save(SerialBuffer& buffer) const;
        void load(const SerialBuffer& buffer);

1. [Replication](../wiki/Advanced-Replication):

        const Transition& previousTransition() const;

        void replayEnter(const StateID);
        bool replayTransition(const StateID);

1. [Logging](../wiki/Basic-Logging):

        *Root(Context&, Logger* const);
        void attachLogger(Logger* const);

1. [Manual Activation](../wiki/Advanced-Manual-Activation):

        void enter();
        void exit();
