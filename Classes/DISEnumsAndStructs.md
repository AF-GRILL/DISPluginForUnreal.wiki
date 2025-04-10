# DIS Enums and Structs

DIS Enumerations and Structs

Central location for reusable enums and structs.

[Back to Top](#dis-enums-and-structs)

---

## Includes

* [dis6/Pdu.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1Pdu.html)
* [utils/PDUBank.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1PduBank.html)
* [utils/DataStream.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1DataStream.html)
* [dis6/EntityStatePdu.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityStatePdu.html)
* [dis6/FirePdu.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1FirePdu.html)
* [dis6/DetonationPdu.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1DetonationPdu.html)
* [dis6/RemoveEntityPdu.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1RemoveEntityPdu.html)
* [dis6/EntityStateUpdatePdu.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EntityStateUpdatePdu.html)
* [dis6/StartResumePdu.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1StartResumePdu.html)
* [dis6/StopFreezePdu.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1StopFreezePdu.html)
* [dis6/BeamData.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1BeamData.html)
* [dis6/FundamentalParameterData.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1FundamentalParameterData.html)
* [dis6/TrackJamTarget.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1TrackJamTarget.html)
* [dis6/EmitterSystem.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1EmitterSystem.html)
* [dis6/ElectromagneticEmissionSystemData.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1ElectromagneticEmissionSystemData.html)
* [dis6/ElectromagneticEmissionBeamData.h](https://codedocs.xyz/open-dis/open-dis-cpp/classDIS_1_1ElectromagneticEmissionBeamData.html)
* [Kismet/KismetStringLibrary.h](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Engine/Kismet/UKismetStringLibrary/)
* [CoreMinimal.h](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)

[Back to Top](#dis-enums-and-structs)

---

## Members

None

[Back to Top](#dis-enums-and-structs)

---

## Enums

|Type|Name|Description|
|---|---|---|
|uint8|[EBeamFunction](BeamFunction)|This field shall specify the function of a particular beam. This field shall be represented by an 8-bit enumeration|
|uint8|[EDeadReckoningAlgorithm](DeadReckoningAlgorithm)|Algorithm to use in computing dead reckoning|
|uint8|[EDetonationResult](DetonationResult)|The result of a detonation|
|uint8|[EDISCullingMode](DISCullingMode)|Type of entity culling to perform|
|uint8|[EEmitterSystemFunction](EmitterSystemFunction)|This field shall specify the function for a particular emitter. This field is intended to help receiving entities determine if the Electromagnetic Emission PDU is of interest to the systems simulated by that entity. This field shall be represented by an 8-bit enumeration.|
|uint8|[EEntityCapabilities](EntityCapabilities)|Describes the capabilities of an entity|
|uint8|[EEncodingClass](EncodingClass)|This field shall specify the encoding class of an encoding scheme. This field shall be represented by an 8-bit enumeration|
|uint8|[EEncodingType](EncodingType)|This field shall specify the encoding Type of an encoding scheme. This field shall be represented by an 8-bit enumeration|
|uint8|[EEntityDamage](EntityDamage)|Describes the damaged appearance of an entity|
|uint8|[EEntityStateSendingMode](EntityStateSendingMode)|Type of PDU to send for entity state updates|
|uint8|[EForceID](ForceID)|Force identifier for an entity|
|uint8|[EFrozenBehavior](FrozenBehavior)|Describes the behavior to perform when frozen|
|uint8|[EGroundClampingMode](GroundClampingMode)|Type of ground clamping to use for an entity when available|
|uint8|[EHatchState](HatchState)|Describes the state of the hatch|
|uint8|[EHighDensityTrackJam](HighDensityTrackJam)|This field shall be used to indicate whether or not the receiving simulation applications can assume that all targets, in the scan pattern which the sending emitter can track (for a phased array system) or jam (for a jamming system), are being tracked or jammed respectively. This field shall be represented by an 8-bit enumberation|
|uint8|[EPaintScheme](PaintScheme)|Describes the paint scheme|
|uint8|[EProtocolFamily](ProtocolFamily)|Describes the protocol family that a DIS PDU belongs to|
|uint8|[EProtocolVersion](ProtocolVersion)|Describes the protocol version that a DIS PDU belongs to|
|uint8|[EPDUType](PDUType)|Designator for the type of PDU|
|uint8|[EReason](Reason)|Reason for the Stop/Freeze PDU|
|uint8|[EStateUpdateIndicator](StateUpdateIndicator)|This field shall be used to indicate if the data in the PDU represents a state update or just data that has changed since issuance of the last Emitter PDU. This field shall be represented by an 8-bit enumeration|
|uint8|[ETimestampFormat](TimestampFormat)|The format a timestamp field is recorded in.|
|uint8|[ETrailingEffects](TrailingEffects)|Describes the any trailing effects|
|uint8|[ETDLType](TDLType)|This field shall specify the TDL Type as a 16-bit enumeration field when the encoding class is the raw binary, audio, application - specific, or database index representation of a TDL Message.|
|uint8|[EVariableParameterRecordType](VariableParameterRecordType)|Describes the identification of a Parameter Type Record of an articulation parameter|

[Back to Top](#dis-enums-and-structs)

---

## Structs

|Name|Description|
|---|---|
|[FArticulationParameters](ArticulationParameters)||
|[FBeamData](BeamData)||
|[FBurstDescriptor](BurstDescriptor)||
|[FClockTime](ClockTime)||
|[FDeadReckoningParameters](DeadReckoningParameters)||
|[FEastNorthUp](EastNorthUp)||
|[FElectromagneticEmissionBeamData](ElectromagneticEmissionBeamData)||
|[FElectromagneticEmissionSystemData](ElectromagneticEmissionSystemData)||
|[FEmitterSystem](EmitterSystem)||
|[FEnchodingScheme](EncodingScheme)||
|[FEntityAppearance](EntityAppearance)||
|[FEntityID](EntityID)||
|[FEntityType](EntityType)||
|[FEventID](EventID)||
|[FFundamentalParameterData](FundamentalParameterData)||
|[FHeadingPitchRoll](HeadingPitchRoll)||
|[FNorthEastDown](NorthEastDown)||
|[FPsiThetaPhi](PsiThetaPhi)||
|[FTimestamp](Timestamp)||
|[FTrackJamTarget](TrackJamTarget)||

[Back to Top](#dis-enums-and-structs)

---
