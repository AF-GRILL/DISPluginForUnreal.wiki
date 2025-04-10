# Entity Information Family PDU

Struct container for all information that is contained inside of a Entity Information Family PDU.

```cpp
struct FEntityInformationFamilyPDU 
	: public FPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/EntityInformationFamilyPdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityInformationFamilyPdu.html)
* [PDUs/GRILL_PDU.h](./PDU)

[Back to Top](#entity-information-family-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FEntityInformationFamilyPDU](#fentityinformationfamilypdu)()|Default constructor|

## Destructors

|Name|Description|
|---|---|
|[~FEntityInformationFamilyPDU](#fentityinformationfamilypdu-1)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)(const [DIS::EntityInformationFamilyPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityInformationFamilyPdu.html)& EntityInfoFamilyPDUIn)|Converts an OpenDIS EntityInformationFamilyPdu struct to an [FEntityInformationFamilyPDU](#entity-information-family-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FEntityInformationFamilyPDU](#entity-information-family-pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::EntityInformationFamilyPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityInformationFamilyPdu.html)& EntityInfoFamilyPDUOut)|Conversion to OpenDIS EntityInformationFamilyPdu struct|

[Back to Top](#entity-information-family-pdu)

---

## Details

### FEntityInformationFamilyPDU

```cpp
FEntityInformationFamilyPDU() : FPDU()
```

Default constructor.

[Back to Top](#entity-information-family-pdu)

---

### ~FEntityInformationFamilyPDU

```cpp
virtual ~FEntityInformationFamilyPDU()
```

Default destructor.

[Back to Top](#entity-information-family-pdu)

---

### SetupFromOpenDIS

```cpp
void SetupFromOpenDIS
(
	const DIS::EntityInformationFamilyPdu& EntityInfoFamilyPDUIn
)
```

Converts an OpenDIS EntityInformationFamilyPdu struct to an [FEntityInformationFamilyPDU](#entity-information-family-pdu) struct.

|Parameter|Description|
|---|---|
|EntityInfoFamilyPDUIn|The OpenDIS EntityInformationFamilyPdu struct to convert.|

[Back to Top](#entity-information-family-pdu)

---

### ToBytes

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS EntityInformationFamilyPdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FEntityInformationFamilyPDU](#entity-information-family-pdu).|

[Back to Top](#entity-information-family-pdu)

---

### ToOpenDIS

```cpp
void ToOpenDIS
(
	DIS::EntityInformationFamilyPdu& EntityInfoFamilyPDUOut
)
```

Conversion to an array of bytes. Allows for an [FEntityInformationFamilyPDU](#entity-information-family-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|EntityInfoFamilyPDUOut|The OpenDIS EntityInformationFamilyPdu struct representation of this [FEntityInformationFamilyPDU](#entity-information-family-pdu).|

[Back to Top](#entity-information-family-pdu)

---
