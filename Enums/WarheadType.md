# Warhead Type

Describes the type of a warhead

```cpp
enum class EWarheadType : uint16
{
    Other,
    CargoVariableSubmunitions = 10U,
    Fuel_AirExplosive = 20U,
    GlassBeads = 30U,
    OneUm = 31U,
    FiveUm = 32U,
    TenUm = 33U,
    HighExplosiveHE = 1000U,
    HE_Plastic = 1100U,
    HE_Incendiary = 1200U,
    HE_Fragmentation = 1300U,
    HE_Antitank = 1400U,
    HE_Bomblets = 1500U,
    HE_ShapedCharge = 1600U,
    HE_ContinuousRod = 1610U,
    HE_TungstenBall = 1615U,
    HE_BlastFragmentation = 1620U,
    HE_SteerableDartswithHE = 1625U,
    HE_Darts = 1630U,
    HE_Flechettes = 1635U,
    HE_DirectedFragmentation = 1640U,
    HE_SemiArmorPiercingSAP = 1645U,
    HE_ShapedChargeFragmentation = 1650U,
    HE_SemiArmorPiercing_Fragmentation = 1655U,
    HE_HollowCharge = 1660U,
    HE_DoubleHollowCharge = 1665U,
    HE_GeneralPurpose = 1670U,
    HE_BlastPenetrator = 1675U,
    HE_RodPenetrator = 1680U,
    HE_Antipersonnel = 1685U,
    HE_ShapedCharge_Fragmentation_Incendiary = 1690U,
    HE_Penetrator_Blast_Fragmentation = 1695U,
    Smoke = 2000U,
    Illumination = 3000U,
    Practice = 4000U,
    Kinetic = 5000U,
    Mines = 6000U,
    Nuclear = 7000U,
    Nuclear_IMT = 7010U,
    Chemical_General = 8000U,
    Chemical_BlisterAgent = 8100U,
    HDMustard = 8110U,
    ThickenedHDMustard = 8115U,
    DustyHDMustard = 8120U,
    Chemical_BloodAgent = 8200U,
    ACHCN = 8210U,
    CKCNCI = 8215U,
    CGPhosgene = 8220U,
    Chemical_NerveAgent = 8300U,
    VX = 8310U,
    ThickenedVX = 8315U,
    DustyVX = 8320U,
    GATabun = 8325U,
    ThickenedGATabun = 8330U,
    DustyGATabun = 8335U,
    GBSarin = 8340U,
    ThickenedGBSarin = 8345U,
    DustyGBSarin = 8350U,
    GDSoman = 8355U,
    ThickenedGDSoman = 8360U,
    DustyGDSoman = 8365U,
    GF = 8370U,
    ThickenedGF = 8375U,
    DustyGF = 8380U,
    Biological = 9000U,
    Biological_Virus = 9100U,
    Biological_Bacteria = 9200U,
    Biological_Rickettsia = 9300U,
    Biological_GeneticallyModifiedMicroorganisms = 9400U,
    Biological_Toxin = 9500U,
};
```

---

## Values

|Name|Description|
|---:|---|
|Other||
|CargoVariableSubmunitions|Cargo (Variable Submunitions)|
|Fuel_AirExplosive|Fuel/Air Explosive|
|GlassBeads|Glass Beads|
|OneUm|1 um|
|FiveUm|5 um|
|TenUm|10 um|
|HighExplosiveHE|High Explosive (HE)|
|HE_Plastic|HE, Plastic|
|HE_Incendiary|HE, Incendiary|
|HE_Fragmentation|HE, Fragmentation|
|HE_Antitank|HE, Antitank|
|HE_Bomblets|HE, Bomblets|
|HE_ShapedCharge|HE, Shaped Charge|
|HE_ContinuousRod|HE, Continuous Rod|
|HE_TungstenBall|HE, Tungsten Ball|
|HE_BlastFragmentation|HE, Blast Fragmentation|
|HE_SteerableDartswithHE|HE, Steerable Darts with HE|
|HE_Darts|HE, Darts|
|HE_Flechettes|HE, Flechettes|
|HE_DirectedFragmentation|HE, Directed Fragmentation|
|HE_SemiArmorPiercingSAP|HE, Semi-Armor Piercing (SAP)|
|HE_ShapedChargeFragmentation|HE, Shaped Charge Fragmentation|
|HE_SemiArmorPiercing_Fragmentation|HE, Semi-Armor Piercing, Fragmentation|
|HE_HollowCharge|HE, Hollow Charge|
|HE_DoubleHollowCharge|HE, Double Hollow Charge|
|HE_GeneralPurpose|HE, General Purpose|
|HE_BlastPenetrator|HE, Blast Penetrator|
|HE_RodPenetrator|HE, Rod Penetrator|
|HE_Antipersonnel|HE, Antipersonnel|
|HE_ShapedCharge_Fragmentation_Incendiary|HE, Shaped Charge, Fragmentation, Incendiary|
|HE_Penetrator_Blast_Fragmentation|HE, Penetrator, Blast, Fragmentation|
|Smoke|Smoke|
|Illumination|Illumination|
|Practice|Practice|
|Kinetic|Kinetic|
|Mines|Mines|
|Nuclear|Nuclear|
|Nuclear_IMT|Nuclear, IMT|
|Chemical_General|Chemical, General|
|Chemical_BlisterAgent|Chemical, Blister Agent|
|HDMustard|HD (Mustard)|
|ThickenedHDMustard|Thickened HD (Mustard)|
|DustyHDMustard|Dusty HD (Mustard)|
|Chemical_BloodAgent|Chemical, Blood Agent|
|ACHCN|AC (HCN)|
|CKCNCI|CK (CNCI)|
|CGPhosgene|CG (Phosgene)|
|Chemical_NerveAgent|Chemical, Nerve Agent|
|VX|VX|
|ThickenedVX|Thickened VX|
|DustyVX|Dusty VX|
|GATabun|GA (Tabun)|
|ThickenedGATabun|Thickened GA (Tabun)|
|DustyGATabun|Dusty GA (Tabun)|
|GBSarin|GB (Sarin)|
|ThickenedGBSarin|Thickened GB (Sarin)|
|DustyGBSarin|Dusty GB (Sarin)|
|GDSoman|GD (Soman)|
|ThickenedGDSoman|Thickened GD (Soman)|
|DustyGDSoman|Dusty GD (Soman)|
|GF|GF|
|ThickenedGF|Thickened GF|
|DustyGF|Dusty GF|
|Biological|Biological|
|Biological_Virus|Biological, Virus|
|Biological_Bacteria|Biological, Bacteria|
|Biological_Rickettsia|Biological, Rickettsia|
|Biological_GeneticallyModifiedMicroorganisms|Biological, Genetically Modified Micro-organisms|
|Biological_Toxin|Biological, Toxin|

---
