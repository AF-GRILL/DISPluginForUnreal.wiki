# Signal PDU

Struct container for all information that is contained inside of a DIS Signal PDU.

```cpp
struct FSignalPDU 
    : public FDistributedEmissionsFamilyPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/SignalPdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1SignalPdu.html)
* [PDUs/DistributedEmissionsFamily/GRILL_RadioCommunicationsFamilyPDU.h](./RadioCommunicationsFamilyPDU)

[Back to Top](#signal-pdu)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[Data](#data)|This field shall specify the audio or digital data conveyed by the radio transmission. The interpretation of the Data field depends on the value of the Encoding Scheme and TDL Type fields.|
|[FEncodingScheme](./EncodingScheme)|[EncodingScheme](#encodingscheme)|This field shall specify the encoding used in the Data field of this PDU. The Encoding Scheme shall be composed of a 2-bit field specifying the encoding class and a 14-bit field specifying either the encoding type, or the number of TDL messages contained in this Signal PDU.|
|int64|[SampleRate](#samplerate)|This field shall specify either (1) the sample rate in samples per second if the encoding class is encoded audio or (2) the data rate in bits per second for data transmissions. If the Encoding Class is database index, this field shall be zero.|
|int32|[Samples](#samples)|This field shall specify the number of samples in this PDU. If the Encoding Class is not encoded audio, this field shall be zero.|
|[ETDLType](../Enums//TDLType)|[TDLType](#tdltype)|This field shall specify the TDL Type as a 16-bit enumeration field when the encoding class is the raw binary, audio, application - specific, or database index representation of a TDL Message. When the data field is not representing a TDL Message, this field shall be set to zero.|

[Back to Top](#signal-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FSignalPDU](#fsignalpdu)()|Default constructor|

## Destructors

|Name|Description|
|---|---|
|[~FSignalPDU](#fsignalpdu-1)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)(const [DIS::SignalPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1SignalPdu.html)& SignalPDUIn)|Converts an OpenDIS SignalPdu struct to an [FSignalPDU](#signal-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FSignalPDU](#signal-pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::ElectromagneticEmissionBeamData](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1ElectromagneticEmissionBeamData.html)& out)|Conversion to OpenDIS SignalPdu struct|

[Back to Top](#signal-pdu)

---

## Details

### Data

```cpp
TArray<uint8> Data
```

This field shall specify the audio or digital data conveyed by the radio transmission. The interpretation of the Data field depends on the value of the Encoding Scheme and TDL Type fields.

Category: `GRILL DIS|Structs|PDUs|RadioCommunicationsFamily|Signal`

[Back to Top](#signal-pdu)

---

### EncodingScheme

```cpp
FEncodingScheme EncodingScheme
```

This field shall specify the encoding used in the Data field of this PDU. The Encoding Scheme shall be composed of a 2-bit field specifying the encoding class and a 14-bit field specifying either the encoding type, or the number of TDL messages contained in this Signal PDU.

Category: `GRILL DIS|Structs|PDUs|RadioCommunicationsFamily|Signal`

[Back to Top](#signal-pdu)

---

### SampleRate

```cpp
int64 SampleRate
```

This field shall specify either (1) the sample rate in samples per second if the encoding class is encoded audio or (2) the data rate in bits per second for data transmissions. If the Encoding Class is database index, this field shall be zero.

Category: `GRILL DIS|Structs|PDUs|RadioCommunicationsFamily|Signal`

Range: [0, 4294967295]

[Back to Top](#signal-pdu)

---

### Samples

```cpp
int32 Samples
```

This field shall specify the number of samples in this PDU. If the Encoding Class is not encoded audio, this field shall be zero.

Category: `GRILL DIS|Structs|PDUs|RadioCommunicationsFamily|Signal`

Range: [0, 65535]

[Back to Top](#signal-pdu)

---

### TDLType

```cpp
ETDLType TDLType
```

This field shall specify the TDL Type as a 16-bit enumeration field when the encoding class is the raw binary, audio, application - specific, or database index representation of a TDL Message. When the data field is not representing a TDL Message, this field shall be set to zero

Category: `GRILL DIS|Structs|PDUs|RadioCommunicationsFamily|Signal`

[Back to Top](#signal-pdu)

---

### FSignalPDU

```cpp
FSignalPDU() 
    : FRadioCommunicationsFamilyPDU()
```

Default constructor.

[Back to Top](#signal-pdu)

---

### ~FSignalPDU

```cpp
virtual ~FSignalPDU()
```

Default constructor.

[Back to Top](#signal-pdu)

---

### SetupFromOpenDIS

```cpp
SetupFromOpenDIS
(
    const DIS::SignalPdu& Data
)
```

Converts an OpenDIS SignalPdu struct to an [FSignalPDU](#signal-pdu) struct.

|Parameter|Description|
|---|---|
|Data|The OpenDIS SignalPdu struct to convert.|

[Back to Top](#signal-pdu)

---

### ToBytes

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS SignalPdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FSignalPDU](#signal-pdu).|

[Back to Top](#signal-pdu)

---

### ToOpenDIS

```cpp
void ToOpenDIS
(
    DIS::SignalPdu& out
)
```

Conversion to an array of bytes. Allows for an [FSignalPDU](#signal-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|out|The OpenDIS SignalPdu struct representation of this [FSignalPDU](#signal-pdu).|

[Back to Top](#signal-pdu)

---
