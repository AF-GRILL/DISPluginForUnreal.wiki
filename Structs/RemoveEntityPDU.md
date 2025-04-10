# Remove Entity PDU

Struct container for all information that is contained inside of DIS Remove Entity PDUs.

```cpp
struct FRemoveEntityPDU
	: public FSimulationManagementFamilyPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/RemoveEntityPdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1RemoveEntityPdu.html)
* [PDUs/SimManagementFamily/GRILL_SimulationManagementFamilyPDU.h](./SimulationManagementFamilyPDU)

[Back to Top](#remove-entity-pdu)

---

## Members

|Type|Name|Description|
|---:|---|---|
|int64|[RequestID](#requestid)|The specific and unique entity removal request ID.|

[Back to Top](#remove-entity-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FRemoveEntityPDU](#fremoveentitypdu)()|Default constructor|

## Destructors

|Name|Description|
|---|---|
|[~FRemoveEntityPDU](#fremoveentitypdu-1)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)(const [DIS::RemoveEntityPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1RemoveEntityPdu.html)& RemoveEntityPDUIn)|Converts an OpenDIS RemoveEntityPdu struct to an [FRemoveEntityPDU](#remove-entity-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FRemoveEntityPDU](#remove-entity-pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::RemoveEntityPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1RemoveEntityPdu.html)& PDUOut)|Conversion to OpenDIS RemoveEntityPdu struct|

[Back to Top](#remove-entity-pdu)

---

## Details

### RequestID

```cpp
int64 RequestID
```

The specific and unique entity removal request ID.

Category: `GRILL DIS|Structs|PDUs|RemoveEntity`

Range: [0, 4294967295]

[Back to Top](#remove-entity-pdu)

---

### FRemoveEntityPDU

```cpp
FRemoveEntityPDU()
```

Default constructor.

[Back to Top](#remove-entity-pdu)

---

### ~FRemoveEntityPDU

```cpp
virtual ~FRemoveEntityPDU()
```

Default destructor.

[Back to Top](#remove-entity-pdu)

---

### SetupFromOpenDIS

```cpp
void SetupFromOpenDIS
(
	const DIS::RemoveEntityPdu& RemoveEntityPDUIn
)
```

Converts an OpenDIS RemoveEntityPdu struct to an [FRemoveEntityPDU](#remove-entity-pdu) struct.

|Parameter|Description|
|---|---|
|RemoveEntityPDUIn|The OpenDIS RemoveEntityPdu struct to convert.|

[Back to Top](#remove-entity-pdu)

---

### ToBytes

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS RemoveEntityPdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FRemoveEntityPDU](#remove-entity-pdu).|

[Back to Top](#remove-entity-pdu)

---

### ToOpenDIS

```cpp
void ToOpenDIS
(
	DIS::RemoveEntityPdu& RemoveEntityPDUOut
)
```

Conversion to an array of bytes. Allows for an [FRemoveEntityPDU](#remove-entity-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|RemoveEntityPDUOut|The OpenDIS RemoveEntityPdu struct representation of this [FRemoveEntityPDU](#remove-entity-pdu).|

[Back to Top](#remove-entity-pdu)

---
