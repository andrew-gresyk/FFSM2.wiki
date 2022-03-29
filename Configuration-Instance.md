# Instance Configuration

1. FSM instance is configured by defining `Config` type, and passing it into `ffsm2::MachineT<TConfig>`:

        using Config = ffsm2::Config;
        using M = ffsm2::MachineT<Config>;

1. Multiple `ffsm2::Config` sub-types can be combined together:

        using Config = ffsm2::Config
                            ::ContextT<TC>
                            ::ManualActivation
                            ::PayloadT<TP>;

---

## Configuration Settings

1. Set [context](../wiki/Basic-Context)

        `ContextT<>`

1. Enable [manual activation](../wiki/Advanced-Manual-Activation)

        `ManualActivation`

1. Set transition destination substitution limit

        `SubstitutionLimitN<>`

1. Set maximum number of tasks across all [plans](../wiki/Advanced-Plans) of the FSM instance

        `TaskCapacityN<uint16_t>` 

1. Enable [transition payloads](../wiki/Advanced-Transition-Payloads) (if not `void`)

        `PayloadT<Type>`
