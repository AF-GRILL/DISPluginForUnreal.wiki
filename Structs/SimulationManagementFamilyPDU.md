# Simulation Management Family PDU

Struct container for all information that is contained inside of DIS Simulation Management Family PDUs.

```cpp
struct FSimulationManagementFamilyPDU
	: public FPDU
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* UObject/NoExportTypes.h
* [\<dis6/SimulationManagementFamilyPdu.h\>](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1SimulationManagementFamilyPdu.html)
* [PDUs/GRILL_PDU.h](./PDU)

[Back to Top](#simulation-management-family-pdu)

---

## Members

|Type|Name|Description|
|---:|---|---|
|[FEntityID](./EntityID)|[OriginatingEntityID](#originatingentityid)|The site, application, and reference number of the originating simulation or entity.|
|[FEntityID](./EntityID)|[ReceivingEntityID](#receivingentityid)|The site, application, and reference number of the receiving simulation or entity. This can be used to filter packets to the correct simulations/entities.|

[Back to Top](#simulation-management-family-pdu)

---

## Constructors

|Name|Description|
|---|---|
|[FSimulationManagementFamilyPDU](#fsimulationmanagementfamilypdu)()|Default constructor|

## Destructors

|Name|Description|
|---|---|
|[~FSimulationManagementFamilyPDU](#fsimulationmanagementfamilypdu-1)()|Default destructor|

## Functions

|Return|Name|Description|
|---:|---|---|
||[SetupFromOpenDIS](#setupfromopendis)(const [DIS::SimulationManagementFamilyPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1SimulationManagementFamilyPdu.html)& SimulationManagementFamilyPDUIn)|Converts an OpenDIS SimulationManagementFamilyPdu struct to an [FSimulationManagementFamilyPDU](#simulation-management-family-pdu) struct.|
|[TArray](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Core/Containers/TArray/)\<uint8\>|[ToBytes](#tobytes)()|Conversion to an array of bytes. Allows for an [FSimulationManagementFamilyPDU](#simulation-management-family-pdu) struct to be sent out with a UDP send socket.|
||[ToOpenDIS](#toopendis)([DIS::SimulationManagementFamilyPdu](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1SimulationManagementFamilyPdu.html)& SimulationManagementFamilyPDUOut)|Conversion to OpenDIS SimulationManagementFamilyPdu struct|

[Back to Top](#simulation-management-family-pdu)

---

## Details

### OriginatingEntityID

```cpp
FEntityID OriginatingEntityID
```

The site, application, and reference number of the originating simulation or entity.

Category: `GRILL DIS|Structs|PDUs|SimManagementFamily`

[Back to Top](#simulation-management-family-pdu)

---

### ReceivingEntityID

```cpp
FEntityID ReceivingEntityID
```

The site, application, and reference number of the receiving simulation or entity. This can be used to filter packets to the correct simulations/entities.

Category: `GRILL DIS|Structs|PDUs|SimManagementFamily`

[Back to Top](#simulation-management-family-pdu)

---

### FSimulationManagementFamilyPDU

```cpp
FSimulationManagementFamilyPDU() : FPDU()
```

Default constructor.

[Back to Top](#simulation-management-family-pdu)

---

### ~FSimulationManagementFamilyPDU

```cpp
virtual ~FSimulationManagementFamilyPDU()
```

Default destructor.

[Back to Top](#simulation-management-family-pdu)

---

### SetupFromOpenDIS

```cpp
void SetupFromOpenDIS
(
	const DIS::SimulationManagementFamilyPdu& SimulationManagementFamilyPDUIn
)
```

Converts an OpenDIS SimulationManagementFamilyPdu struct to an [FSimulationManagementFamilyPDU](#simulation-management-family-pdu) struct.

|Parameter|Description|
|---|---|
|SimulationManagementFamilyPDUIn|The OpenDIS SimulationManagementFamilyPdu struct to convert.|

[Back to Top](#simulation-management-family-pdu)

---

### ToBytes

```cpp
virtual TArray<uint8> ToBytes() override
```

Conversion to OpenDIS SimulationManagementFamilyPdu struct

|Returns|
|---|
|An array of bytes containing the information from this [FSimulationManagementFamilyPDU](#simulation-management-family-pdu).|

[Back to Top](#simulation-management-family-pdu)

---

### ToOpenDIS

```cpp
void ToOpenDIS
(
	DIS::SimulationManagementFamilyPdu& SimulationManagementFamilyPDUOut
)
```

Conversion to an array of bytes. Allows for an [FSimulationManagementFamilyPDU](#simulation-management-family-pdu) struct to be sent out with a UDP send socket.

|Parameter|Description|
|---|---|
|SimulationManagementFamilyPDUOut|The OpenDIS SimulationManagementFamilyPdu struct representation of this [FSimulationManagementFamilyPDU](#simulation-management-family-pdu).|

[Back to Top](#simulation-management-family-pdu)

---
