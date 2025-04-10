# Warfare Family PDU

Struct container for all information that is contained inside of DIS Warefare Family PDUs.

```cpp
struct FWarfareFamilyPDU
	: public FPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/WarfareFamilyPdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1WarfareFamilyPdu.html)
* [PDUs/GRILL_PDU.h](./PDU)

[Back to Top](warfare-family-pdu)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FEntityID](./EntityID)|[FiringEntityID](#firingentityid)|The ID of the firing entity.|
|[FEntityID](./EntityID)|[TargetEntityID](#targetentityid)|The ID of the intended target if known.|

[Back to Top](warfare-family-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FWarfareFamilyPDU](#fwarfarefamilypdu)()|Default constructor|

## Destructors

|Name|Description|
|---|---|
|[~FWarfareFamilyPDU](#fwarfarefamilypdu-1)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)(const [DIS::WarfareFamilyPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1WarfareFamilyPdu.html)& WarfareFamilyPDUIn)|Converts an OpenDIS WarfareFamilyPdu struct to an [FWarfareFamilyPDU](warfare-family-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FWarfareFamilyPDU](warfare-family-pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::WarfareFamilyPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1WarfareFamilyPdu.html)& WarfareFamilyPDUIn)|Conversion to OpenDIS WarfareFamilyPdu struct|

[Back to Top](warfare-family-pdu)

---

## Details

### FiringEntityID

```cpp
FEntityID FiringEntityID
```

The ID of the firing entity.

Category: `GRILL DIS|Structs|PDUs|WarfareFamily`

[Back to Top](warfare-family-pdu)

---

### TargetEntityID

```cpp
FEntityID TargetEntityID
```

The ID of the intended target if known.

Category: `GRILL DIS|Structs|PDUs|WarfareFamily`

[Back to Top](warfare-family-pdu)

---

### FWarfareFamilyPDU

```cpp
FWarfareFamilyPDU() : FPDU()
```

Default constructor.

[Back to Top](warfare-family-pdu)

---

### ~FWarfareFamilyPDU

```cpp
virtual ~FWarfareFamilyPDU()
```

Default destructor.

[Back to Top](warfare-family-pdu)

---

### SetupFromOpenDIS

```cpp
void SetupFromOpenDIS
(
	const DIS::WarfareFamilyPdu& WarfareFamilyPDUIn
)
```

Converts an OpenDIS WarfareFamilyPdu struct to an [FWarfareFamilyPDU](warfare-family-pdu) struct.

|Parameter|Description|
|---|---|
|WarfareFamilyPDUIn|The OpenDIS WarfareFamilyPdu struct to convert.|

[Back to Top](warfare-family-pdu)

---

### ToBytes

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS WarfareFamilyPdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FWarfareFamilyPDU](warfare-family-pdu).|

[Back to Top](warfare-family-pdu)

---

### ToOpenDIS

```cpp
void ToOpenDIS
(
	DIS::WarfareFamilyPdu& WarfareFamilyPDUOut
)
```

Conversion to an array of bytes. Allows for an [FWarfareFamilyPDU](warfare-family-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|WarfareFamilyPDUOut|The OpenDIS WarfareFamilyPdu struct representation of this [FWarfareFamilyPDU](warfare-family-pdu).|

[Back to Top](warfare-family-pdu)

---
