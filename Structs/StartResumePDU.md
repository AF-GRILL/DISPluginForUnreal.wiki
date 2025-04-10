# Start Resume PDU

Struct container for all information that is contained inside of DIS Start Resume PDUs.

```cpp
struct FStartResumePDU
	: public FSimulationManagementFamilyPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/StartResumePdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1StartResumePdu.html)
* [PDUs/SimManagementFamily/GRILL_SimulationManagementFamilyPDU.h](./SimulationManagementFamilyPDU)

[Back to Top](#start-resume-pdu)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FClockTime](./ClockTime)|[RealWorldTime](#realworldtime)|The real-world time at which the entity/exercise is to start/resume in the exercise.|
|int64|[RequestID](#requestid)|The specific and unique start/resume request being made by the simulation.|
|[FClockTime](./ClockTime)|[SimulationTime](#simulationtime)|The shared time being simulated within a simulation exercise.|

[Back to Top](#start-resume-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FStartResumePDU](#fstartresumepdu)()|Default constructor|

## Destructors

|Name|Description|
|---|---|
|[~FStartResumePDU](#fstartresumepdu-1)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)(const [DIS::StartResumePdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1StartResumePdu.html)& StartResumePDUIn)|Converts an OpenDIS StartResumePdu struct to an [FStartResumePDU](#start-resume-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FStartResumePDU](#start-resume-pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::StartResumePdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1StartResumePdu.html)& StartResumePDUOut)|Conversion to OpenDIS StartResumePdu struct|

[Back to Top](#start-resume-pdu)

---

## Details

### RealWorldTime

```cpp
FClockTime RealWorldTime
```

The real-world time at which the entity/exercise is to start/resume in the exercise.

Category: `GRILL DIS|Structs|PDUs|StartResume`

[Back to Top](#start-resume-pdu)

---

### RequestID

```cpp
int64 RequestID
```

The specific and unique start/resume request being made by the simulation.

Category: `GRILL DIS|Structs|PDUs|StartResume`

Range: [0, 4294967295]

[Back to Top](#start-resume-pdu)

---

### SimulationTime

```cpp
FClockTime SimulationTime
```

The shared time being simulated within a simulation exercise.

Category: `GRILL DIS|Structs|PDUs|StartResume`

[Back to Top](#start-resume-pdu)

---

### FStartResumePDU

```cpp
FStartResumePDU() : FSimulationManagementFamilyPDU()
```

Default constructor.

[Back to Top](#start-resume-pdu)

---

### ~FStartResumePDU

```cpp
virtual ~FStartResumePDU()
```

Default destructor.

[Back to Top](#start-resume-pdu)

---

### SetupFromOpenDIS

```cpp
void SetupFromOpenDIS
(
	const DIS::StartResumePdu& StartResumePDUIn
)
```

Converts an OpenDIS StartResumePdu struct to an [FStartResumePDU](#start-resume-pdu) struct.

|Parameter|Description|
|---|---|
|StartResumePDUIn|The OpenDIS StartResumePdu struct to convert.|

[Back to Top](#start-resume-pdu)

---

### ToBytes

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS StartResumePdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FStartResumePDU](#start-resume-pdu).|

[Back to Top](#start-resume-pdu)

---

### ToOpenDIS

```cpp
void ToOpenDIS
(
	DIS::StartResumePdu& StartResumePDUOut
)
```

Conversion to an array of bytes. Allows for an [FStartResumePDU](#start-resume-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|StartResumePDUOut|The OpenDIS StartResumePdu struct representation of this [FStartResumePDU](#start-resume-pdu).|

[Back to Top](#start-resume-pdu)

---
