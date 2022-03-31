# Context

1. Context is a user-defined type, for sharing data between user scope, and state methods.

	```cpp
	struct Context {};
	using Config = ffsm2::Config::ContextT<Context&>;
	using M = ffsm2::MachineT<Config>;
	```

## Tests

- [test_contexts](../blob/master/test/test_contexts.cpp)

## [Instance Configuration](../wiki/Configuration-Instance)

1. Set context type (can be a value, a reference or a pointer):

	```cpp
	using Config = ffsm2::Config
						::ContextT<TContext>;

    using M = ffsm2::MachineT<Config>;
    ```

## [Instance Methods](../wiki/Basic-Instance-Methods)

| | | | |
| - | - | - | - |
| | | `Instance(const Context&);` | Construct FSM instance with context |
| <br>`const` | `Context&`<br>`Context&` | `Instance::context();`<br>`Instance::context() const;` | Access context |
| | `void` | `Instance::setContext(const Context&);` | Assign context |
