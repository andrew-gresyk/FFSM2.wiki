# Logging

1. Inherit a class from `LoggerInterface` to implement a custom logging solution.

---

## Tests

- [tools](../blob/master/test/tools.hpp)

---

## [Feature Macros](../wiki/Configuration-Feature-Macros)

1. Enable logging support:

        `#define FFSM2_ENABLE_LOG_INTERFACE`

1. Log **all** state methods, not just the user-overriden ones:

        `#define FFSM2_ENABLE_VERBOSE_DEBUG_LOG`

---

## `LoggerInterface`

1. Record state method call:

    	virtual void recordMethod(Context&, const StateID, const Method);

1. Record successful transition:

    	virtual void recordTransition(Context&, const StateID, const StateID);

1. Record [task or plan](../wiki/Advanced-Plans) status:

        virtual void recordTaskStatus(Context&, const StateID, const StatusEvent);
        virtual void recordPlanStatus(Context&, const StatusEvent);

1. Record a cancelled pending transition:

        virtual void recordCancelledPending(Context&, const StateID);

## [Instance Methods](../wiki/Basic-Instance-Methods)

1. Construct an instance:

        struct Logger : LoggerInterface { /* .. */ };
        Context context;
        Logger logger;
        FSM::Instance machine{context, &logger};

1. Attach logger after construction:

        void attachLogger(Logger* const);
