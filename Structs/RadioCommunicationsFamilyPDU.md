# Radio Communications Family PDU

Struct container for all information that is contained inside of a Radio Communications Family PDU.

```cpp
struct FRadioCommunicationsFamilyPDU
	: public FPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/RadioCommunicationsFamilyPdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1RadioCommunicationsFamilyPdu.html)
* [PDUs/GRILL_PDU.h](./PDU)

[Back to Top](#radio-communications-family-pdu)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FEntityID](./EntityID.md)|[EntityID](#entityid)|The site, application, and unique identifier for the entity that is the source of the communication.|
|int32|[RadioID](#radioid)|The particular radio within an entity.|

[Back to Top](#radio-communications-family-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FRadioCommunicationsFamilyPDU](#fradiocommunicationsfamilypdu)()|Default constructor|

## Destructors

|Name|Description|
|---|---|
|[~FRadioCommunicationsFamilyPDU](#fradiocommunicationsfamilypdu-1)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)(const [DIS::RadioCommunicationsFamilyPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1RadioCommunicationsFamilyPdu.html)& RadioCommunicationsFamilyPDUIn)|Converts an OpenDIS RadioCommunicationsFamilyPdu struct to an [FRadioCommunicationsFamilyPDU](#radio-communications-family-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for a [FRadioCommunicationsFamilyPDU](#radio-communications-family-pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::RadioCommunicationsFamilyPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1RadioCommunicationsFamilyPdu.html)& RadioCommunicationsFamilyPDUOut)|Conversion to OpenDIS RadioCommunicationsFamilyPdu struct|

[Back to Top](#radio-communications-family-pdu)

---

## Details

### EntityID

```cpp
FEntityID EntityID
```

The site, application, and unique identifier for the entity that is the source of the communication.

Category: `GRILL DIS|Structs|PDUs|RadioCommunicationsFamily`

[Back to Top](#radio-communications-family-pdu)

---

### RadioID

```cpp
int32 RadioID
```

The particular radio within an entity.

Category: `GRILL DIS|Structs|PDUs|RadioCommunicationsFamily`

Range: [0, 65535]

[Back to Top](#radio-communications-family-pdu)

---

### FRadioCommunicationsFamilyPDU

```cpp
FRadioCommunicationsFamilyPDU() : FPDU()
```

Default constructor.

[Back to Top](#radio-communications-family-pdu)

---

### ~FRadioCommunicationsFamilyPDU

```cpp
virtual ~FRadioCommunicationsFamilyPDU()
```

Default destructor.

[Back to Top](#radio-communications-family-pdu)

---

### SetupFromOpenDIS

```cpp
void SetupFromOpenDIS
(
	const DIS::RadioCommunicationsFamilyPdu& RadioCommunicationsFamilyPDUIn
)
```

Converts an OpenDIS RadioCommunicationsFamilyPdu struct to an [FRadioCommunicationsFamilyPDU](#radio-communications-family-pdu) struct.

|Parameter|Description|
|---|---|
|RadioCommunicationsFamilyPDUIn|The OpenDIS RadioCommunicationsFamilyPdu struct to convert.|

[Back to Top](#radio-communications-family-pdu)

---

### ToBytes

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS RadioCommunicationsFamilyPdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FRadioCommunicationsFamilyPDU](#radio-communications-family-pdu).|

[Back to Top](#radio-communications-family-pdu)

---

### ToOpenDIS

```cpp
void ToOpenDIS
(
	DIS::RadioCommunicationsFamilyPdu& RadioCommunicationsFamilyPDUOut
)
```

Conversion to an array of bytes. Allows for an [FRadioCommunicationsFamilyPDU](#radio-communications-family-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|DistributedEmissionsFamilyPDUOut|The OpenDIS RadioCommunicationsFamilyPdu struct representation of this [FRadioCommunicationsFamilyPDU](#radio-communications-family-pdu).|

[Back to Top](#radio-communications-family-pdu)

---
