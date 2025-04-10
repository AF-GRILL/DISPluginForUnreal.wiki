# PDU Conversions BPFL

PDU Conversions Blueprint Function Library. Houses functions for converting PDU structs to bytes prior to sending out via a UDP send socket.

```cpp
class UPDUConversions_BPFL
    : public UBlueprintFunctionLibrary
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* [PDUMasterInclude.h](../Classes/PDUMasterInclude)
* [Kismet/BlueprintFunctionLibrary.h](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Kismet/UBlueprintFunctionLibrary/)

[Back to Top](#pdu-conversions-bpfl)

---

## Members

None

[Back to Top](#pdu-conversions-bpfl)

---

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertDesignatorPDUToBytes](#convert-designator-pdu-to-bytes)([FDesignatorPDU](../Structs/DesignatorPDU) DesignatorPDUIn)|Converts a designator PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertDetonationPDUToBytes](#convert-detonation-pdu-to-bytes)([FDetonationPDU](../Structs/DetonationPDU) DetonationPDUIn)|Converts a detonation PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertDistributedEmissionsFamilyPDUToBytes](#convert-distributed-emissions-family-pdu-to-bytes)([FDistributedEmissionsFamilyPDU](../Structs/DistributedEmissionsFamilyPDU) DistributedEmissionsFamilyPDUIn)|Converts a distributed emissions family PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertElectromagneticEmissionsPDUToBytes](#convert-electromagnetic-emissions-pdu-to-bytes)([FElectromagneticEmissionsPDU](../Structs/ElectromagneticEmissionsPDU) ElectromagneticEmissionsPDUIn)|Converts an electromagnetic emissions PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertEntityInfoFamilyPDUToBytes](#convert-entity-info-family-pdu-to-bytes)([FEntityInformationFamilyPDU](../Structs/EntityInformationFamilyPDU) EntityInfoFamilyPDUIn)|Converts an entity information family PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertEntityStatePDUToBytes](#convert-entity-state-pdu-to-bytes)([FEntityStatePDU](../Structs/EntityStatePDU) EntityStatePDUIn)|Converts an entity state PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertEntityStateUpdatePDUToBytes](#convert-entity-state-update-pdu-to-bytes)([FEntityStateUpdatePDU](../Structs/EntityStateUpdatePDU) EntityStateUpdatePDUIn)|Converts an entity state update PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertFirePDUToBytes](#convert-fire-pdu-to-bytes)([FFirePDU](../Structs/FirePDU) FirePDUIn)|Converts a fire PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertPDUToBytes](#convert-pdu-to-bytes)([FPDU](../Structs/PDU) PDUIn)|Converts a PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertRadioCommunicationsFamilyPDUToBytes](#convert-radio-communications-family-pdu-to-bytes)([FRadioCommunicationsFamilyPDU](../Structs/RadioCommunicationsFamilyPDU) RadioCommunicationsFamilyPDUIn)|Converts a radio communications family PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertRemoveEntityPDUToBytes](#convert-remove-entity-pdu-to-bytes)([FRemoveEntityPDU](../Structs/RemoveEntityPDU) RemoveEntityPDUIn)|Converts a remove entity PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertSignalPDUToBytes](#convert-signal-pdu-to-bytes)([FSignalPDU](../Structs/SignalPDU) SignalPDUIn)|Converts a signal PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertSimManagementFamilyPDUToBytes](#convert-sim-management-family-pdu-to-bytes)([FSimManagementFamilyPDU](../Structs/SimulationManagementFamilyPDU) SimManagementFamilyPDUIn)|Converts a simulation management family PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertStartResumePDUToBytes](#convert-start-resume-pdu-to-bytes)([FStartResumePDU](../Structs/StartResumePDU) StartResumePDUIn)|Converts a start/resume PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertStopFreezePDUToBytes](#convert-stop-freeze-pdu-to-bytes)([FStopFreezePDU](../Structs/StopFreezePDU) StopFreezePDUIn)|Converts a stop/freeze PDU into bytes|
|Public|static|[TArray](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ConvertWarfareFamilyPDUToBytes](#convert-warfare-family-pdu-to-bytes)([FWarfareFamilyPDU](../Structs/WarfareFamilyPDU) WarfareFamilyPDUIn)|Converts a warfare family PDU into bytes|

[Back to Top](#pdu-conversions-bpfl)

---

## Details

### Convert Designator PDU to Bytes

```cpp
public static TArray<uint8> ConvertDesignatorPDUToBytes
(
    FDesignatorPDU DesignatorPDUIn
)
```

Converts a Designator PDU into bytes.

Category: `GRILL DIS|PDU Conversions`

|Parameter|Description|
|---|---|
|DesignatorPDUIn|The Designator PDU to be converted|

|Returns|
|---|
|The byte representation of the information stored in the given Designator PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert Detonation PDU To Bytes

```cpp
public static TArray<uint8> ConvertDetonationPDUToBytes
(
    FDetonationPDU DetonationPDUIn
)
```

Converts a detonation PDU into bytes.

Category: `GRILL DIS|PDU Conversions`

|Parameter|Description|
|---|---|
|DetonationPDUIn|The detonation PDU to be converted|

|Returns|
|---|
|The byte representation of the information stored in the given detonation PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert Distributed Emissions Family PDU To Bytes

```cpp
public static TArray<uint8> ConvertDistributedEmissionsFamilyPDUToBytes
(
    FDistributedEmissionsFamilyPDU DistributedEmissionsFamilyPDUIn
)
```

Converts a distributed emissions family PDU into bytes.

Category: `GRILL DIS|PDU Conversions`

|Parameter|Description|
|---|---|
|DistributedEmissionsFamilyPDUIn|The distributed emissions family PDU to be converted|

|Returns|
|---|
|The byte representation of the information stored in the given distributed emissions family PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert Electromagnetic Emissions PDU To Bytes

```cpp
public static TArray<uint8> ConvertElectromagneticEmissionsPDUToBytes
(
    FElectromagneticEmissionsPDU ElectromagneticEmissionsPDUIn
)
```

Converts a electromagnetic emissions PDU into bytes.

Category: `GRILL DIS|PDU Conversions`

|Parameter|Description|
|---|---|
|ElectromagneticEmissionsPDUIn|The electromagnetic emissions PDU to be converted|

|Returns|
|---|
|The byte representation of the information stored in the given electromagnetic emissions PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert Entity Info Family PDU To Bytes

```cpp
public static TArray<uint8> ConvertEntityInfoFamilyPDUToBytes
(
    FEntityInformationFamilyPDU EntityInfoFamilyPDUIn
)
```

Converts an information family PDU into bytes.

Category: `GRILL DIS|PDU Conversions`

|Parameter|Description|
|---|---|
|EntityInfoFamilyPDUIn|The information family PDU to be converted|

|Returns|
|---|
|The byte representation of the information stored in the given information family PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert Entity State PDU To Bytes

```cpp
public static TArray<uint8> ConvertEntityStatePDUToBytes
(
    FEntityStatePDU EntityStatePDUIn
)
```

Converts an entity state PDU into bytes.

Category: `GRILL DIS|PDU Conversions`

|Parameter|Description|
|---|---|
|EntityStatePDU|The entity state pdu to convert|

|Returns|
|---|
|The byte representation of the given entity state PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert Entity State Update PDU To Bytes

```cpp
public static TArray<uint8> ConvertEntityStateUpdatePDUToBytes
(
    FEntityStateUpdatePDU EntityStateUpdatePDUIn
)
```

Converts an entity state update PDU into bytes.

Category: `GRILL DIS|PDU Conversions`

|Paramerter|Description|
|---|---|
|EntityStateUpdatePDUIn|The entity state update PDU to be converted|

|Returns|
|---|
|The byte representation of the given entity state update PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert Fire PDU To Bytes

```cpp
public static TArray<uint8> ConvertFirePDUToBytes
(
    FFirePDU FirePDUIn
)
```

Converts a fire PDU into bytes.

Category: `GRILL DIS|PDU Conversions`

|Parameter|Description|
|---|---|
|FirePDUIn|The fire PDU to be converted|

|Returns|
|---|
|The byte representation of the given fire PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert PDU To Bytes

```cpp
public static TArray<uint8> ConvertPDUToBytes
(
    FPDU PDUIn
)
```

Converts a PDU into bytes

Category: `GRILL DIS|PDU Conversions`

|Parameter|Description|
|---|---|
|PDUIn|The PDU to convert|

|Returns|
|---|
|The byte representation of the given PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert Radio Communications Family PDU To Bytes

```cpp
public static TArray<uint8> ConvertRadioCommunicationsFamilyPDUToBytes
(
    FRadioCommunicationsFamilyPDU RadioCommunicationsFamilyPDUIn
)
```

Converts a radio communications family PDU into bytes.

|Parameter|Description|
|---|---|
|RadioCommunicationsFamilyPDUIn|The radio communications family PDU to be converted|

|Returns|
|---|
|The byte representation of the given radio communications family PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert Remove Entity PDU To Bytes

```cpp
public static TArray<uint8> ConvertRemoveEntityPDUToBytes
(
    FRemoveEntityPDU RemoveEntityPDUIn
)
```

Converts a remove entity PDU into bytes.

|Parameter|Description|
|---|---|
|RemoveEntityPDUIn|The remove entity PDU to be converted|

|Returns|
|---|
|The byte representation of the given remove entity PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert Signal PDU To Bytes

```cpp
public static TArary<uint8> ConvertSignalPDUToBytes
(
    FSignalPDU SignalPDUIn
)
```

Converts a signal PDU into bytes.

Category: `GRILL DIS|PDU Conversions`

|Parameter|Description|
|---|---|
|SignalPDUIn|The signal PDU to convert|

|Returns|
|---|
|The byte representation of the given signal PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert Sim Management Family PDU To Bytes

```cpp
public static TArary<uint8> ConvertSimManagementFamilyPDUToBytes
(
    FSimulationManagementFamilyPDU SimManagementFamilyPDUIn
)
```

Converts a simulation management family PDU into bytes.

Category: `GRILL DIS|PDU Conversions`

|Parameter|Description|
|---|---|
|SimManagementFamilyPDUIn|The simulation management family PDU to convert|

|Returns|
|---|
|The byte representation of the given simulation management family PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert Start Resume PDU To Bytes

```cpp
public static TArary<uint8> ConvertStartResumePDUToBytes
(
    FStartResumePDU StartResumePDUIn
)
```

Converts a start/resume PDU into bytes.

Category: `GRILL DIS|PDU Conversions`

|Parameter|Description|
|---|---|
|StartResumePDUIn|The start/resume pdu to be converted|

|Returns|
|---|
|The byte representation of the given start/resume PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert Stop Freeze PDU To Bytes

```cpp
public static TArary<uint8> ConvertStopFreezePDUToBytes
(
    FStopFreezePDU StopFreezePDUIn
)
```

Converts a stop/freeze PDU into bytes.

Category: `GRILL DIS|PDU Conversions`

|Parameter|Description|
|---|---|
|StopFreezePDUIn|The stop/freeze pdu to be converted|

|Returns|
|---|
|The byte representation of the given stop/freeze PDU|

[Back to Top](#pdu-conversions-bpfl)

---

### Convert Warfare Family PDU To Bytes

```cpp
public static TArary<uint8> ConvertWarfareFamilyPDUToBytes
(
    FWarfareFamilyPDU WarfareFamilyPDUIn
)
```

Converts a warfare family PDU into bytes.

Category: `GRILL DIS|PDU Conversions`

|Parameter|Description|
|---|---|
|WarfareFamilyPDUIn|The warfare family pdu to be converted|

|Returns|
|---|
|The byte representation of the given warfare family PDU|

[Back to Top](#pdu-conversions-bpfl)

---
