# Context

1. Context is a user-defined type, for sharing data between user scope, and state methods.

		struct Context {};
		using Config = ffsm2::Config::ContextT<Context&>;
		using M = ffsm2::MachineT<Config>;

---

## Tests

- [test_contexts](../blob/master/test/test_contexts.cpp)

---

## [Instance Configuration](../wiki/Configuration-Instance)

1. Set context type (can be a value, a reference or a pointer):

        using Config = ffsm2::Config::ContextT<TContext>;

## [Instance Methods](../wiki/Basic-Instance-Methods)

1. FSM instance is created with a context:

		Context c;
		FSM::Instance machine{c};

1. Context can be accessed from FSM instance:

		Context& c = machine.context();

1. Post-construction, context can be updated:

		Context nc;
		machine.setContext(nc);
