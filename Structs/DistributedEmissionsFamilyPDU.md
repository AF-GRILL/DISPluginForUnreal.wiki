# Distributed Emissions Family PDU

Struct container for all information that is contained inside of a Distributed Emissions Family PDU.

```cpp
struct FDistributedEmissionsFamilyPDU
	: public FPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/DistributedEmissionsFamilyPdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1DistributedEmissionsFamilyPdu.html)
* [PDUs/GRILL_PDU.h](./PDU)

[Back to Top](#distributed-emissions-family-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FDistributedEmissionsFamilyPDU](#fdistributedemissionsfamilypdu)()|Default constructor|

## Destructors

|Name|Description|
|---|---|
|[~FDistributedEmissionsFamilyPDU](#fdistributedemissionsfamilypdu-1)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)(const [DIS::DistributedEmissionsFamilyPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1DistributedEmissionsFamilyPdu.html)& DistributedEmissionsFamilyPDUIn)|Converts an OpenDIS DistributedEmissionsFamilyPdu struct to an [FDistributedEmissionsFamilyPDU](#distributed-emissions-family-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FDistributedEmissionsFamilyPDU](#distributed-emissions-family-pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::DistributedEmissionsFamilyPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1DistributedEmissionsFamilyPdu.html)& DistributedEmissionsFamilyPDUOut)|Conversion to OpenDIS DistributedEmissionsFamilyPdu struct|

[Back to Top](#distributed-emissions-family-pdu)

---

## Details

### FDistributedEmissionsFamilyPDU

```cpp
FDistributedEmissionsFamilyPDU() : FPDU()
```

Default constructor.

[Back to Top](#distributed-emissions-family-pdu)

---

### ~FDistributedEmissionsFamilyPDU

```cpp
virtual ~FDistributedEmissionsFamilyPDU()
```

Default destructor.

[Back to Top](#distributed-emissions-family-pdu)

---

### SetupFromOpenDIS

```cpp
void SetupFromOpenDIS
(
	const DIS::DistributedEmissionsFamilyPdu& DistributedEmissionsFamilyPDUIn
)
```

Converts an OpenDIS DistributedEmissionsFamilyPdu struct to an [FDistributedEmissionsFamilyPDU](#distributed-emissions-family-pdu) struct.

|Parameter|Description|
|---|---|
|DistributedEmissionsFamilyPDUIn|The OpenDIS DistributedEmissionsFamilyPdu struct to convert.|

[Back to Top](#distributed-emissions-family-pdu)

---

### ToBytes

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS DistributedEmissionsFamilyPdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FDistributedEmissionsFamilyPDU](#distributed-emissions-family-pdu).|

[Back to Top](#distributed-emissions-family-pdu)

---

### ToOpenDIS

```cpp
void ToOpenDIS
(
	DIS::DistributedEmissionsFamilyPdu& DistributedEmissionsFamilyPDUOut
)
```

Conversion to an array of bytes. Allows for an [FDistributedEmissionsFamilyPDU](#distributed-emissions-family-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|DistributedEmissionsFamilyPDUOut|The OpenDIS DistributedEmissionsFamilyPdu struct representation of this [FDistributedEmissionsFamilyPDU](#distributed-emissions-family-pdu).|

[Back to Top](#distributed-emissions-family-pdu)

---
