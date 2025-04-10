# Encoding Class

This field shall specify the encoding class of an encoding scheme. This field shall be represented by an 8-bit enumeration

```cpp
enum class EEncodingClass : uint8
{
	EncodedAudio,
	RawBinaryData,
	Application_SpecificData,
	DatabaseIndex
};
```

---

## Values

|Name|Description|
|---:|---|
|EncodedAudio||
|RawBinaryData||
|Application_SpecificData||
|DatabaseIndex||

---
