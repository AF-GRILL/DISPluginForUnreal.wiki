# PDU

Struct container for all information that is contained inside of all DIS PDUs.
The base form of a PDU within the plugin.

```cpp
struct FPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/Pdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1Pdu.html)
* [DISEnumsAndStructs.h](#../Classes/DISEnumsAndStructs)

[Back to Top](#pdu)

---

## Members

|Type|Name|Description|
|---:|---|---|
|uint8|[ExerciseID](#exerciseid)|The DIS Exercise ID that this PDU is associated with|
|uint8|[Length](#length)|Length, in bytes, of the PDU|
|uint8|[Padding](#padding)|Zero-filled array of padding|
|[EPDUType](#../Enums/PDUType)|[PduType](#pdutype)|Type of pdu, unique for each PDU struct|
|uint8|[ProtocolFamily](#protocolfamily)|Value that refers to the protocol family, e.g. SimulationManagement, etc.|
|uint8|[ProtocolVersion](#protocolversion)|The version of the protocol. 5=DIS-1995, 6=DIS-1998.|
|uint8|[Timestamp](#timestamp)|Timestamp, either relative or UTC. This field shall specify the time which the data in the PDU is valid.|

[Back to Top](#pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FPDU](#fpdu)()|Default constructor|

## Destructors
|Name|Description|
|---|---|
|[~FPDU](#~fpdu)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[DISDataStreamToBytes](#disdatastreamtobytes)([DIS::DataStream](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1DataStream.html) DataStream)|Converts a DIS DataStream to an array of bytes.|
||[SetupFromOpenDIS](#setupfromopendis)([DIS::DetonationPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1Pdu.html)* PDUIn)|Converts an OpenDIS Pdu struct to an [FPDU](#pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FPDU](#pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::DetonationPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1Pdu.html)& PDUOut)|Conversion to OpenDIS Pdu struct|

[Back to Top](#pdu)

---

## Details

### ExerciseID

```cpp
uint8 ExerciseID
```

The DIS Exercise ID that this PDU is associated with.

Category: `GRILL DIS|Structs|PDUs`

[Back to Top](#detonation-pdu)

---

### Length

```cpp
uint8 Length
```

Length, in bytes, of the PDU.

[Back to Top](#detonation-pdu)

---

### Padding

```cpp
uint8 Padding
```

Zero-filled array of padding.

[Back to Top](#detonation-pdu)

---

### LocationInEntityCoords

```cpp
EPDUType PduType
```

Type of pdu, unique for each PDU struct.

[Back to Top](#detonation-pdu)

---

### ProtocolFamily

```cpp
uint8 ProtocolFamily
```

Value that refers to the protocol family, e.g. SimulationManagement, etc.

[Back to Top](#detonation-pdu)

---

### ProtocolVersion

```cpp
uint8 ProtocolVersion
```

The version of the protocol. 5=DIS-1995, 6=DIS-1998.

[Back to Top](#detonation-pdu)

---

### Timestamp

```cpp
uint8 Timestamp
```

Timestamp, either relative or UTC. This field shall specify the time which the data in the PDU is valid.

[Back to Top](#detonation-pdu)

---

### FPDU

```cpp
FPDU()
```

Default constructor.

[Back to Top](#pdu)

---

### ~FPDU

```cpp
virtual ~FPDU()
```

Default destructor.

[Back to Top](#pdu)

---

### DISDataStreamToBytes

```
TArray<uint8> DISDataStreamToBytes
(
	DIS::DataStream DataStream
)
```

Converts a DIS DataStream to an array of bytes.

|Parameter|Description|
|---|---|
|DataStream|The DIS DataStream to convert to an array of bytes.|

|Returns|
|---|
|An array of bytes containing the information from the given DIS DataStream.|

[Back to Top](#pdu)

---

### SetupFromOpenDIS

```cpp
void SetupFromOpenDIS
(
	DIS::Pdu* PDUIn
)
```

Converts an OpenDIS Pdu struct to an [FPDU](#pdu) struct.

|Parameter|Description|
|---|---|
|PDUIn|The OpenDIS Pdu struct to convert.|

[Back to Top](#pdu)

---

### ToBytes

```cpp
void ToOpenDIS
(
	DIS::DetonationPdu& PDUOut
)
```

Conversion to an array of bytes. Allows for an [FPDU](#pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|PDUOut|The OpenDIS Pdu struct representation of this [FPDU](#pdu).|

[Back to Top](#pdu)

---

### ToOpenDIS

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS DetonationPdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FPDU](#pdu).|

[Back to Top](#pdu)

---