# Initial DIS Conditions

Contains the initial information that a new DIS Entity was spawned using. Currently utilized for DIS entities to look up info on themselves during initialization.

```cpp
struct FInitialDISConditions
```

[Back to Top](#initial-dis-conditions)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FEntityStatePDU](#./EntityStatePDU)|[EntityStatePDU](#entitystatepdu)|The initial received Entity State PDU that this DIS entity was spawned from.|
|bool|[SpawnedFromNetwork](#spawnedfromnetwork)|Whether or not this DIS Entity was spawned from a received network packet.|

[Back to Top](#initial-dis-conditions)

---

## Constructors

|Name|Description|
|---|---|
|[FInitialDISConditions](#finitialdisconditions-default)()|Default constructor|
|[FInitialDISConditions](#finitialdisconditions)([FEntityStatePDU](#./EntityStatePDU) EntityStatePDU, bool SpawnedFromNetwork)|Constructor that takes in an Entity State PDU and a boolean.|

[Back to Top](#initial-dis-conditions)

---

## Details

### EntityStatePDU

```cpp
FEntityStatePDU EntityStatePDU
```

The initial received Entity State PDU that this DIS entity was spawned from.

[Back to Top](#initial-dis-conditions)

---

### SpawnedFromNetwork

```cpp
bool SpawnedFromNetwork
```

Whether or not this DIS Entity was spawned from a received network packet.

[Back to Top](#initial-dis-conditions)

---

### FInitialDISConditions (default)

```cpp
FInitialDISConditions()
```

Default constructor.

[Back to Top](#initial-dis-conditions)

---

### FInitialDISConditions

```cpp
FInitialDISConditions
(
	FEntityStatePDU EntityStatePDU, 
	bool SpawnedFromNetwork
)
```

Constructor that takes in an Entity State PDU and a boolean.

|Parameter|Description|
|---|---|
|EntityStatePDU|The initial received [FEntityStatePDU](#./EntityStatePDU) that this DIS entity was spawned from.|
|SpawnedFromNetwork|Whether or not this DIS Entity was spawned from a received network packet.|

[Back to Top](#initial-dis-conditions)

---