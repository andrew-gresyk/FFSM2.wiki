# Plans

1. Plans are sequences of transitions.

1. Plans are attached to regions.

1. Planned transitions link origin and destination states.

1. Planned transitions can have [payloads](../wiki/Advanced-Transition-Payloads).

1. Planned transitions are triggered when origin state succeeds.

## Tests

- [test_plans](../blob/master/test/test_plans.cpp)
- [test_plans_payloads](../blob/master/test/test_plans_payloads.cpp)
- [test_plans_verbose](../blob/master/test/test_plans_verbose.cpp)

## [Feature Macros](../wiki/Configuration-Feature-Macros)

1. Enable plan support

        #define FFSM2_ENABLE_PLANS

## [Instance Configuration](../wiki/Configuration-Instance)

1. Set maximum number of tasks across all plans of the FSM instance

        using Config = ffsm2::Config::TaskCapacityN<N>;

## Region Control Methods

1. Access to constant `CPlan`:

        CPlan Control::plan();
        CPlan PlanControl::plan() const;

1. Access to mutable `Plan`:

        Plan PlanControl::plan();

## CPlan and Plan Methods

1. Check if plan isn't empty:

        operator bool() const;

1. Range-based `for` loop iteration over all current plan tasks:

        auto plan = control.plan();
        for (auto it : plan.first()) { /* .. */}

## Plan Methods

1. Clear plan:

        void Plan::clear();

1. Append a default transition from origin to destination:

        bool change(const StateID, const StateID);
        bool change<TOrigin>(const StateID);
        bool change<TOrigin, TDestination>();

1. Append a default transition from origin to destination with [payloads](../wiki/Advanced-Transition-Payloads):

        bool changeWith(const StateID, const StateID, const Payload&);
        bool changeWith(const StateID, const StateID, Payload&&);

        bool changeWith<TOrigin>(const StateID, const Payload&);
        bool changeWith<TOrigin>(const StateID, Payload&&);

        bool changeWith<TOrigin, TDestination>(const Payload&);
        bool changeWith<TOrigin, TDestination>(Payload&&);

## State Control Methods

1. Succeed a task (triggers the next plan transition if available):

        void FullControl::succeed();

1. Fail a task (triggers the next plan transition if available):

        void FullControl::fail();

## State Methods

1. Triggered when all plan tasks succeeded:

        void planSucceeded(FullControl&);

1. Triggered when all plan tasks failed:

        void planFailed(FullControl&);
