# DIS BPFL

DIS Blueprint Function Library

```cpp
class UDIS_BPFL
  : public UBlueprintFunctionLibrary
```

## Includes

* [glm/gtx/quaternion](https://glm.g-truc.net/0.9.0/api/a00184.html)
* [CoreMinimal](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/)
* [DISEnumsAndStructs](./DISEnumsAndStructs)
* [PDUMasterInclude](./PDUMasterInclude)
* [Kismet/BlueprintFunctionLibrary](https://docs.unrealengine.com/5.1/en-US/API/Runtime/Engine/Kismet/UBlueprintFunctionLibrary/)
* [GeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)

[Back to Top](#dis-bpfl)

---

## Members

None

[Back to Top](#dis-bpfl)

---

## Functions

||||Name|Description|
|---|---|---:|---|---|
|Public|Static|void|[ApplyHeadingPitchRollToNorthEastDownVector](#applyheadingpitchrolltonortheastdownvector)(const [FHeadingPitchRoll](../Structs/HeadingPitchRoll) HeadingPitchRollDegrees, const [FNorthEastDown](../Structs/NorthEastDown) NorthEastDownVectors, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& OutX, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& OutY, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& OutZ)|Applies the given heading, pitch, and roll in degrees to the local East North Down vectors|
|Private|Static|void|[ApplyHeadingPitchToNorthEastDownVector](#applyheadingpitchtonortheastdownvector)(const float HeadingDegrees, const float PitchDegrees, const [FNorthEastDown](../Structs/NorthEastDown) NorthEastDownVectors, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& OutX, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& OutY, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& OutZ)|Rotates the given East, North, and Up vectors by the given Heading and Pitch|
|Private|Static|void|[ApplyRollToNorthEastDownVector](#applyrolltonortheastdownvector)(const float RollDegrees, const [FNorthEastDown](../Structs/NorthEastDown) NorthEastDownVectors, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& OutX, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& OutY, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& OutZ)|Rotates the given East, North, and Up vectors by the given Heading and Pitch|
|Public|Static|void|[CalculateEcefXYZFromLatLonHeight](#calculateecefxyzfromlatlonheight-double)(const [FLatLonHeightDouble](../Structs/LatLonHeightDouble) LatLonHeightDegreesMeters, [FEarthCenteredEarthFixedDouble](../Structs/EarthCenteredEarthFixedDouble)& OutEcef)|Converts Latitude, Longitude, and Height (LLH) to DIS X, Y, Z coordinates (ECEF) all in double (64-bit) precision|
|Public|Static|void|[CalculateEcefXYZFromLatLonHeight](#calculateecefxyzfromlatlonheight-float)(const [FLatLonHeightFloat](../Structs/LatLonHeightFloat) LatLonHeightDegreesMeters, [FEarthCenteredEarthFixedFloat](../Structs/EarthCenteredEarthFixedFloat)& OutECEF)|Converts Latitude, Longitude, and Height (LLH) to DIS X, Y, Z coordinates (ECEF) all in floating point (32-bit) precision|
|Public|Static|void|[CalculateHeadingPitchRollDegreesFromPsiThetaPhiDegreesAtLatLon](#calculateheadingpitchrolldegreesfrompsithetaphidegreesatlatlon)(const [FPsiThetaPhi](../Structs/PsiThetaPhi) PsiThetaPhiDegrees, const float LatitudeDegrees, const float LongitudeDegrees, [FHeadingPitchRoll](../Structs/HeadingPitchRoll)& HeadingPitchRollDegrees)|Calculates the Heading, Pitch, and Roll in degrees from the given DIS orientation values Psi, Theta, and Phi in degrees at the given Latitude and Longitude|
|Public|Static|void|[CalculateHeadingPitchRollDegreesFromPsiThetaPhiRadiansAtLatLon](#calculateheadingpitchrolldegreesfrompsithetaphiradiansatlatlon)(const [FPsiThetaPhi](../Structs/PsiThetaPhi) PsiThetaPhiRadians, const float LatitudeDegrees, const float LongitudeDegrees, [FHeadingPitchRoll](../Structs/HeadingPitchRoll)& HeadingPitchRollDegrees)|Calculates the Heading, Pitch, and Roll in degrees from the given DIS orientation values Psi, Theta, and Phi in radians at the given Latitude and Longitude|
|Public|Static|void|[CalculateHeadingPitchRollRadiansFromPsiThetaPhiDegreesAtLatLon](#calculateheadingpitchrollradiansfrompsithetaphidegreesatlatlon)(const [FPsiThetaPhi](../Structs/PsiThetaPhi) PsiThetaPhiDegrees, const float LatitudeDegrees, const float LongitudeDegrees, [FHeadingPitchRoll](../Structs/HeadingPitchRoll)& HeadingPitchRollRadians)|Calculates the Heading, Pitch, and Roll in radians from the given DIS orientation values Psi, Theta, and Phi in degrees at the given Latitude and Longitude|
|PUublic|Static|void|[CalculateHeadingPitchRollRadiansFromPsiThetaPhiRadiansAtLatLon](#calculateheadingpitchrollradiansfrompsithetaphiradiansatlatlon)(const [FPsiThetaPhi](../Structs/PsiThetaPhi) PsiThetaPhiRadians, const float LatitudeDegrees, const float LongitudeDegrees, [FHeadingPitchRoll](../Structs/HeadingPitchRoll)& HeadingPitchRollRadians)|Calculates the Heading, Pitch, and Roll in radians from the given DIS orientation values Psi, Theta, and Phi in radians at the given Latitude and Longitude|
|Public|Static|void|[CalculateLatLonFromNorthEastDownVectors](#calculatelatlonfromnortheastdownvectors)([FNorthEastDown](../Structs/NorthEastDown) NorthEastDownVectors, float& LatitudeDegrees, float& LongitudeDegrees)|Calculates the latitude and longitude at the given East, North, and Up vectors|
|Public|Static|void|[CalculateLatLonHeightFromEcefXYZ](#calculatelatlonheightfromecefxyz-double)(const [FEarthCenteredEarthFixedDouble](../Structs/EarthCenteredEarthFixedDouble) Ecef, [FLatLonHeightDouble](../Structs/LatLonHeightDouble)& OutLatLonHeightDegreesMeters)|Converts DIS X, Y, Z coordinates (ECEF) to Latitude, Longitude, and Height (LLH) all in double (64-bit) precision|
|Public|Static|void|[CalculateLatLonHeightFromEcefXYZ](#calculatelatlonheightfromecefxyz-float)(const [FEarthCenteredEarthFixedFloat](../Structs/EarthCenteredEarthFixedFloat) Ecef, [FLatLonHeightFloat](../Structs/LatLonHeightFloat)& OutLatLonHeightDegreesMeters)|Converts DIS X, Y, Z coordinates (ECEF) to Latitude, Longitude, and Height (LLH) all in double (32-bit) precision|
|Public|Static|void|[CalculateNorthEastDownVectorsFromLatLon](#calculatenortheastdownvectorsfromlatlon)(const float LatitudeDegrees, const float LongitudeDegrees, [FNorthEastDown](../Structs/NorthEastDown)& OutNorthEastDownVectors)|Calculates the East, North, and Up vectors at given latitude and longitude|
|Public|Static|void|[CalculatePsiThetaPhiDegreesFromHeadingPitchRollDegreesAtLatLon](#calculatepsithetaphidegreesfromheadingpitchrolldegreesatlatlon)(const [FHeadingPitchRoll](../Structs/HeadingPitchRoll) HeadingPitchRollDegrees, const float LatitudeDegrees, const float LongitudeDegrees, [FPsiThetaPhi](../Structs/PsiThetaPhi)& PsiThetaPhiDegrees)|Calculates the DIS orientation values Psi, Theta, and Phi in degrees with the given Heading, Pitch, and Roll in degrees at the given Latitude and Longitude|
|Public|Static|void|[CalculatePsiThetaPhiDegreesFromHeadingPitchRollRadiansAtLatLon](#calculatepsithetaphidegreesfromheadingpitchrollradiansatlatlon)(const [FHeadingPitchRoll](../Structs/HeadingPitchRoll) HeadingPitchRollRadians, const float LatitudeDegrees, const float LongitudeDegrees, [FPsiThetaPhi](../Structs/PsiThetaPhi)& PsiThetaPhiDegrees)|Calculates the DIS orientation values Psi, Theta, and Phi in degrees with the given Heading, Pitch, and Roll in radians at the given Latitude and Longitude|
|Public|Static|void|[CalculatePsiThetaPhiRadiansFromHeadingPitchRollDegreesAtLatLon](#calculatepsithetaphiradiansfromheadingpitchrolldegreesatlatlon)(const [FHeadingPitchRoll](../Structs/HeadingPitchRoll) HeadingPitchRollDegrees, const float LatitudeDegrees, const float LongitudeDegrees, [FPsiThetaPhi](../Structs/PsiThetaPhi)& PsiThetaPhiRadians)|Calculates the DIS orientation values Psi, Theta, and Phi in radians with the given Heading, Pitch, and Roll in degrees at the given Latitude and Longitude|
|Public|Static|void|[CalculatePsiThetaPhiRadiansFromHeadingPitchRollRadiansAtLatLon](#calculatepsithetaphiradiansfromheadingpitchrollradiansatlatlon)(const [FHeadingPitchRoll](../Structs/HeadingPitchRoll) HeadingPitchRollRadians, const float LatitudeDegrees, const float LongitudeDegrees, [FPsiThetaPhi](../Structs/PsiThetaPhi)& PsiThetaPhiRadians)|Calculates the DIS orientation values Psi, Theta, and Phi in radians with the given Heading, Pitch, and Roll in radians at the given Latitude and Longitude|
|Public|Static|[FMatrix](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FMatrix/Determinant/)|[ConvertNedAndEnu](#convertnedandenu-fmatrix)([FMatrix](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FMatrix/Determinant/) StartingVectors)|Convert between North, East, Down and East, North, Up orientation representation using double values|
|Public|Static|[glm::dmat3](https://glm.g-truc.net/0.9.0/api/a00114.html#a92c12ba0463edf4aa5d6d0e506591cf0)|[ConvertNedAndEnu](#convertnedandenu-glmdmat3)([glm::dmat3](https://glm.g-truc.net/0.9.0/api/a00114.html#a92c12ba0463edf4aa5d6d0e506591cf0) StartingVectors)|Convert between North, East, Down and East, North, Up orientation representation using double values|
|Public|Static|[FMatrix](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FMatrix/Determinant/)|[CreateNCrossXMatrix](#createncrossxmatrix-fvector)([FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) NVector)|Creates a 4x4 n^x matrix used for creating a rotation matrix|
|Public|Static|[glm::dmat3](https://glm.g-truc.net/0.9.0/api/a00114.html#a92c12ba0463edf4aa5d6d0e506591cf0)|[CreateNCrossXMatrix](#createncrossxmatrix-glmdmat3)([glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) NVector)|Creates a 3x3 n^x matrix used for creating a rotation matrix|
|Private|Static|void|[FMatrix](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FMatrix/Determinant/)[CreateRotationMatrix](#createrotationmatrix-fmatrix)([FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) AxisVector, float ThetaRadians, [FMatrix](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FMatrix/Determinant/)& OutRotationMatrix)|Creates a 4x4 rotation matrix around the given axis of rotation rotating by Theta radians|
|Private|Static|void|[glm::dmat3](https://glm.g-truc.net/0.9.0/api/a00114.html#a92c12ba0463edf4aa5d6d0e506591cf0)[CreateRotationMatrix](#createncrossxmatrix-glmdmat3)([glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) AxisVector, float ThetaRadians, [glm::dmat3](https://glm.g-truc.net/0.9.0/api/a00114.html#a92c12ba0463edf4aa5d6d0e506591cf0)& OutRotationMatrix)|Creates a 3x3 rotation matrix around the given axis of rotation rotating by Theta radians|
|Public|Static|void|[GetEastNorthUpVectorsFromNorthEastDownVectors](#geteastnorthupvectorsfromnortheastdownvectors)([FNorthEastDown](../Structs/NorthEastDown) NorthEastDownVectors, [FEastNorthUp](../Structs/EastNorthUp)& EastNorthUpVectors)|Get the East, North, and Up vectors from the North, East, and Down vector struct|
|Public|Statc|void|[GetEastNorthUpVectorsFromUnrealLocation](#geteastnorthupvectorsfromunreallocation)([FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) UnrealLocation, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FEastNorthUp](../Structs/EastNorthUp) EastNorthUpVectors)|Gets the East, North, and Up vector representation of the given Unreal location|
|Public|Static|void|[GetEcefXYZAndPsiThetaPhiDegreesFromUnreal](#getecefxyzandpsithetaphidegreesfromunreal)(const [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/) UnrealRotation, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) UnrealLocation, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FEarthCenteredEarthFixedFloat](../Structs/EarthCenteredEarthFixedFloat)& EcefXYZ, [FPsiThetaPhi](../Structs/PsiThetaPhi)& PsiThetaPhiDegrees)|Gets the ECEF location and the Psi (Yaw), Theta (Pitch), and Phi (Roll) in degrees of the given Unreal rotation at the given Unreal location|
|Public|Static|void|[GetEcefXYZAndPsiThetaPhiRadiansFromUnreal](#getecefxyzandpsithetaphiradiansfromunreal)(const [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/) UnrealRotation, const [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) UnrealLocation, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FEarthCenteredEarthFixedFloat](../Structs/EarthCenteredEarthFixedFloat)& EcefXYZ, [FPsiThetaPhi](../Structs/PsiThetaPhi)& PsiThetaPhiRadians)|Gets the ECEF location and the Psi (Yaw), Theta (Pitch), and Phi (Roll) in radians of the given Unreal rotation at the given Unreal location|
|Public|Static|void|[GetEcefXYZFromUnrealLocation](#getecefxyzfromunreallocation)(const [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) UnrealLocation, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FEarthCenteredEarthFixedFloat](../Structs/EarthCenteredEarthFixedFloat)& ECEF)|Calculate the ECEF location of the given Unreal location|
|Public|Static|void|[GetHeadingPitchRollFromUnrealRotation](#getheadingpitchrollfromunrealrotation)(const [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/) UnrealRotation, const [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) UnrealLocation, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FHeadingPitchRoll](../Structs/HeadingPitchRoll)& HeadingPitchRollDegrees)|Gets the Heading, Pitch, and Roll in degrees of the given Unreal rotation at the given Unreal location|
|Public|Static|void|[GetLatLonHeightFromUnrealLocation](#getlatlonheightfromunreallocation)(const [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) UnrealLocation, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FLatLonHeightFloat](../Structs/LatLonHeightFloat)& LatLonHeightDegreesMeters)|Calculate the latitude in degrees, longitude in degrees, and height in meters of the given Unreal location|
|Public|Static|void|[GetNorthEastDownVectorsFromEastNorthUpVectors](#getnortheastdownvectorsfromeastnorthupvectors)([FEastNorthUp](../Structs/EastNorthUp) EastNorthUpVectors, [FNorthEastDown](../Structs/NorthEastDown)& NorthEastDownVectors)|Get the North, East, and Down vectors from the East, North, and Up vector struct|
|Public|Static|void|[GetNorthEastDownVectorsFromUnrealLocation](#getnortheastdownvectorsfromunreallocation)([FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) UnrealLocation, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FNorthEastDown](../Structs/NorthEastDown)& NorthEastDownVectors)|Gets the North, East, and Down vector representation of the given Unreal location|
|Public|Static|void|[GetPsiThetaPhiDegreesFromUnrealRotation](#getpsithetaphidegreesfromunrealrotation)(const [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/) UnrealRotation, const [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) UnrealLocation, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FPsiThetaPhi](../Structs/PsiThetaPhi)& PsiThetaPhiDegrees)|Gets the Psi (Yaw), Theta (Pitch), and Phi (Roll) in degrees of the given Unreal rotation at the given Unreal location|
|Public|Static|void|[GetPsiThetaPhiRadiansFromUnrealRotation](#getpsithetaphiradiansfromunrealrotation)(const [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/) UnrealRotation, const [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) UnrealLocation, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FPsiThetaPhi](../Structs/PsiThetaPhi)& PsiThetaPhiRadians)|Gets the Psi (Yaw), Theta (Pitch), and Phi (Roll) in radians of the given Unreal rotation at the given Unreal location|
|Public|Static|void|[GetUnrealLocationAndOrientationFromEntityStatePdu](#getunreallocationandorientationfromentitystatepdu)(const [FEntityStatePDU](../Structs/EntityStatePDU) EntityStatePdu, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& UnrealLocation, [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/)& UnrealRotation)|Gets the Unreal X, Y, Z coordinates and rotation from a DIS entity state PDU. Location values returned change depending on if GeoReferencing Subsystem is set to Flat Earth or Round Earth|
|Public|Static|void|[GetUnrealLocationFromEcefXYZ](#getunreallocationfromecefxyz-double)(const [FEarthCenteredEarthFixedDouble](../Structs/EarthCenteredEarthFixedDouble) EcefXYZ, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& UnrealLocation)|Get the Unreal location from the given ECEF XYZ location|
|Public|Static|void|[GetUnrealLocationFromEcefXYZ](#getunreallocationfromecefxyz-float)(const [FEarthCenteredEarthFixedFloat](../Structs/EarthCenteredEarthFixedFloat) EcefXYZ, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& UnrealLocation)|Get the Unreal location from the given ECEF XYZ location|
|Public|Static|void|[GetUnrealLocationFromEntityStatePdu](#getunreallocationfromentitystatepdu)(const [FEntityStatePDU](../Structs/EntityStatePDU) EntityStatePdu, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& UnrealLocation)|Gets the Unreal X, Y, Z coordinates of the entity from the given ECEF values in the DIS entity state pdu. Values returned change depending on if GeoReferencing Subsystem is set to Flat Earth or Round Earth|
|Public|Static|void|[GetUnrealLocationFromLatLonHeight](#getunreallocationfromlatlonheight)(const [FLatLonHeightFloat](../Structs/LatLonHeightFloat) LatLonHeightDegreesMeters, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& UnrealLocation)|Get the Unreal location from the given latitude in degrees, longitude in degrees, and height in meters location|
|Public|Static|void|[GetUnrealRotationFromEntityStatePdu](#getunrealrotationfromentitystatepdu)(const [FEntityStatePDU](../Structs/EntityStatePDU) EntityStatePdu, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/)& UnrealRotation)|Gets Unreal rotation from a DIS entity state PDU|
|Public|Static|void|[GetUnrealRotationFromHeadingPitchRollDegreesAtLatLon](#getunrealrotationfromheadingpitchrolldegreesatlatlon)(const [FHeadingPitchRoll](../Structs/HeadingPitchRoll) HeadingPitchRollDegrees, const float LatitudeDegrees, const float LongitudeDegrees, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/)& UnrealRotation)|Get the Unreal rotation from the given Heading, Pitch, Roll rotation in degrees|
|Public|Static|void|[GetUnrealRotationFromHeadingPitchRollRadiansAtLatLon](#getunrealrotationfromheadingpitchrollradiansatlatlon)(const [FHeadingPitchRoll](../Structs/HeadingPitchRoll) HeadingPitchRollRadians, const float LatitudeDegrees, const float LongitudeDegrees, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/)& UnrealRotation)|Get the Unreal rotation from the given Heading, Pitch, Roll rotation in radians|
|Public|Static|void|[GetUnrealRotationFromPsiThetaPhiDegreesAtLatLon](#getunrealrotationfrompsithetaphidegreesatlatlon)(const [FPsiThetaPhi](../Structs/PsiThetaPhi) PsiThetaPhiDegrees, const float LatitudeDegrees, const float LongitudeDegrees, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/)& UnrealRotation)|Get the Unreal rotation from the given Psi, Theta, Phi rotation in degrees|
|Public|Static|void|[GetUnrealRotationFromPsiThetaPhiRadiansAtLatLon](#getunrealrotationfrompsithetaphiradiansatlatlon)(const [FPsiThetaPhi](../Structs/PsiThetaPhi) PsiThetaPhiRadians, const float LatitudeDegrees, const float LongitudeDegrees, [AGeoReferencingSystem](https://docs.unrealengine.com/5.1/en-US/API/Plugins/GeoReferencing/AGeoReferencingSystem/)* GeoReferencingSystem, [FRotator](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FRotator/__ctor/)& UnrealRotation)|Get the Unreal rotation from the given Psi, Theta, Phi rotation in radians|
|Public|Static|void|[RotateVectorAroundAxisByDegrees](#rotatevectoraroundaxisbydegrees-fvector)([FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) VectorToRotate, float ThetaDegrees, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) AxisVector, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& OutRotatedVector)|Rotates the vector VectorToRotate around given axis AxisVector by Theta degrees|
|Public|Static|void|[RotateVectorAroundAxisByDegrees](#rotatevectoraroundaxisbydegrees-glmdvec3)([glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) VectorToRotate, float ThetaDegrees,[glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) AxisVector, [glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218)& OutRotatedVector)|Rotates the vector VectorToRotate around given axis AxisVector by Theta degrees|
|Public|Static|void|[RotateVectorAroundAxisByRadians](#rotatevectoraroundaxisbyradians-fvector)([FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) VectorToRotate, float ThetaRadians, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/) AxisVector, [FVector](https://docs.unrealengine.com/4.27/en-US/API/Runtime/Core/Math/FVector/)& OutRotatedVector)|Rotates the vector VectorToRotate around given axis AxisVector by Theta radians|
|Access|Static|Return|[RotateVectorAroundAxisByRadians](#rotatevectoraroundaxisbyradians-glmdvec3)([glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) VectorToRotate, double ThetaRadians, [glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218) AxisVector, [glm::dvec3](https://glm.g-truc.net/0.9.0/api/a00114.html#a0f0fcb7b631cbbac4341badb01d84218)& OutRotatedVector)|Rotates the vector VectorToRotate around given axis AxisVector by Theta radians|

[Back to Top](#dis-bpfl)

---

## Details

### ApplyHeadingPitchRollToNorthEastDownVector

```cpp
public static void ApplyHeadingPitchRollToNorthEastDownVector
(
    const FHeadingPitchRoll HeadingPitchRollDegrees,
    const FNorthEastDown NorthEastDownVectors,
    FVector& OutX,
    FVector& OutY,
    FVector& OutZ
)
```

Applies the given heading, pitch, and roll in degrees to the local East North Down vectors.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|HeadingPitchRollDegrees|The degrees from North of the facing direction (heading), the degrees rotated about the local Y axis (pitch), and the degrees rotated about the local X axis (roll)|
|NorthEastDownVectors|The vectors pointing to the North, to the East, and toward the center of the Earth|
|OutX|The x axis (forward) vector with the heading and pitch applied|
|OutY|The y axis (right) vector with the heading and pitch applied|
|OutZ|The z axis (down) vector with the heading and pitch applied|

[Back to Top](#dis-bpfl)

---

### ApplyHeadingPitchToNorthEastDownVector

```cpp
private static void pplyHeadingPitchToNorthEastDownVector
(
    const float HeadingDegrees,
    const float PitchDegrees,
    const FNorthEastDown NorthEastDownVectors,
    FVector& OutX,
    FVector& OutY,
    FVector& OutZ
)
```

Rotates the given East, North, and Up vectors by the given Heading and Pitch.

|Parameter|Description|
|---|---|
|HeadingDegrees|The degrees from North of the facing direction (spin left and right)|
|PitchDegrees|The degrees rotated about the local Y axis (front tip up and down)|
|NorthEastDownVectors|The vectors pointing to the North, to the East, and toward the center of the Earth|
|OutX|The x axis (forward) vector with the heading and pitch applied|
|OutY|The y axis (right) vector with the heading and pitch applied|
|OutZ|the z axis (up) vector with the heading and pitch applied|

[Back to Top](#dis-bpfl)

---

### ApplyRollToNorthEastDownVector

```cpp
private static void ApplyRollToNorthEastDownVector
(
    const float RollDegrees,
    const FNorthEastDown NorthEastDownVectors,
    FVector& OutX,
    FVector& OutY,
    FVector& OutZ
)
```

Rotates the given East, North, and Up vectors by the given Heading and Pitch.

|Parameter|Description|
|---|---|
|RollDegrees|The degrees rotated about the local X axis (tilt left and right)|
|NorthEastDownVectors|The vectors pointing to the North, to the East, and toward the center of the Earth|
|OutX|The x axis (forward) vector with the heading and pitch applied|
|OutY|The y axis (right) vector with the heading and pitch applied|
|OutZ|the z axis (up) vector with the heading and pitch applied|

[Back to Top](#dis-bpfl)

---

### CalculateEcefXYZFromLatLonHeight (double)

```cpp
public static void CalculateEcefXYZFromLatLonHeight
(
    const FLatLonHeightDouble LatLonHeightDegreesMeters,
    FEarthCenteredEarthFixedDouble& OutEcef
)
```

Converts Latitude, Longitude, and Height (LLH) to DIS X, Y, Z coordinates (ECEF) all in double (64-bit) precision.

|Parameter|Description|
|---|---|
|LatLonHeightDegreesMeters|The latitude in degrees, longitude in degrees, and height in meters|
|OutEcef|The converted ECEF location|

[Back to Top](#dis-bpfl)

---

### CalculateEcefXYZFromLatLonHeight (float)

```cpp
public static void CalculateEcefXYZFromLatLonHeight
(
    const FLatLonHeightFloat LatLonHeightDegreesMeters,
    FEarthCenteredEarthFixedFloat& OutECEF
)
```

Converts Latitude, Longitude, and Height (LLH) to DIS X, Y, Z coordinates (ECEF) all in floating point (32-bit) precision.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|LatLonHeightDegreesMeters|The latitude in degrees, longitude in degrees, and height in meters|
|OutECEF|The converted ECEF location in double|

[Back to Top](#dis-bpfl)

---

### CalculateHeadingPitchRollDegreesFromPsiThetaPhiDegreesAtLatLon

```cpp
public static void CalculateHeadingPitchRollDegreesFromPsiThetaPhiDegreesAtLatLon
(
    const FPsiThetaPhi PsiThetaPhiDegrees,
    const float LatitudeDegrees,
    const float LongitudeDegrees,
    FHeadingPitchRoll& HeadingPitchRollDegrees
)
```

Calculates the Heading, Pitch, and Roll in degrees from the given DIS orientation values Psi, Theta, and Phi in degrees at the given Latitude and Longitude.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|PsiThetaPhiDegrees|The rotation about the Z axis in degrees (Psi),the rotation about the Y axis in degrees (Theta), the rotation about the X axis in degrees (Phi)|
|LatitudeDegrees|The target latitude given in degrees|
|LongitudeDegrees|The target longitude given in degrees|
|HeadingPitchRollDegrees|The degrees from North of the facing direction (heading), the degrees rotated about the local Y axis (pitch), and the degrees rotated about the local X axis (roll)|

[Back to Top](#dis-bpfl)

---

### CalculateHeadingPitchRollDegreesFromPsiThetaPhiRadiansAtLatLon

```cpp
public static void CalculateHeadingPitchRollDegreesFromPsiThetaPhiRadiansAtLatLon
(
    const FPsiThetaPhi PsiThetaPhiRadians,
    const float LatitudeDegrees,
    const float LongitudeDegrees,
    FHeadingPitchRoll& HeadingPitchRollDegrees
)
```

Calculates the Heading, Pitch, and Roll in degrees from the given DIS orientation values Psi, Theta, and Phi in radians at the given Latitude and Longitude.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|PsiThetaPhiRadians|The rotation about the Z axis in radians (Psi),the rotation about the Y axis in radians (Theta), the rotation about the X axis in radians (Phi)|
|LatitudeDegrees|The target latitude given in degrees|
|LongitudeDegrees|The target longitude given in degrees|
|HeadingPitchRollDegrees|The degrees from North of the facing direction (heading), the degrees rotated about the local Y axis (pitch), and the degrees rotated about the local X axis (roll)|

[Back to Top](#dis-bpfl)

---

### CalculateHeadingPitchRollRadiansFromPsiThetaPhiDegreesAtLatLon

```cpp
public static void CalculateHeadingPitchRollRadiansFromPsiThetaPhiDegreesAtLatLon
(
    const FPsiThetaPhi PsiThetaPhiDegrees,
    const float LatitudeDegrees,
    const float LongitudeDegrees,
    FHeadingPitchRoll& HeadingPitchRollRadians
)
```

Calculates the Heading, Pitch, and Roll in radians from the given DIS orientation values Psi, Theta, and Phi in degrees at the given Latitude and Longitude.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|PsiThetaPhiDegrees|The rotation about the Z axis in degrees (Psi),the rotation about the Y axis in degrees (Theta), the rotation about the X axis in degrees (Phi)|
|LatitudeDegrees|The target latitude given in degrees|
|LongitudeDegrees|The target longitude given in degrees|
|HeadingPitchRollRadians|The radians from North of the facing direction (heading), the radians rotated about the local Y axis (pitch), and the radians rotated about the local X axis (roll)|

[Back to Top](#dis-bpfl)

---

### CalculateHeadingPitchRollRadiansFromPsiThetaPhiRadiansAtLatLon

```cpp
public static void CalculateHeadingPitchRollRadiansFromPsiThetaPhiRadiansAtLatLon
(
    const FPsiThetaPhi PsiThetaPhiRadians,
    const float LatitudeDegrees,
    const float LongitudeDegrees,
    FHeadingPitchRoll& HeadingPitchRollRadians
)
```

Calculates the Heading, Pitch, and Roll in radians from the given DIS orientation values Psi, Theta, and Phi in radians at the given Latitude and Longitude.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|PsiThetaPhiRadians|The rotation about the Z axis in radians (Psi),the rotation about the Y axis in radians (Theta), the rotation about the X axis in radians (Phi)|
|LatitudeDegrees|The target latitude given in degrees|
|LongitudeDegrees|The target longitude given in degrees|
|HeadingPitchRollRadians|The radians from North of the facing direction (heading), the radians rotated about the local Y axis (pitch), and the radians rotated about the local X axis (roll)|

[Back to Top](#dis-bpfl)

---

### CalculateLatLonFromNorthEastDownVectors

```cpp
public static void CalculateLatLonFromNorthEastDownVectors
(
    FNorthEastDown NorthEastDownVectors,
    float& LatitudeDegrees,
    float& LongitudeDegrees
)
```

Calculates the latitude and longitude at the given East, North, and Up vectors.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|NorthEastDownVectors|The vectors pointing to the North, to the East, and toward the center of the Earth|
|LatitudeDegrees|The target latitude given in degrees|
|LongitudeDegrees|The target longitude given in degrees|

[Back to Top](#dis-bpfl)

---

### CalculateLatLonHeightFromEcefXYZ (double)

```cpp
public static void CalculateLatLonHeightFromEcefXYZ
(
    const FEarthCenteredEarthFixedDouble Ecef,
    FLatLonHeightDouble& OutLatLonHeightDegreesMeters
)
```

Converts DIS X, Y, Z coordinates (ECEF) to Latitude, Longitude, and Height (LLH) all in double (64-bit) precision.

|Parameter|Description|
|---|---|
|Ecef|The ECEF location|
|OutLatLonHeightDegreesMeters|The converted latitude in degrees, longitude in degrees, and height in meters|

[Back to Top](#dis-bpfl)

---

### CalculateLatLonHeightFromEcefXYZ (float)

```cpp
public static void CalculateLatLonHeightFromEcefXYZ
(
    const FEarthCenteredEarthFixedFloat Ecef,
    FLatLonHeightFloat& OutLatLonHeightDegreesMeters
)
```

Converts DIS X, Y, Z coordinates (ECEF) to Latitude, Longitude, and Height (LLH) all in double (32-bit) precision.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|Ecef|The ECEF location|
|OutLatLonHeightDegreesMeters|The converted latitude in degrees, longitude in degrees, and height in meters|

[Back to Top](#dis-bpfl)

---

### CalculateNorthEastDownVectorsFromLatLon

```cpp
public static void CalculateNorthEastDownVectorsFromLatLon
(
    const float LatitudeDegrees,
    const float LongitudeDegrees,
    FNorthEastDown& OutNorthEastDownVectors
)
```

Calculates the East, North, and Up vectors at given latitude and longitude.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|LatitudeDegrees|The target latitude given in degrees|
|LongitudeDegrees|The target longitude given in degrees|
|OutNorthEastDownVectors|The local vectors pointing North, pointing East, and toward the center of the Earth at the given latitude and longitude|

[Back to Top](#dis-bpfl)

---

### CalculatePsiThetaPhiDegreesFromHeadingPitchRollDegreesAtLatLon

```cpp
public static void CalculatePsiThetaPhiDegreesFromHeadingPitchRollDegreesAtLatLon
(
    const FHeadingPitchRoll HeadingPitchRollDegrees,
    const float LatitudeDegrees,
    const float LongitudeDegrees,
    FPsiThetaPhi& PsiThetaPhiDegrees
)
```

Calculates the DIS orientation values Psi, Theta, and Phi in degrees with the given Heading, Pitch, and Roll in degrees at the given Latitude and Longitude.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|HeadingPitchRollDegrees|The degrees from North of the facing direction (heading), the degrees rotated about the local Y axis (pitch), and the degrees rotated about the local X axis (roll)|
|LatitudeDegrees|The target latitude given in degrees|
|LongitudeDegrees|The target longitude given in degrees|
|PsiThetaPhiDegrees|The rotation about the Z axis in degrees (Psi),the rotation about the Y axis in degrees (Theta), the rotation about the X axis in degrees (Phi)|

[Back to Top](#dis-bpfl)

---

### CalculatePsiThetaPhiDegreesFromHeadingPitchRollRadiansAtLatLon

```cpp
public static void CalculatePsiThetaPhiDegreesFromHeadingPitchRollRadiansAtLatLon
(
    const FHeadingPitchRoll HeadingPitchRollRadians,
    const float LatitudeDegrees,
    const float LongitudeDegrees,
    FPsiThetaPhi& PsiThetaPhiDegrees
)
```

Calculates the DIS orientation values Psi, Theta, and Phi in degrees with the given Heading, Pitch, and Roll in radians at the given Latitude and Longitude.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|HeadingPitchRollRadians|The radians from North of the facing direction (heading), the radians rotated about the local Y axis (pitch), and the radians rotated about the local X axis (roll)|
|LatitudeDegrees|The target latitude given in degrees|
|LongitudeDegrees|The target longitude given in degrees|
|PsiThetaPhiDegrees|The rotation about the Z axis in degrees (Psi),the rotation about the Y axis in degrees (Theta), the rotation about the X axis in degrees (Phi)|

[Back to Top](#dis-bpfl)

---

### CalculatePsiThetaPhiRadiansFromHeadingPitchRollDegreesAtLatLon

```cpp
public static void CalculatePsiThetaPhiRadiansFromHeadingPitchRollDegreesAtLatLon
(
    const FHeadingPitchRoll HeadingPitchRollDegrees,
    const float LatitudeDegrees,
    const float LongitudeDegrees,
    FPsiThetaPhi& PsiThetaPhiRadians
)
```

Calculates the DIS orientation values Psi, Theta, and Phi in radians with the given Heading, Pitch, and Roll in degrees at the given Latitude and Longitude.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|HeadingPitchRollDegrees|The degrees from North of the facing direction (heading), the degrees rotated about the local Y axis (pitch), and the degrees rotated about the local X axis (roll)|
|LatitudeDegrees|The target latitude given in degrees|
|LongitudeDegrees|The target longitude given in degrees|
|PsiThetaPhiRadians|The rotation about the Z axis in radians (Psi),the rotation about the Y axis in radians (Theta), the rotation about the X axis in radians (Phi)|

[Back to Top](#dis-bpfl)

---

### CalculatePsiThetaPhiRadiansFromHeadingPitchRollRadiansAtLatLon

```cpp
public static void CalculatePsiThetaPhiRadiansFromHeadingPitchRollRadiansAtLatLon
(
    const FHeadingPitchRoll HeadingPitchRollRadians,
    const float LatitudeDegrees,
    const float LongitudeDegrees,
    FPsiThetaPhi& PsiThetaPhiRadians
)
```

Calculates the DIS orientation values Psi, Theta, and Phi in radians with the given Heading, Pitch, and Roll in radians at the given Latitude and Longitude.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|HeadingPitchRollRadians|The radians from North of the facing direction (heading), the radians rotated about the local Y axis (pitch), and the radians rotated about the local X axis (roll)|
|LatitudeDegrees|The target latitude given in degrees|
|LongitudeDegrees|The target longitude given in degrees|
|PsiThetaPhiRadians|The rotation about the Z axis in radians (Psi),the rotation about the Y axis in radians (Theta), the rotation about the X axis in radians (Phi)|

[Back to Top](#dis-bpfl)

---

### ConvertNedAndEnu (FMatrix)

```cpp
public static FMatrix ConvertNedAndEnu
(
    FMatrix StartingVectors
)
```

Convert between North, East, Down and East, North, Up orientation representation using double values.

|Parameter|Description|
|---|---|
|StartingVectors|The matrix representation of the starting vectors (each vector is a column and the final vector is 0)|

|Returns|
|---|
|The resulting conversion of swapping the first two vectors and negating the third|

[Back to Top](#dis-bpfl)

---

### ConvertNedAndEnu (glm::dmat3)

```cpp
public static glm::dmat3 ConvertNedAndEnu
(
    glm::dmat3 StartingVectors
)
```

Convert between North, East, Down and East, North, Up orientation representation using double values.

|Parameter|Description|
|---|---|
|StartingVectors|The matrix representation of the starting vectors (each vector is a column)|

|Returns|
|---|
|The resulting conversion of swapping the first two vectors and negating the last|

[Back to Top](#dis-bpfl)

---

### CreateNCrossXMatrix (FVector)

```cpp
public static FMatrix CreatNCrossXMatrix
(
    FVector NVector
)
```

Creates a 4x4 n^x matrix used for creating a rotation matrix.

|Parameter|Description|
|---|---|
|NVector|A 3x1 vector representing the axis of rotation|

|Returns|
|---|
|A 4x4 n^x matrix used for creating a rotation matrix|

[Back to Top](#dis-bpfl)

---

### CreateNCrossXMatrix (glm::dmat3)

```cpp
public static glm::dmat3 CreateNCrossXMatrix
(
    glm::dvec3 NVector
)
```

Creates a 3x3 n^x matrix used for creating a rotation matrix

|Parameter|Description|
|---|---|
|NVector|A 3x1 vector representing the axis of rotation|

|Returns|
|---|
|A 3x3 n^x matrix used for creating a rotation matrix|

[Back to Top](#dis-bpfl)

---

### CreateRotationMatrix (FMatrix)

```cpp
private static void CreateRotationMatrix
(
    FVector AxisVector,
    float ThetaRadians,
    FMatrix& OutRotationMatrix
)
```

Creates a 4x4 rotation matrix around the given axis of rotation rotating by Theta radians.

|Parameter|Description|
|---|---|
|AxisVector|A 3x1 vector representing the axis of rotation|
|ThetaRadians|The amount to rotate given in radians|
|OutRotationMatrix|The resultant rotation matrix to rotate Theta radians around axis AxisVector|

[Back to Top](#dis-bpfl)

---

### CreateRotationMatrix (glm::dmat3)

```cpp
private static void CreateRotationMatrix
(
    glm::dvec3 AxisVector,
    float ThetaRadians,
    glm::dmat3& OutRotationMatrix
)
```

Creates a 3x3 rotation matrix around the given axis of rotation rotating by Theta radians.

|Parameter|Description|
|---|---|
|AxisVector|A 3x1 vector representing the axis of rotation|
|ThetaRadians|The amount to rotate given in radians|
|OutRotationMatrix|The resultant rotation matrix to rotate Theta radians around axis AxisVector|

[Back to Top](#dis-bpfl)

---

### GetEastNorthUpVectorsFromNorthEastDownVectors

```cpp
public static void GetEastNorthUpVectorsFromNorthEastDownVectors
(
    FNorthEastDown NorthEastDownVectors,
    FEastNorthUp& EastNorthUpVectors
)
```

Get the East, North, and Up vectors from the North, East, and Down vector struct.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|NorthEastDownVectors|The North, East, and Down vectors representing the current orientation|
|EastNorthUpVectors|The resulting East, North, and Up vectors representing the current orientation|

[Back to Top](#dis-bpfl)

---

### GetEastNorthUpVectorsFromUnrealLocation

```cpp
public static void GetEastNorthUpVectorsFromUnrealLocation
(
    FVector UnrealLocation,
    AGeoReferencingSystem* GeoReferencingSystem,
    FEastNorthUp& EastNorthUpVectors
)
```

Gets the East, North, and Up vector representation of the given Unreal location.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|UnrealLocation|The location in Unreal units|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|EastNorthUpVectors|The East, North, and Up vectors for the given Unreal location|

[Back to Top](#dis-bpfl)

---

### GetEcefXYZAndPsiThetaPhiDegreesFromUnreal

```cpp
public static void GetEcefXYZAndPsiThetaPhiDegreesFromUnreal
(
    const FRotator UnrealRotation,
    const FVector UnrealLocation,
    AGeoReferencingSystem* GeoReferencingSystem,
    FEarthCenteredEarthFixedFloat& EcefXYZ,
    FPsiThetaPhi& PsiThetaPhiDegrees
)
```

Gets the ECEF location and the Psi (Yaw), Theta (Pitch), and Phi (Roll) in degrees of the given Unreal rotation at the given Unreal location.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|UnrealRotation|The Unreal rotation in world space|
|UnrealLocation|The Unreal location in world space|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|EcefXYZ|The ECEF location of the given Unreal location|
|PsiThetaPhiDegrees|The Psi (Yaw), Theta (Pitch), and Phi (Roll) in degrees|

[Back to Top](#dis-bpfl)

---

### GetEcefXYZAndPsiThetaPhiRadiansFromUnreal

```cpp
public static void GetEcefXYZAndPsiThetaPhiRadiansFromUnreal
(
    const FRotator UnrealRotation,
    const FVector UnrealLocation,
    AGeoReferencingSystem* GeoReferencingSystem,
    FEarthCenteredEarthFixedFloat& EcefXYZ,
    FPsiThetaPhi& PsiThetaPhiRadians
)
```

Gets the ECEF location and the Psi (Yaw), Theta (Pitch), and Phi (Roll) in radians of the given Unreal rotation at the given Unreal location

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|UnrealRotation|The Unreal rotation in world space|
|UnrealLocation|The Unreal location in world space|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|EcefXYZ|The ECEF location of the given Unreal location|
|PsiThetaPhiRadians|The Psi (Yaw), Theta (Pitch), and Phi (Roll) in radians|

[Back to Top](#dis-bpfl)

---

### GetEcefXYZFromUnrealLocation

```cpp
static void GetEcefXYZFromUnrealLocation
(
    const FVector UnrealLocation,
    AGeoReferencingSystem* GeoReferencingSystem,
    FEarthCenteredEarthFixedFloat& ECEF
) 
```

Calculate the ECEF location of the given Unreal location.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|UnrealLocation|The Unreal location to convert to ECEF|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|ECEF|The ECEF location of the given Unreal location|

[Back to Top](#dis-bpfl)

---

### GetHeadingPitchRollFromUnrealRotation

```cpp
public static void GetHeadingPitchRollFromUnrealRotation
(
    const FRotator UnrealRotation,
    const FVector UnrealLocation,
    AGeoReferencingSystem* GeoReferencingSystem,
    FHeadingPitchRoll& HeadingPitchRollDegrees
)
```

Gets the Heading, Pitch, and Roll in degrees of the given Unreal rotation at the given Unreal location

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|UnrealRotation|The Unreal rotation in world space|
|UnrealLocation|The Unreal location in world space|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|HeadingPitchRollDegrees|The heading from North, pitch, and roll in degrees|

[Back to Top](#dis-bpfl)

---

### GetLatLonHeightFromUnrealLocation

```cpp
public static void GetLatLonHeightFromUnrealLocation
(
    const FVector UnrealLocation,
    AGeoReferencingSystem* GeoReferencingSystem,
    FLatLonHeightFloat& LatLonHeightDegreesMeters
)
```

Calculate the latitude in degrees, longitude in degrees, and height in meters of the given Unreal location.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|UnrealLocation|The Unreal location to convert to latitude, longitude, height|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|LatLonHeightDegreesMeters|The latitude in degrees, longitude in degrees, and height in meters of the given Unreal location|

[Back to Top](#dis-bpfl)

---

### GetNorthEastDownVectorsFromEastNorthUpVectors

```cpp
public static void GetNorthEastDownVectorsFromEastNorthUpVectors
(
    FEastNorthUp EastNorthUpVectors,
    FNorthEastDown& NorthEastDownVectors
)
```

Get the North, East, and Down vectors from the East, North, and Up vector struct.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|EastNorthUpVectors|The East, North, and Up vectors representing the current orientation|
|NorthEastDownVectors|The resulting North, East, and Down vectors representing the current orientation|

[Back to Top](#dis-bpfl)

---

### GetNorthEastDownVectorsFromUnrealLocation

```cpp
public static void GetNorthEastDownVectorsFromUnrealLocation
(
    FVector UnrealLocation,
    AGeoReferencingSystem* GeoReferencingSystem,
    FNorthEastDown& NorthEastDownVectors
)
```

Gets the North, East, and Down vector representation of the given Unreal location.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|UnrealLocation|The location in Unreal units|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|NorthEastDownVectors|The North, East, and Down vectors for the given Unreal location|

[Back to Top](#dis-bpfl)

---

### GetPsiThetaPhiDegreesFromUnrealRotation

```cpp
public static void GetPsiThetaPhiDegreesFromUnrealRotation
(
    const FRotator UnrealRotation, const FVector UnrealLocation, AGeoReferencingSystem* GeoReferencingSystem, FPsiThetaPhi& PsiThetaPhiDegrees
)
```

Gets the Psi (Yaw), Theta (Pitch), and Phi (Roll) in degrees of the given Unreal rotation at the given Unreal location

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|UnrealRotation|The Unreal rotation in world space|
|UnrealLocation|The Unreal location in world space|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|PsiThetaPhiDegrees|The Psi (Yaw), Theta (Pitch), and Phi (Roll) in degrees|

[Back to Top](#dis-bpfl)

---

### GetPsiThetaPhiRadiansFromUnrealRotation

```cpp
public static void GetPsiThetaPhiRadiansFromUnrealRotation
(
    const FRotator UnrealRotation,
    const FVector UnrealLocation,
    AGeoReferencingSystem* GeoReferencingSystem,
    FPsiThetaPhi& PsiThetaPhiRadians
)
```

Gets the Psi (Yaw), Theta (Pitch), and Phi (Roll) in radians of the given Unreal rotation at the given Unreal location.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|UnrealRotation|The Unreal rotation in world space|
|UnrealLocation|The Unreal location in world space|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|PsiThetaPhiDegrees|The Psi (Yaw), Theta (Pitch), and Phi (Roll) in radians|

[Back to Top](#dis-bpfl)

---

### GetUnrealLocationAndOrientationFromEntityStatePdu

```cpp
public static void GetUnrealLocationAndOrientationFromEntityStatePdu
(
    const FEntityStatePDU EntityStatePdu,
    AGeoReferencingSystem* GeoReferencingSystem,
    FVector& UnrealLocation,
    FRotator& UnrealRotation
)
```

Gets the Unreal X, Y, Z coordinates and rotation from a DIS entity state PDU. Location values returned change depending on if GeoReferencing Subsystem is set to Flat Earth or Round Earth.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|EntityStatePdu|The DIS PDU struct indicating the current state of the DIS entity|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|UnrealLocation|The location of the entity in Unreal|
|UnrealRotation|The rotation of the entity in Unreal|

[Back to Top](#dis-bpfl)

---

### GetUnrealLocationFromEcefXYZ (double)

```cpp
public static void GetUnrealLocationFromEcefXYZ
(
    const FEarthCenteredEarthFixedDouble EcefXYZ,
    AGeoReferencingSystem* GeoReferencingSystem,
    FVector& UnrealLocation
)
```

Get the Unreal location from the given ECEF XYZ location.

|Parameter|Description|
|---|---|
|EcefXYZ|The ECEF XYZ location to get the Unreal location from|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|UnrealLocation|The Unreal location of the given ECEF XYZ location|

[Back to Top](#dis-bpfl)

---

### GetUnrealLocationFromEcefXYZ (float)

```cpp
public static void GetUnrealLocationFromEcefXYZ
(
    const FEarthCenteredEarthFixedFloat EcefXYZ,
    AGeoReferencingSystem* GeoReferencingSystem,
    FVector& UnrealLocation
)
```

Get the Unreal location from the given ECEF XYZ location.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|EcefXYZ|The ECEF XYZ location to get the Unreal location from|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|UnrealLocation|The Unreal location of the given ECEF XYZ location|

[Back to Top](#dis-bpfl)

---

### GetUnrealLocationFromEntityStatePdu

```cpp
public static void GetUnrealLocationFromEntityStatePdu
(
    const FEntityStatePDU EntityStatePdu,
    AGeoReferencingSystem* GeoReferencingSystem,
    FVector& UnrealLocation
)
```

Gets the Unreal X, Y, Z coordinates of the entity from the given ECEF values in the DIS entity state pdu. Values returned change depending on if GeoReferencing Subsystem is set to Flat Earth or Round Earth.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|EntityStatePdu|The DIS PDU struct indicating the current state of the DIS entity|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|UnrealLocation|The resulting Unreal XYZ location of the entity in Unreal units|

[Back to Top](#dis-bpfl)

---

### GetUnrealLocationFromLatLonHeight

```cpp
public static void GetUnrealLocationFromLatLonHeight
(
    const FLatLonHeightFloat LatLonHeightDegreesMeters,
    AGeoReferencingSystem* GeoReferencingSystem,
    FVector& UnrealLocation
)
```

Get the Unreal location from the given latitude in degrees, longitude in degrees, and height in meters location.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|LatLonHeightDegreesMeters|The LLH location to get the Unreal location from|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|UnrealLocation|The Unreal location of the given LLH location|

[Back to Top](#dis-bpfl)

---

### GetUnrealRotationFromEntityStatePdu

```cpp
public static void GetUnrealRotationFromEntityStatePdu
(
    const FEntityStatePDU EntityStatePdu,
    AGeoReferencingSystem* GeoReferencingSystem,
    FRotator& UnrealRotation
)
```

Gets Unreal rotation from a DIS entity state PDU.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|EntityStatePdu|The DIS PDU struct indicating the current state of the DIS entity|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|UnrealRotation|The rotation of the entity in Unreal|

[Back to Top](#dis-bpfl)

---

### GetUnrealRotationFromHeadingPitchRollDegreesAtLatLon

```cpp
public static void GetUnrealRotationFromHeadingPitchRollDegreesAtLatLon
(
    const FHeadingPitchRoll HeadingPitchRollDegrees,
    const float LatitudeDegrees,
    const float LongitudeDegrees,
    AGeoReferencingSystem* GeoReferencingSystem,
    FRotator& UnrealRotation
)
```

Get the Unreal rotation from the given Heading, Pitch, Roll rotation in degrees.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|HeadingPitchRollDegrees|The Heading, Pitch, Roll rotation in degrees to get the Unreal rotation from|
|LatitudeDegrees|The target latitude given in degrees|
|LongitudeDegrees|The target longitude given in degrees|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|UnrealRotation|The Unreal rotation of the given Heading, Pitch, Roll rotation|

[Back to Top](#dis-bpfl)

---

### GetUnrealRotationFromHeadingPitchRollRadiansAtLatLon

```cpp
public static void GetUnrealRotationFromHeadingPitchRollRadiansAtLatLon
(
    const FHeadingPitchRoll HeadingPitchRollRadians,
    const float LatitudeDegrees,
    const float LongitudeDegrees,
    AGeoReferencingSystem* GeoReferencingSystem,
    FRotator& UnrealRotation
)
```

Get the Unreal rotation from the given Heading, Pitch, Roll rotation in radians.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|HeadingPitchRollRadians|The Heading, Pitch, Roll rotation in radians to get the Unreal rotation from|
|LatitudeDegrees|The target latitude given in degrees|
|LongitudeDegrees|The target longitude given in degrees|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|UnrealRotation|The Unreal rotation of the given Heading, Pitch, Roll rotation|

[Back to Top](#dis-bpfl)

---

### GetUnrealRotationFromPsiThetaPhiDegreesAtLatLon

```cpp
public static void GetUnrealRotationFromPsiThetaPhiDegreesAtLatLon
(
    const FPsiThetaPhi PsiThetaPhiDegrees,
    const float LatitudeDegrees,
    const float LongitudeDegrees,
    AGeoReferencingSystem* GeoReferencingSystem,
    FRotator& UnrealRotation
)
```

Get the Unreal rotation from the given Psi, Theta, Phi rotation in degrees.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|PsiThetaPhiDegrees|The Psi, Theta, Phi rotation in degrees to get the Unreal rotation from|
|LatitudeDegrees|The target latitude given in degrees|
|LongitudeDegrees|The target longitude given in degrees|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|UnrealRotation|The Unreal rotation of the given Psi, Theta, Phi rotation|

[Back to Top](#dis-bpfl)

---

### GetUnrealRotationFromPsiThetaPhiRadiansAtLatLon

```cpp
public static void GetUnrealRotationFromPsiThetaPhiRadiansAtLatLon
(
    const FPsiThetaPhi PsiThetaPhiRadians,
    const float LatitudeDegrees,
    const float LongitudeDegrees,
    AGeoReferencingSystem* GeoReferencingSystem,
    FRotator& UnrealRotation
)
```

Get the Unreal rotation from the given Psi, Theta, Phi rotation in radians.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|PsiThetaPhiRadians|The Psi, Theta, Phi rotation in radians to get the Unreal rotation from|
|LatitudeDegrees|The target latitude given in degrees|
|LongitudeDegrees|The target longitude given in degrees|
|GeoReferencingSystem|The GeoReferencing Subsystem reference|
|UnrealRotation|The Unreal rotation of the given Psi, Theta, Phi rotation|

[Back to Top](#dis-bpfl)

---

### RotateVectorAroundAxisByDegrees (FVector)

```cpp
public static void RotateVectorAroundAxisByDegrees
(
    FVector VectorToRotate,
    float ThetaDegrees,
    FVector AxisVector,
    FVector& OutRotatedVector
)
```

Rotates the vector VectorToRotate around given axis AxisVector by Theta degrees.

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|VectorToRotate|The target vector to rotate|
|ThetaDegrees|The desired amount to rotation in degrees|
|AxisVector|The vector indicating the axis of rotation|
|OutRotatedVector|The resultant rotated vector|

[Back to Top](#dis-bpfl)

---

### RotateVectorAroundAxisByDegrees (glm::dvec3)

```cpp
public static void RotateVectorAroundAxisByDegrees
(
    glm::dvec3 VectorToRotate,
    float ThetaDegrees,
    glm::dvec3 AxisVector,
    glm::dvec3& OutRotatedVector
)
```

Rotates the vector VectorToRotate around given axis AxisVector by Theta degrees

|Parameter|Description|
|---|---|
|VectorToRotate|The target vector to rotate|
|ThetaDegrees|The desired amount to rotation in degrees|
|AxisVector|The vector indicating the axis of rotation|
|OutRotatedVector|The resultant rotated vector|

[Back to Top](#dis-bpfl)

---

### RotateVectorAroundAxisByRadians (FVector)

```cpp
public static void RotateVectorAroundAxisByRadians
(
    FVector VectorToRotate,
    float ThetaRadians,
    FVector AxisVector,
    FVector& OutRotatedVector
)
```

Rotates the vector VectorToRotate around given axis AxisVector by Theta radians

Category: `GRILL DIS|Unit Conversions`

|Parameter|Description|
|---|---|
|VectorToRotate|The target vector to rotate|
|ThetaRadians|The desired amount to rotation in radians|
|AxisVector|The vector indicating the axis of rotation|
|OutRotatedVector|The resultant rotated vector|

[Back to Top](#dis-bpfl)

---

### RotateVectorAroundAxisByRadians (glm::dvec3)

```cpp
public static void RotateVectorAroundAxisByRadians
(
    glm::dvec3 VectorToRotate,
    double ThetaRadians,
    glm::dvec3 AxisVector,
    glm::dvec3& OutRotatedVector
)
```

Rotates the vector VectorToRotate around given axis AxisVector by Theta radians.

|Parameter|Description|
|---|---|
|VectorToRotate|The target vector to rotate|
|ThetaRadians|The desired amount to rotation in radians|
|AxisVector|The vector indicating the axis of rotation|
|OutRotatedVector|The resultant rotated vector|

[Back to Top](#dis-bpfl)

---
