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

    ```cpp
    #define FFSM2_ENABLE_PLANS
    #include <ffsm2/machine.hpp>
    ```

## [Instance Configuration](../wiki/Configuration-Instance)

1. Set maximum number of tasks across all plans of the FSM instance

    ```cpp
    using Config = ffsm2::Config
                        ::TaskCapacityN<N>;

    using M = ffsm2::MachineT<Config>;
    ```

## [Control](../wiki/Basic-Controls) Methods

| | | |
| - | - | - |
| `CPlan`<br>`Plan` | `PlanControl::plan() const;`<br>`PlanControl::plan();` | Access to constant plan<br>Access to mutable plan |
| `void`<br>`void` | `FullControl::succeed();`<br>`FullControl::fail();` | Called when all plan tasks succeeded<br>Called when all plan tasks failed |

## Plan Methods

| | | |
| - | - | - |
| `operator` | `CPlan::bool() const;` | Check if plan isn't empty |
| `CIterator`<br>`Iterator` | `CPlan::first() const;`<br>`Plan::first();` | Range-based `for` loop<br>iteration over plan tasks |
| `void` | `Plan::clear();` | Clear plan |
| `bool`<br>`bool`<br>`bool` | `Plan::change(const StateID, const StateID);`<br>`Plan::change<TOrigin>(const StateID);`<br>`Plan::change<TOrigin, TDestination>();` | Append a default transition<br>from origin to destination |
| `bool`<br>`bool`<br>`bool` | `Plan::changeWith(const StateID, const StateID, const Payload&);`<br>`Plan::changeWith<TOrigin>(const StateID, const Payload&);`<br>`Plan::changeWith<TOrigin, TDestination>(const Payload&);` | Append a default transition<br>from origin to destination<br>with `const` [payload](../wiki/Advanced-Transition-Payloads) |
| `bool`<br>`bool`<br>`bool` | `Plan::changeWith(const StateID, const StateID, Payload&&);`<br>`Plan::changeWith<TOrigin>(const StateID, Payload&&);`<br>`Plan::changeWith<TOrigin, TDestination>(Payload&&);` | Append a default transition<br>from origin to destination<br>with moved [payload](../wiki/Advanced-Transition-Payloads) |
