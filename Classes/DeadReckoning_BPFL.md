# Dead Reckoning BPFL

Dead Reckoning Blueprint Function Library. Houses functions for performing dead reckoning.

```cpp
class UDeadReckoning_BPFL
  : public UBlueprintFunctionLibrary
```

## Includes

* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* [Kismet/BlueprintFunctionLibrary](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Kismet/UBlueprintFunctionLibrary/)
* [DISEnumsAndStructs](./DISEnumsAndStructs)
* [PDUMasterInclude](./PDUMasterInclude)
* [DIS_BPFL](./DIS_BPFL)
* [glm/gtx/quaternion](https://glm.g-truc.net/0.9.0/api/a00184.html)

[Back to Top](#dead-reckoning-bpfl)

---

## Members

|Access||Type|Name|Description|
|---|---|---:|---|---|
|Private|Static Const|double|[MIN_ROTATION_RATE](#min-rotation-rate)||

[Back to Top](#dead-reckoning-bpfl)

---

## Functions

|Access||Return|Name|Description|
|---|---|---:|---|---|
|Private|Static|[FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/)|[CalculateDeadReckonedEulerAnglesFromQuaternion](#calculatedeadreckonedeuleranglesfromquaternion)([glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) AngularVelocityVector, [FQuat](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FQuat/__ctor/) EntityRotationQuaternion, float DeltaTime)|Calculates the Psi, Theta, Phi orientation for the entity from the given orientation quaternion. Utilized as a final step in converting quaternion OtherParameters to an orientation|
|Private|Static|void|[CalculateDeadReckonedOrientation](#calculatedeadreckonedorientation)(double PsiRadians, double ThetaRadians, double PhiRadians, [glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) AngularVelocityVector, float DeltaTime, double& OutPsiRadians, double& OutThetaRadians, double& OutPhiRadians)|Calculates the new orientation vector using the given velocity, acceleration, and time increment|
|Private|Static|[glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218)|[CalculateDeadReckonedPosition](#calculatedeadreckonedposition)([glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) PositionVector, [glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) VelocityVector, [glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) AccelerationVector, double DeltaTime)|Calculates the new position vector using the given velocity, acceleration, and time increment|
|Private|Static|void|[ConvertLocalRotatorToPsiThetaPhiRadians](#convertlocalrotatortopsithetaphiradians)([FEntityStatePDU](../Structs/EntityStatePDU) EntityPDUToDeadReckon, [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/) LocalRotatorRadians, [FPsiThetaPhi](../Structs/PsiThetaPhi)& PsiThetaPhiRadians)|Converts the given local heading, pitch, roll rotator in radians into world space psi, theta, phi rotator in radians|
|Public|Static|[glm::dmat3](https://glm.g-truc.net/0.9.0/api/a00114.html#a92c12ba0463edf4aa5d6d0e506591cf0)|[CreateDeadReckoningMatrix](#createdeadreckoningmatrix)([glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) AngularVelocityVector, double DeltaTime)|Calculates and returns the dead reckoning matrix used for calculating entity rotation|
|Public|Static|[FQuat](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FQuat/__ctor/)|[CreateDeadReckoningQuaternion](#createdeadreckoningquaternion)([glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) AngularVelocityVector, double DeltaTime)|Calculates and returns the dead reckoning quaternion used for calculating entity rotation|
|Public|Static|bool|[DeadReckoning](#deadreckoning)([FEntityStatePDU](../Structs/EntityStatePDU) EntityPDUToDeadReckon, float DeltaTime, [[FEntityStatePDU](../Structs/EntityStatePDU)& DeadReckonedEntityPDU)|Performs dead reckoning on the given Entity PDU|
|Public|Static|[TArray](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/TArrays/)\<uint8\>|[FormOtherParameters](#formotherparameters)([EDeadReckoningAlgorithm](../Enums/DeadReckoningAlgorithm) DeadReckoningAlgorithm, [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/) EntityPsiThetaPhiRadians, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) EntityECEFLocation)|Forms the Other Parameters section utilized in Dead Reckoning Parameters|
|Private|Static|[glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218)|[GetEntityBodyDeadReckonedPosition](#getentitybodydeadreckonedposition)([glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) InitialPositionVector, [glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) BodyVelocityVector, [glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) BodyLinearAccelerationVector, [glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) BodyAngularVelocityVector, [glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) EntityOrientation, double DeltaTime, bool IncludeAcceleration)|Calculates the new position vector using the given velocity, acceleration, and time increment given in body coordinates|
|Public|Static|[glm::dmat3](https://glm.g-truc.net/0.9.0/api/a00114.html#a92c12ba0463edf4aa5d6d0e506591cf0)|[GetEntityOrientationMatrix](#getentityorientationmatrix)(double PsiRadians, double ThetaRadians, double PhiRadians)|Calculates a DIS entity's orientation matrix from the provided Euler angles|
|Public|Static|[FQuat](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FQuat/__ctor/)|[GetEntityOrientationQuaternion](#getentityorientationquaternion)(double PsiRadians, double ThetaRadians, double PhiRadians)|Calculates a DIS entity's orientation quaternion from the provided Euler angles|
|Private|Static|bool|[GetLocalEulerAngles](#getlocaleulerangles)([TArray](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/TArrays/)\<uint8\> OtherDeadReckoningParameters, [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/)& LocalRotator)|Gets the local yaw, pitch, and roll from the other parameters structure. The yaw, pitch, and roll act on the entity's local North, East, Down vectors|
|Private|Static|bool|[GetLocalQuaternionAngles](#getlocalquaternionangles)([TArray](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/TArrays/)\<uint8\> OtherDeadReckoningParameters, [FQuat](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FQuat/__ctor/)& EntityOrientation)|Gets the local entity orientation as a quaternion from the dead reckoning other parameters|
|Private|Static|bool|[IsMachineLittleEndian](#ismachinelittleendian)()|Checks if the machine is in Little Endian. Returns true if Little Endian or false if Big Endian|

[Back to Top](#dead-reckoning-bpfl)

---

## Details

### MIN ROTATION RATE

```cpp
double MIN_ROTATION_RATE
```

[Back to Top](#dead-reckoning-bpfl)

---

### CalculateDeadReckonedEulerAnglesFromQuaternion

```cpp
private static FRotator CalculateDeadReckonedEulerAnglesFromQuaternion
(
    glm::dvec3 AngularVelocityVector,
    FQuat EntityRotationQuaternion,
    float DeltaTime
)
```

Calculates the Psi, Theta, Phi orientation for the entity from the given orientation quaternion. Utilized as a final step in converting quaternion OtherParameters to an orientation.

|Parameter|Description|
|---|---|
|AngularVelocityVector|The angular velocity of the entity|
|EntityRoationQuaternion|The orientation quaternion to use to calculate the Psi, Theta, Phi orientation|
|DeltaTime|The time increment for dead reckoning calculation|

|Returns|
|---|
|Psi, Theta, Phi orientation for the entity from the given orientation quaternion as [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/)|

[Back to Top](#dead-reckoning-bpfl)

---

### CalculateDeadReckonedOrientation

```cpp
private static void CalculateDeadReckonedOrientation
(
    double PsiRadians,
    double ThetaRadians,
    double PhiRadians,
    glm::dvec3 AngularVelocityVector,
    float DeltaTime,
    double& OutPsiRadians,
    double& OutThetaRadians,
    double& OutPhiRadians
)
```

Calculates the new orientation vector using the given velocity, acceleration, and time increment.

|Parameter|Description|
|---|---|
|PsiRadians|The rotation about the Z axis in radians|
|ThetaRadians|The rotation about the Y axis in radians|
|PhiRadians|The rotation about the X axis in radians|
|AngularVelocityVector|The angular velocity vector in body coordinates|
|DeltaTime|The time increment for dead reckoning calculation|
|&OutPsiRadians|The rotation about the Z axis in radians after time step DeltaTime|
|&OutThetaRadians|The rotation about the Y axis in radians after time step DeltaTime|
|&OutPhiRadians|The rotation about the X axis in radians after time step DeltaTime|

[Back to Top](#dead-reckoning-bpfl)

---

### CalculateDeadReckonedPosition

```cpp
private static glm::dvec3 CalculateDeadReckonedPosition
(
    glm::dvec3 PositionVector,
    glm::dvec3 VelocityVector,
    glm::dvec3 AccelerationVector,
    double DeltaTime
)
```

Calculates the new position vector using the given velocity, acceleration, and time increment.

|Parameter|Description|
|---|---|
|PositionVector|The initial position of the entity in world coordinates|
|VelocityVector|The initial velocity in world coordinates|
|AccelerationVector|The initial acceleration in world coordinates|
|DeltaTime|The time increment for dead reckoning calculation|

|Returns|
|---|
|Calculated entity ECEF position vector|

[Back to Top](#dead-reckoning-bpfl)

---

### ConvertLocalRotatorToPsiThetaPhiRadians

```cpp
private static void ConvertLocalRotatorToPsiThetaPhiRadians
(
    FEntityStatePDU EntityPDUToDeadReckon,
    FRotator LocalRotatorRadians,
    FPsiThetaPhi& PsiThetaPhiRadians
)
```

Converts the given local heading, pitch, roll rotator in radians into world space psi, theta, phi rotator in radians.

|Parameter|Description|
|---|---|
|EntityPDUToDeadReckon|The entity PDU being dead reckoned.|
|LocalRotatorRadians|The local heading, pitch, roll rotator in radians|
|&PsiThetaPhiRadians|The world space psi, theta, phi rotator in radians|

[Back to Top](#dead-reckoning-bpfl)

---

### CreateDeadReckoningMatrix

```cpp
public static glm::dmat3 CreateDeadReckoningMatrix
(
    glm::dvec3 AngularVelocityVector,
    double DeltaTime
)
```

Calculates and returns the dead reckoning matrix used for calculating entity rotation.

|Parameter|Description|
|---|---|
|AngularVelocityVector|The angular velocity vector in body coordinates|
|DeltaTime|The time increment for dead reckoning calculations|

|Returns|
|---|
|The dead reckoning matrix used for calculating entity rotation|

[Back to Top](#dead-reckoning-bpfl)

---

### CreateDeadReckoningQuaternion

```cpp
public static FQuat CreateDeadReckoningQuaternion
(
    glm::dvec3 AngularVelocityVector,
    double DeltaTime
)
```

Calculates and returns the dead reckoning quaternion used for calculating entity rotation.

|Parameter|Description|
|---|---|
|AngularVelocityVector|The angular velocity vector in body coordinates|
|DeltaTime|The time increment for dead reckoning calculations|

|Returns|
|---|
|The dead reckoning quaternion used for calculating entity rotation|

[Back to Top](#dead-reckoning-bpfl)

---

### DeadReckoning

```cpp
public static bool DeadReckoning
(
    FEntityStatePDU EntityPDUToDeadReckon,
    float DeltaTime,
    FEntityStatePDU& DeadReckonedEntityPDU
)
```

Performs dead reckoning on the given Entity PDU.

Category: `GRILL DIS|Dead Reckoning`

|Parameter|Description|
|---|---|
|EntityPDUToDeadReckon|The Entity State PDU to perform dead reckoning on|
|DeltaTime|The time elapsed in seconds that dead reckoning should be calculated for|
|DeadReckonedEntityPDU|The resulting dead reckoned EntityStatePDU that contains all of the dead reckoning information|

|Returns|
|---|
|True if dead reckoning algorithm is supported and dead reckoning was performed. False otherwise.|

[Back to Top](#dead-reckoning-bpfl)

---

### FormOtherParameters

```cpp
public static TArray<uint8> FormOtherParameters
(
    EDeadReckoningAlgorithm DeadReckoningAlgorithm,
    FRotator EntityPsiThetaPhiRadians,
    FVector EntityECEFLocation
)
```

Forms the Other Parameters section utilized in Dead Reckoning Parameters.

Category: `GRILL DIS|Dead Reckoning`

|Parameter|Description|
|---|---|
|DeadReckoningAlgorithm|The dead reckoning algorithm being used|
|EntityPsiThetaPhiRadians|The Psi, Theta, Phi orientation of the entity|
|EntityECEFLocation|The ECEF location of the entity|

|Returns|
|---|
|An array of 15 bytes representing the `Other Parameters` of the Dead Reckoning PDU|

[Back to Top](#dead-reckoning-bpfl)

---

### GetEntityBodyDeadReckonedPosition

```cpp
private static glm::dvec3 GetEntityBodyDeadReckonedPosition
(
    glm::dvec3 InitialPositionVector,
    glm::dvec3 BodyVelocityVector,
    glm::dvec3 BodyLinearAccelerationVector,
    glm::dvec3 BodyAngularVelocityVector,
    glm::dvec3 EntityOrientation,
    double DeltaTime,
    bool IncludeAcceleration
)
```

Calculates the new position vector using the given velocity, acceleration, and time increment given in body coordinates.

|Parameter|Description|
|---|---|
|InitialPositionVector|The initial position of the entity in body coordinates|
|BodyVelocityVector|The initial velocity in body coordinates|
|BodyLinearAccelerationVector|The initial linear acceleration in body coordinates|
|BodyAngularVelocityVector|The initial angular acceleration in body coordinates|
|EntityOrientation|The orientation of the entity (Psi\[Yaw\]/Theta\[Pitch\]/Phi\[Roll\]) in radians|
|DeltaTime|The time increment for dead reckoning calculation|
|IncludeAcceleration|Whether or not acceleration should be included in the body position calculation. Acceleration is typically not used for FPB and RPB dead reckoning formulas.|

|Returns|
|---|
|The new position vector using the given velocity, acceleration, and time increment given in body coordinates|

[Back to Top](#dead-reckoning-bpfl)

---

### GetEntityOrientationMatrix

```cpp
public static glm::dmat3 GetEntityOrientationMatrix
(
    double PsiRadians,
    double ThetaRadians,
    double PhiRadians
)
```

Calculates a DIS entity's orientation matrix from the provided Euler angles.

|Parameter|Description|
|---|---|
|PsiRadians|The rotation about the Z axis in radians|
|ThetaRadians|The rotation about the Y axis in radians|
|PhiRadians|The rotation about the X axis in radians|

|Returns|
|---|
|Orientation matrix from the provided Euler angles of a DIS entity|

[Back to Top](#dead-reckoning-bpfl)

---

### GetEntityOrientationQuaternion

```cpp
public static FQuat GetEntityOrientationQuaternion
(
    double PsiRadians,
    double ThetaRadians,
    double PhiRadians
)
```

Calculates a DIS entity's orientation quaternion from the provided Euler angles.

|Parameter|Description|
|---|---|
|PsiRadians|The rotation about the Z axis in radians|
|ThetaRadians|The rotation about the Y axis in radians|
|PhiRadians|The rotation about the X axis in radians|

|Returns|
|---|
|A DIS entity's orientation quaternion from the provided Euler angles|

[Back to Top](#dead-reckoning-bpfl)

---

### GetLocalEulerAngles

```cpp
private static bool GetLocalEulerAngles
(
    TArray<uint8> OtherDeadReckoningParameters,
    FRotator& LocalRotator
)
```

Gets the local yaw, pitch, and roll from the other parameters structure. The yaw, pitch, and roll act on the entity's local North, East, Down vectors.

|Parameter|Description|
|---|---|
|OtherDeadReckoningParameters|The 120 bits sent as part of the dead reckoning parameters marked as other parameters sent as an array of bytes|
|LocalRotator|The local yaw, pitch, and roll of the entity in radians. Yaw is the heading from true north, positive to the right. Pitch is the elevation angle above or below the local horizon, positive up. Roll is the bank angle from the local horizontal, positive tile to the right|

|Returns|
|---|
|False if `OtherDeadReckoningParameters` has a length less than 15 or the Dead Reckoning Parameter Type (`OtherDeadReckoningParameters[0]`) is not set to 1. True otherwise.|

[Back to Top](#dead-reckoning-bpfl)

---

### GetLocalQuaternionAngles

```cpp
private static bool GetLocalQuaternionAngles
(
    TArray<uint8> OtherDeadReckoningParameters,
    FQuat& EntityOrientation
)
```

Gets the local entity orientation as a quaternion from the dead reckoning other parameters.

|Parameter|Description|
|---|---|
|OtherDeadReckoningParameters|The 120 bits sent as part of the dead reckoning parameters marked as other parameters sent as an array of bytes|
|EntityOrientation|The four-valued unit quaternion that represents the entity's orientation|

|Returns|
|---|
|False if `OtherDeadReckoningParameters` has a length less than 15 or the Dead Reckoning Parameter Type (`OtherDeadReckoningParameters[0]`) is not set to 2. True otherwise.|

[Back to Top](#dead-reckoning-bpfl)

---

### IsMachineLittleEndian

```cpp
private static bool IsMachineLittleEndian()
```

Checks if the machine is in Little Endian. Returns true if Little Endian or false if Big Endian.

|Returns|
|---|
|True if machine is little Endian. False if machine is big Endian.|

[Back to Top](#dead-reckoning-bpfl)

---
