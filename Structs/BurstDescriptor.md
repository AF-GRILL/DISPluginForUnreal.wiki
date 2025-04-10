# Burst Descriptor

Represents the firing of a round or a burst of ammunition in the DIS standard.

```cpp
struct FBurstDescriptor
```

[Back to Top](#burst-descriptor)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FEntityType](./EntityType)|[EntityType](#entity-type)|The entity type of the munition.|
|int32|[Fuse](#fuse)|The fuse shall be specified by a 16-bit enumeration and specify the type of fuse the munition has.|
|int32|[Quantity](#quantity)|Quantity shall represent the number of rounds fired in the burst for the munition specified.|
|int32|[Rate](#rate)|The Rate shall represent the rounds per minute for the munition specified.|
|float|[Warhead](#warhead)|The warhead shall be specified by a 16-bit enumeration and specify the type of warhead the munition has.|

[Back to Top](#burst-descriptor)

---

## Constructors

|Name|Description|
|---|---|
|[FBurstDescriptor](#fburstdescriptor)()|Default constructor|
|[FBurstDescriptor](#fburstdescriptor-1)()|Constructor that takes in an OpenDIS Burst Descriptor struct|

## Functions

|Return|Name|Description|
|---:|---|---|
|[DIS::BurstDescriptor](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1BurstDescriptor.html)|[ToOpenDIS](#toopendis)()|Conversion to OpenDIS BurstDescriptor struct|

[Back to Top](#burst-descriptor)

---

## Details

### Entity Type

```cpp
FEntityType EntityType
```

The entity type of the munition.

Category: `GRILL DIS|Structs`

[Back to Top](#burst-descriptor)

---

### Fuse

```cpp
int32 Fuse
```

The fuse shall be specified by a 16-bit enumeration and specify the type of fuse the munition has.

Category: `GRILL DIS|Structs`

[Back to Top](#burst-descriptor)

---

### Quantity

```cpp
int32 Quantity
```

Quantity shall represent the number of rounds fired in the burst for the munition specified.

Category: `GRILL DIS|Structs`

[Back to Top](#burst-descriptor)

---

### Rate

```cpp
int32 Rate
```

The Rate shall represent the rounds per minute for the munition specified.

Category: `GRILL DIS|Structs`

[Back to Top](#burst-descriptor)

---

### Warhead

```cpp
int32 Warhead
```

The warhead shall be specified by a 16-bit enumeration and specify the type of warhead the munition has.

Category: `GRILL DIS|Structs`

[Back to Top](#burst-descriptor)

---

### FBurstDescriptor

```cpp
FBurstDescriptor()
```

Default constructor

[Back to Top](#burst-descriptor)

---

### FBurstDescriptor

```cpp
FBurstDescriptor(DIS::BurstDescriptor BurstDescriptor)
```

Constructor that takes in the OpenDIS BurstDescriptor struct

|Parameter|Description|
|---|---|
|BurstDescriptor|The OpenDIS BurstDescriptor struct to convert to an [FBurstDescriptor](#burst-descriptor) struct.|

[Back to Top](#burst-descriptor)

---

### ToOpenDIS

```cpp
DIS::BurstDescriptor ToOpenDIS() const
```

Conversion to OpenDIS BurstDescriptor struct.

|Returns|
|---|
|The OpenDIS BurstDescriptor struct representation of this [FBurstDescriptor](#burst-descriptor).|

[Back to Top](#burst-descriptor)

---
