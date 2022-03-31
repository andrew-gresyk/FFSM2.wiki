# Serialization

1. FSM instance can be stored to `char` buffer and restored from it.

1. Serialization can be used for saving FSM to file or network replication.

## Tests

- [test_serialization](../blob/master/test/test_serialization.cpp)

## [Feature Macros](../wiki/Configuration-Feature-Macros)

1. Enable serialization support

    ```cpp
    #define FFSM2_ENABLE_SERIALIZATION
    #include <ffsm2/machine.hpp>
    ```

## [Instance Methods](../wiki/Basic-Instance-Methods)

| | | |
| - | - | - |
| `void` | `Instance::save(SerialBuffer& buffer) const;` | Store instance state |
| `void` | `Instance::load(const SerialBuffer& buffer);` | Restore instance state |

## `SerialBuffer`

| | | | | |
| - | - | - | - | - |
| | `void` | `SerialBuffer::clear();` | | Clear buffer |
| <br>`const` | `Data&`<br>`Data&` | `SerialBuffer::data();`<br>`SerialBuffer::data()` | <br>`const;` | Data access |
