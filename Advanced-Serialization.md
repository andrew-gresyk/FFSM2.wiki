# Serialization

1. FSM instance can be stored to `char` buffer and restored from it.

1. Serialization can be used for saving FSM to file or network replication.

---

## Tests

- [test_serialization](../blob/master/test/test_serialization.cpp)

---

## [Feature Macros](../wiki/Configuration-Feature-Macros)

1. Enable serialization support

        #define FFSM2_ENABLE_SERIALIZATION

## [Instance Methods](../wiki/Basic-Instance-Methods)

1. Store FSM instance:

        void save(SerialBuffer& buffer) const;

1. Restore FSM instance:

        void load(const SerialBuffer& buffer);

---

## State Methods (TBD)

## `SerialBuffer`

1. `Data` type:

    	using Data = uint8_t[N];

1. Clear buffer:

        void clear();

1. `Data` access:

        Data& data();
        const Data& data() const;
