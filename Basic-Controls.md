# Controls

1. `Control` arguments are passed into all [state methods](../wiki/Basic-State-Methods) to provide a point through which a state can interact with the FSM instance, e.g. initiating transitions to other states or regions.

1. There are three controls (`PlanControl`, `FullControl` and `GuardControl`), each of which has move allowed functionality than the previous one.

## [State Methods](../wiki/Basic-State-Methods)

| | | | |
| - | - | - | - |
| `void`<br>`void`<br>`void` | `State::enter`<br>`State::reenter`<br>`State::exit` | `(PlanControl&);`<br>`(PlanControl&);`<br>`(PlanControl&);` | On activation<br>On re-activation<br>On deactivation |
| `void`<br>`void` | `State::update`<br>`State::react<TEvent>` | `(FullControl&);`<br>`(const TEvent&, FullControl&);` | Update active states<br>Let active state to react to event |
| `void`<br>`void` | `State::entryGuard`<br>`State::exitGuard` | `(GuardControl&);`<br>`(GuardControl&);` | Entry guard<br>Exit guard |

## `PlanControl`

| | | | | |
| - | - | - | - | - |
| `static` | `StateID` | `PlanControl::stateId<TState>();` | | Query ID for a state type |
| <br>`const` | `Context&`<br>`Context&` | `PlanControl::context();`<br>`PlanControl::context()` | <br>`const;` | Access [context](../wiki/Basic-Context) |
| <br>`const` | `Context&`<br>`Context&` | `PlanControl::_();`<br>`PlanControl::_()` | <br>`const;` | Alternative access [context](../wiki/Basic-Context) |
| | `CPlan`<br>`Plan` | `PlanControl::plan()`<br>`PlanControl::plan();` | `const;`<br><br> | Access `const` [plan](../wiki/Advanced-Plans)<br>Access mutable [plan](../wiki/Advanced-Plans) |
| `const` | `Transition&` | `PlanControl::request()` | `const;` | Query current transition request |
| `const` | `Transition&` | `PlanControl::previousTransitions()` | `const;` | Access the [last processed transition](../wiki/Advanced-Transition-History) |

## `FullControl` (includes everything from `PlanControl`)

| | | |
| - | - | - |
| `void`<br>`void` | `FullControl::changeTo(const StateID);`<br>`FullControl::changeTo<TState>();` | Initiate a transition |
| `void`<br>`void`<br>`void`<br>`void` | `FullControl::changeWith(const StateID, const Payload&);`<br>`FullControl::changeWith(const StateID, Payload&&);`<br>`FullControl::changeWith<TState>(const Payload&);`<br>`FullControl::changeWith<TState>(Payload&&);` | Initiate a transition with a [payload](../wiki/Advanced-Transition-Payloads) |
| `void`<br>`void` | `FullControl::succeed();`<br>`FullControl::fail();` | Succeed or fail a [task](../wiki/Advanced-Plans) |

## `GuardControl` (includes everything from `FullControl`)

| | | | |
| - | - | - | - |
| `const Transition&`<br>`const Transition&` | `FullControl::currentTransitions()`<br>`FullControl::pendingTransition()` | `const;`<br>`const;` | Query current transition<br>Query pending transition |
| `void` | `FullControl::cancelPendingTransition();` | | Cancel pending transition |
