# Variable Record Type

Describes the type class of an articulated part

```cpp
enum class EVariableParameterRecordType : uint32
{
	Other_Zero,
    HighFidelityHAVEQUICKRadio = 3000U,
    BlankingSectorattributerecord = 3500U,
    AngleDeceptionattributerecord = 3501U,
    FalseTargetsattributerecord = 3502U,
    DEPrecisionAimpointrecord = 4000U,
    DEAreaAimpointrecord = 4001U,
    DirectedEnergyDamageDescriptionrecord = 4500U,
    CryptoControl = 5000U,
    Mode5_STransponderLocation = 5001U,
    Mode5_STransponderLocationError = 5002U,
    SquitterAirbornePositionReport = 5003U,
    SquitterAirborneVelocityReport = 5004U,
    SquitterSurfacePositionReport = 5005U,
    SquitterIdentificationReport = 5006U,
    GICB = 5007U,
    SquitterEventDrivenReport = 5008U,
    AntennaLocation = 5009U,
    BasicInteractive = 5010U,
    InteractiveMode4Reply = 5011U,
    InteractiveMode5Reply = 5012U,
    InteractiveBasicMode5 = 5013U,
    InteractiveBasicModeS = 5014U,
    IOEffect = 5500U,
    IOCommunicationsNode = 5501U,
    Identification = 10000U,
    EntityType = 11000U,
    Concatenated = 11100U,
    Kind_New = 11110U,
    Domain_New = 11120U,
    Country_New = 11130U,
    Category_New = 11140U,
    Subcategory_New = 11150U,
    Specific_New = 11160U,
    Extra_New = 11170U,
    ForceID = 11200U,
    Description_New = 11300U,
    AlternativeEntityType = 12000U,
    Kind_AlsoNew = 12110U,
    Domain_AlsoNew = 12120U,
    Country_AlsoNew = 12130U,
    Category_AlsoNew = 12140U,
    Subcategory_AlsoNew = 12150U,
    Specific_AlsoNew = 12160U,
    Extra_AlsoNew = 12170U,
    Description_AlsoNew = 12300U,
    EntityMarking = 13000U,
    EntityMarkingCharacters = 13100U,
    CrewID = 13200U,
    TaskOrganization = 14000U,
    RegimentName = 14200U,
    BattalionName = 14300U,
    CompanyName = 14400U,
    PlatoonName = 14500U,
    SquadName = 14520U,
    TeamName = 14540U,
    BumperNumber = 14600U,
    VehicleNumber = 14700U,
    UnitNumber = 14800U,
    DISIdentity = 15000U,
    DISSiteID = 15100U,
    DISHostID = 15200U,
    DISEntityID = 15300U,
    MountIntent = 15400U,
    TetherUnthetherCommandID = 15500U,
    TeleportEntityDataRecord = 15510U,
    DISAggregateIDSetifcommunicationtoaggregate = 15600U,
    OwnershipStatus = 15800U,
    Loads = 20000U,
    CrewMembers = 21000U,
    CrewMemberID = 21100U,
    Health = 21200U,
    JobAssignment = 21300U,
    Fuel = 23000U,
    Quantity = 23100U,
    Quantity_New = 23105U,
    Ammunition = 24000U,
    OneHundredTwentymmHEAT_quantity = 24001U,
    OneHundredTwentymmSABOT_quantity = 24002U,
    Twelve_7mmM8_quantity = 24003U,
    Twelve_7mmM20_quantity = 24004U,
    Seven_62mmM62_quantity = 24005U,
    M250UKL8A1_quantity = 24006U,
    M250UKL8A3_quantity = 24007U,
    Seven_62mmM80_quantity = 24008U,
    Twelve_7mm_quantity = 24009U,
    Seven_62mm_quantity = 24010U,
    Mines_quantity = 24060U,
    Type = 24100U,
    Kind = 24110U,
    Domain = 24120U,
    Country = 24130U,
    Category = 24140U,
    Subcategory = 24150U,
    Extra = 24160U,
    Description = 24300U,
    Cargo = 25000U,
    VehicleMass = 26000U,
    SupplyQuantity = 27000U,
    Armament = 28000U,
    Status = 30000U,
    Activateentity = 30010U,
    SubscriptionState = 30100U,
    Roundtriptimedelay = 30300U,
    TADILJmessagecountlabel0 = 30400U,
    TADILJmessagecountlabel1 = 30401U,
    TADILJmessagecountlabel2 = 30402U,
    TADILJmessagecountlabel3 = 30403U,
    TADILJmessagecountlabel4 = 30404U,
    TADILJmessagecountlabel5 = 30405U,
    TADILJmessagecountlabel6 = 30406U,
    TADILJmessagecountlabel7 = 30407U,
    TADILJmessagecountlabel8 = 30408U,
    TADILJmessagecountlabel9 = 30409U,
    TADILJmessagecountlabel10 = 30410U,
    TADILJmessagecountlabel11 = 30411U,
    TADILJmessagecountlabel12 = 30412U,
    TADILJmessagecountlabel13 = 30413U,
    TADILJmessagecountlabel14 = 30414U,
    TADILJmessagecountlabel15 = 30415U,
    TADILJmessagecountlabel16 = 30416U,
    TADILJmessagecountlabel17 = 30417U,
    TADILJmessagecountlabel18 = 30418U,
    TADILJmessagecountlabel19 = 30419U,
    TADILJmessagecountlabel20 = 30420U,
    TADILJmessagecountlabel21 = 30421U,
    TADILJmessagecountlabel22 = 30422U,
    TADILJmessagecountlabel23 = 30423U,
    TADILJmessagecountlabel24 = 30424U,
    TADILJmessagecountlabel25 = 30425U,
    TADILJmessagecountlabel26 = 30426U,
    TADILJmessagecountlabel27 = 30427U,
    TADILJmessagecountlabel28 = 30428U,
    TADILJmessagecountlabel29 = 30429U,
    TADILJmessagecountlabel30 = 30430U,
    TADILJmessagecountlabel31 = 30431U,
    Position = 31000U,
    RouteWaypointtype = 31010U,
    MilGrid10 = 31100U,
    GeocentricCoordinates = 31200U,
    X_New = 31210U,
    Y_New = 31220U,
    Z_New = 31230U,
    Latitude = 31300U,
    Longitude = 31400U,
    LineofSight = 31500U,
    X_AlsoNew = 31510U,
    Y_AlsoNew = 31520U,
    Z_AlsoNew = 31530U,
    Altitude = 31600U,
    DestinationLatitude = 31700U,
    DestinationLongitude = 31800U,
    DestinationAltitude = 31900U,
    Orientation = 32000U,
    HullHeadingAngle = 32100U,
    HullPitchAngle = 32200U,
    RollAngle = 32300U,
    X_FinalNew = 32500U,
    Y_FinalNew = 32600U,
    Z_FinalNew = 32700U,
    Appearance = 33000U,
    AmbientLighting = 33100U,
    Lights = 33101U,
    PaintScheme = 33200U,
    Smoke = 33300U,
    TrailingEffects = 33400U,
    Flaming = 33500U,
    Marking = 33600U,
    MinePlowsAttached = 33710U,
    MineRollersAttached = 33720U,
    TankTurretAzimuth = 33730U,
    FailuresandMalfunctions = 34000U,
    Age = 34100U,
    Kilometers = 34110U,
    Damage = 35000U,
    Cause = 35050U,
    MobilityKill = 35100U,
    FirePowerKill = 35200U,
    PersonnelCasualties = 35300U,
    Velocity = 36000U,
    Xvelocity = 36100U,
    Yvelocity = 36200U,
    Zvelocity = 36300U,
    Speed_New = 36400U,
    Acceleration = 37000U,
    Xacceleration = 37100U,
    Yacceleration = 37200U,
    Zacceleration = 37300U,
    EngineStatus = 38100U,
    PrimaryTargetLinePTL = 39000U,
    Exercise = 40000U,
    ExerciseState = 40010U,
    Restart_Refresh = 40015U,
    AFATDSFileName = 40020U,
    TerrainDatabase = 41000U,
    Missions = 42000U,
    MissionID = 42100U,
    MissionType = 42200U,
    MissionRequestTimeStamp = 42300U,
    ExerciseDescription = 43000U,
    Name = 43100U,
    Entities = 43200U,
    Version = 43300U,
    GuiseMode = 43410U,
    SimulationApplicationActiveStatus = 43420U,
    SimulationApplicationRoleRecord = 43430U,
    SimulationApplicationState = 43440U,
    VisualOutputMode = 44000U,
    SimulationManagerRole = 44100U,
    SimulationManagerSiteID = 44110U,
    SimulationManagerApplic_ID = 44120U,
    SimulationManagerEntityID = 44130U,
    SimulationManagerActiveStatus = 44140U,
    AfterActiveReviewRole = 44200U,
    AfterActiveReviewSiteID = 44210U,
    AfterActiveApplic_ID = 44220U,
    AfterActiveReviewEntityID = 44230U,
    AfterActiveReviewActiveStatus = 44240U,
    ExerciseLoggerRole = 44300U,
    ExerciseLoggerSiteID = 44310U,
    ExerciseLoggerApplic_ID = 44320U,
    ExerciseEntityID = 44330U,
    ExerciseLoggerActiveStatus = 44340U,
    SyntheticEnvironmentManagerRole = 44400U,
    SyntheticEnvironmentManagerSiteID = 44410U,
    SyntheticEnvironmentManagerApplic_ID = 44420U,
    SyntheticEnvironmentManagerEntityID = 44430U,
    SyntheticEnvironmentManagerActiveStatus = 44440U,
    SIMNETDISTranslatorRole = 44500U,
    SIMNETDISTranslatorSiteID = 44510U,
    SIMNETDISTranslatorApplic_ID = 44520U,
    SIMNETDISTranslatorEntityID = 44530U,
    SIMNETDISTranslatorActiveStatus = 44540U,
    ApplicationRate = 45000U,
    ApplicationTime = 45005U,
    ApplicationTimestep = 45010U,
    FeedbackTime = 45020U,
    SimulationRate = 45030U,
    SimulationTime = 45040U,
    SimulationTimestep = 45050U,
    TimeInterval = 45060U,
    TimeLatency = 45070U,
    TimeScheme = 45080U,
    ExerciseElapsedTime = 46000U,
    ElapsedTime = 46010U,
    Environment = 50000U,
    Weather = 51000U,
    WeatherCondition = 51010U,
    ThermalCondition = 51100U,
    ThermalVisibility = 51110U,
    ThermalVisibility_New = 51111U,
    Time = 52000U,
    Time_New = 52001U,
    TimeofDay_Discrete = 52100U,
    TimeofDay_Continuous = 52200U,
    TimeMode = 52300U,
    TimeScene = 52305U,
    CurrentHour = 52310U,
    CurrentMinute = 52320U,
    CurrentSecond = 52330U,
    Azimuth_New = 52340U,
    MaximumElevation = 52350U,
    TimeZone = 52360U,
    TimeRate = 52370U,
    SimSecondsSinceExerciseStart = 52380U,
    TimeSunriseEnabled = 52400U,
    SunriseHour = 52410U,
    SunriseMinute = 52420U,
    SunriseSecond = 52430U,
    SunriseAzimuth = 52440U,
    TimeSunsetEnabled = 52500U,
    SunsetHour = 52510U,
    SunsetHour_New = 52511U,
    SunsetMinute = 52520U,
    SunsetSecond = 52530U,
    Date = 52600U,
    DateEuropean = 52601U,
    DateUS = 52602U,
    Month = 52610U,
    Day = 52620U,
    Year = 52630U,
    Clouds = 53000U,
    CloudLayerEnable = 53050U,
    CloudLayerSelection = 53060U,
    Visibility = 53100U,
    BaseAltitude = 53200U,
    BaseAltitude_New = 53250U,
    Ceiling = 53300U,
    Ceiling_New = 53350U,
    Characteristics = 53400U,
    ConcentrationLength = 53410U,
    Transmittance = 53420U,
    Radiance = 53430U,
    Precipitation = 54000U,
    Rain = 54100U,
    Fog = 55000U,
    Visibility_New = 55100U,
    Visibility_AlsoNew = 55101U,
    Visibility_NewAsWell = 55105U,
    Density = 55200U,
    Base = 55300U,
    ViewLayerfromabove_ = 55401U,
    TransitionRange = 55410U,
    Bottom = 55420U,
    Bottom_New = 55425U,
    Ceiling_AlsoNew = 55430U,
    Ceiling_NewAsWell = 55435U,
    HeavenlyBodies = 56000U,
    Sun = 56100U,
    SunVisible = 56105U,
    Position_New = 56110U,
    SunPositionElevation_Degrees = 56111U,
    PositionAzimuth = 56120U,
    SunPositionAzimuth_Degrees = 56121U,
    PositionElevation = 56130U,
    PositionIntensity = 56140U,
    Moon = 56200U,
    MoonVisible = 56205U,
    Position_AlsoNew = 56210U,
    PositionAzimuth_New = 56220U,
    MoonPositionAzimuth_Degrees = 56221U,
    PositionElevation_New = 56230U,
    MoonPositionElevation_Degrees = 56231U,
    PositionIntensity_New = 56240U,
    Horizon = 56310U,
    HorizonAzimuth = 56320U,
    HorizonElevation = 56330U,
    HorizonHeading = 56340U,
    HorizonIntensity = 56350U,
    Humidity = 57200U,
    Visibility_YetAnother = 57300U,
    Winds = 57400U,
    Speed = 57410U,
    WindSpeed_Knots = 57411U,
    WindDirection = 57420U,
    WindDirection_Degrees = 57421U,
    Rainsoak = 57500U,
    TideSpeed = 57610U,
    TideSpeed_Knots = 57611U,
    TideDirection = 57620U,
    TideDirection_Degrees = 57621U,
    Haze = 58000U,
    Visibility_AnotherNew = 58100U,
    Visibility_FinalNew = 58105U,
    Density_New = 58200U,
    Ceiling_AnotherNew = 58430U,
    Ceiling_FinalNew = 58435U,
    ContaminantsandObscurants = 59000U,
    Contaminant_ObscurantType = 59100U,
    Persistence = 59110U,
    ChemicalDosage = 59115U,
    ChemicalAirConcentration = 59120U,
    ChemicalGroundDeposition = 59125U,
    ChemicalMaximumGroundDeposition = 59130U,
    ChemicalDosageThreshold = 59135U,
    BiologicalDosage = 59140U,
    BiologicalAirConcentration = 59145U,
    BiologicalDosageThreshold = 59150U,
    BiologicalBinnedParticleCount = 59155U,
    RadiologicalDosage = 59160U,
    Communications = 60000U,
    ChannelType = 61100U,
    ChannelType_New = 61101U,
    ChannelIdentification = 61200U,
    AlphaIdentification = 61300U,
    RadioIdentification = 61400U,
    LandLineIdentification = 61500U,
    IntercomIdentification = 61600U,
    GroupNetworkChannelNumber = 61700U,
    RadioCommunicationsStatus = 62100U,
    StationaryRadioTransmittersDefaultTime = 62200U,
    MovingRadioTransmittersDefaultTime = 62300U,
    StationaryRadioSignalsDefaultTime = 62400U,
    MovingRadioSignalDefaultTime = 62500U,
    RadioInitializationTransecSecurityKey = 63101U,
    RadioInitializationInternalNoiseLevel = 63102U,
    RadioInitializationSquelchThreshold = 63103U,
    RadioInitializationAntennaLocation = 63104U,
    RadioInitializationAntennaPatternType = 63105U,
    RadioInitializationAntennaPatternLength = 63106U,
    RadioInitializationBeamDefinition = 63107U,
    RadioInitializationTransmitHeartbeatTime = 63108U,
    RadioInitializationTransmitDistanceThresholdVariableRecord = 63109U,
    RadioChannelInitializationLockoutID = 63110U,
    RadioChannelInitializationHopsetID = 63111U,
    RadioChannelInitializationPresetFrequency = 63112U,
    RadioChannelInitializationFrequencySyncTime = 63113U,
    RadioChannelInitializationComsecKey = 63114U,
    RadioChannelInitializationAlpha = 63115U,
    AlgorithmParameters = 70000U,
    DeadReckoningAlgorithmDRA = 71000U,
    DRALocationThreshold = 71100U,
    DRAOrientationThreshold = 71200U,
    DRATimeThreshold = 71300U,
    SimulationManagementParameters = 72000U,
    CheckpointInterval = 72100U,
    TransmitterTimeThreshold = 72600U,
    ReceiverTimeThreshold = 72700U,
    InteroperabilityMode = 73000U,
    SIMNETDataCollection = 74000U,
    EventID = 75000U,
    SourceSiteID = 75100U,
    SourceHostID = 75200U,
    ArticulatedParts = 90000U,
    PartID = 90050U,
    Index = 90070U,
    Position_NewAsWell = 90100U,
    PositionRate = 90200U,
    Extension = 90300U,
    ExtensionRate = 90400U,
    X = 90500U,
    Xrate = 90600U,
    Y = 90700U,
    Yrate = 90800U,
    Z = 90900U,
    Zrate = 91000U,
    Azimuth = 91100U,
    AzimuthRate = 91200U,
    Elevation = 91300U,
    ElevationRate = 91400U,
    Rotation = 91500U,
    RotationRate = 91600U,
    DRAAngularXVelocity = 100001U,
    DRAAngularYVelocity = 100002U,
    DRAAngularZVelocity = 100003U,
    Appearance_TrailingEffects = 100004U,
    Appearance_Hatch = 100005U,
    Appearance_CharacterSet = 100008U,
    Capability_AmmunitionSupplier = 100010U,
    Capability_MiscellaneousSupplier = 100011U,
    Capability_RepairProvider = 100012U,
    ArticulationParameter = 100014U,
    ArticulationParameterType = 100047U,
    ArticulationParameterValue = 100048U,
    TimeofDayScene = 100058U,
    LatitudeNorthLocationofweathercell = 100061U,
    LongitudeEastLocationofweathercell = 100063U,
    TacticalDriverStatus = 100068U,
    SonarSystemStatus = 100100U,
    Upperlatitude = 100161U,
    LatitudeSouthLocationofweathercell = 100162U,
    Westernlongitude = 100163U,
    LongitudeWestlocationofweathercell = 100164U,
    Accomplishedaccept = 100160U,
    CDROMNumberDiskIDforterrain = 100165U,
    DTEDdiskID = 100166U,
    Altitude_New = 100167U,
    TacticalSystemStatus = 100169U,
    JTIDSStatus = 100170U,
    TADILJStatus = 100171U,
    DSDDStatus = 100172U,
    WeaponSystemStatus = 100200U,
    Subsystemstatus = 100205U,
    Numberofinterceptorsfired = 100206U,
    Numberofinterceptordetonations = 100207U,
    Numberofmessagebuffersdropped = 100208U,
    Satellitesensorbackgroundyear_day = 100213U,
    Satellitesensorbackgroundhour_minute = 100214U,
    ScriptNumber = 100218U,
    Entity_Track_UpdateData = 100300U,
    Local_ForceTraining = 100400U,
    Entity_TrackIdentityData = 100500U,
    EntityforTrackEvent = 100510U,
    IFFFriendFoestatus = 100520U,
    EngagementData = 100600U,
    TargetLatitude = 100610U,
    TargetLongitude = 100620U,
    AreaofInterestGroundImpactCircleCenterLatitude = 100631U,
    AreaofInterestGroundImpactCircleCenterLongitude = 100632U,
    AreaofInterestGroundImpactCircleRadius = 100633U,
    AreaofInterestType = 100634U,
    TargetAggregateID = 100640U,
    GICIdentificationNumber = 100650U,
    EstimatedTimeofFlighttoTBMImpact = 100660U,
    EstimatedInterceptTime = 100661U,
    EstimatedTimeofFlighttoNextWaypoint = 100662U,
    Entity_TrackEquipmentData = 100700U,
    Emission_EWData = 100800U,
    AppearanceData = 100900U,
    Command_OrderData = 101000U,
    EnvironmentalData = 101100U,
    SignificantEventData = 101200U,
    OperatorActionData = 101300U,
    ADAEngagementMode = 101310U,
    ADAShootingStatus = 101320U,
    ADAMode = 101321U,
    ADARadarStatus = 101330U,
    ShootCommand = 101340U,
    ADAWeaponStatus = 101350U,
    ADAFiringDisciple = 101360U,
    OrderStatus = 101370U,
    TimeSynchronization = 101400U,
    TomahawkData = 101500U,
    NumberofDetonations = 102100U,
    NumberofIntercepts = 102200U,
    OBTControlMT201 = 200201U,
    SensorDataMT202 = 200202U,
    EnvironmentalDataMT203 = 200203U,
    OwnshipDataMT204 = 200204U,
    AcousticContactDataMT205 = 200205U,
    SonobuoyDataMT207 = 200207U,
    SonobuoyContactDataMT210 = 200210U,
    HeloControlMT211 = 200211U,
    ESMControlData = 200213U,
    ESMContactDataMT214 = 200214U,
    ESMEmitterDataMT215 = 200215U,
    WeaponDefinitionDataMT217 = 200216U,
    WeaponPresetDataMT217 = 200217U,
    OBTControlMT301 = 200301U,
    SensorDataMT302 = 200302U,
    EnvironmentalDataMT303m = 200303U,
    OwnshipDataMT304 = 200304U,
    AcousticContactDataMT305 = 200305U,
    SonobuoyDataMT307 = 200307U,
    SonobuoyContactDataMT310 = 200310U,
    HeloScenario_EquipmentStatus = 200311U,
    ESMControlDataMT313 = 200313U,
    ESMContactDataMT314 = 200314U,
    ESMEmitterDataMT315 = 200315U,
    WeaponDefinitionDataMT316 = 200316U,
    WeaponPresetDataMT317 = 200317U,
    Pairing_AssociationeMT56 = 200400U,
    PointereMT57 = 200401U,
    ReportingResponsibilityeMT58 = 200402U,
    TrackNumbereMT59 = 200403U,
    IDforLink11ReportingeMT60 = 200404U,
    RemoteTrackeMT62 = 200405U,
    Link11ErrorRateeMT63 = 200406U,
    TrackQualityeMT64 = 200407U,
    GridlockeMT65 = 200408U,
    KilleMT66 = 200409U,
    TrackIDChange_ResolutioneMT68 = 200410U,
    WeaponsStatuseMT69 = 200411U,
    Link11OperatoreMT70 = 200412U,
    ForceTrainingTransmiteMT71 = 200413U,
    ForceTrainingReceiveeMT72 = 200414U,
    InterceptorAmplificationeMT75 = 200415U,
    ConsumableseMT78 = 200416U,
    Link11LocalTrackQualityeMT95 = 200417U,
    DLRPeMT19 = 200418U,
    ForceOrdereMT52 = 200419U,
    Wilco_CantcoeMT53 = 200420U,
    EMCBearingeMT54 = 200421U,
    ChangeTrackEligibilityeMT55 = 200422U,
    LandMassReferencePoint = 200423U,
    SystemReferencePoint = 200424U,
    PUAmplification = 200425U,
    Set_Drift = 200426U,
    BeginInitializationMT1 = 200427U,
    StatusandControlMT3 = 200428U,
    ScintillationChangeMT39 = 200429U,
    Link11IDControlMT61 = 200430U,
    PUGuardList = 200431U,
    WindsAloftMT14 = 200432U,
    SurfaceWindsMT15 = 200433U,
    SeaStateMT17 = 200434U,
    MagneticVariationMT37 = 200435U,
    TrackEligibilityMT29 = 200436U,
    TrainingTrackNotification = 200437U,
    TacanDataMT32 = 200501U,
    InterceptorAmplificationMT75 = 200502U,
    TacanAssignmentMT76 = 200503U,
    AutopilotStatusMT77 = 200504U,
    ConsumablesMT78 = 200505U,
    DownlinkMT79 = 200506U,
    TINReportMT80 = 200507U,
    SpecialPointControlMT81 = 200508U,
    ControlDiscretesMT82 = 200509U,
    RequestTargetDiscretesMT83 = 200510U,
    TargetDiscretesMT84 = 200511U,
    ReplyDiscretesMT85 = 200512U,
    CommandManeuversMT86 = 200513U,
    TargetDataMT87 = 200514U,
    TargetPointerMT88 = 200515U,
    InterceptDataMT89 = 200516U,
    DecrementMissileInventoryMT90 = 200517U,
    Link4AAlertMT91 = 200518U,
    StrikeControlMT92 = 200519U,
    SpeedChangeMT25 = 200521U,
    CourseChangeMT26 = 200522U,
    AltitudeChangeMT27 = 200523U,
    ACLSAN_SPN46Status = 200524U,
    ACLSAircraftReport = 200525U,
    SPS67RadarOperatorFunctions = 200600U,
    SPS55RadarOperatorFunctions = 200601U,
    SPQ9ARadarOperatorFunctions = 200602U,
    SPS49RadarOperatorFunctions = 200603U,
    MK23RadarOperatorFunctions = 200604U,
    SPS48RadarOperatorFunctions = 200605U,
    SPS40RadarOperatorFunctions = 200606U,
    MK95RadarOperatorFunctions = 200607U,
    Kill_NoKill = 200608U,
    CMTpc = 200609U,
    CMC4AirGlobalData = 200610U,
    CMC4GlobalData = 200611U,
    LINKSIM_COMMENT_PDU = 200612U,
    NSSTOwnshipControl = 200613U,
    Other = 240000U,
    MassOfTheVehicle = 240001U,
    ForceID_New = 240002U,
    EntityTypeKind = 240003U,
    EntityTypeDomain = 240004U,
    EntityTypeCountry = 240005U,
    EntityTypeCategory = 240006U,
    EntityTypeSubCategory = 240007U,
    EntityTypeSpecific = 240008U,
    EntityTypeExtra = 240009U,
    AlternativeEntityTypeKind = 240010U,
    AlternativeEntityTypeDomain = 240011U,
    AlternativeEntityTypeCountry = 240012U,
    AlternativeEntityTypeCategory = 240013U,
    AlternativeEntityTypeSubCategory = 240014U,
    AlternativeEntityTypeSpecific = 240015U,
    AlternativeEntityTypeExtra = 240016U,
    EntityLocationX = 240017U,
    EntityLocationY = 240018U,
    EntityLocationZ = 240019U,
    EntityLinearVelocityX = 240020U,
    EntityLinearVelocityY = 240021U,
    EntityLinearVelocityZ = 240022U,
    EntityOrientationPsi = 240023U,
    EntityOrientationTheta = 240024U,
    EntityOrientationPhi = 240025U,
    DeadReckoningAlgorithm = 240026U,
    DeadReckoningLinearAccelerationX = 240027U,
    DeadReckoningLinearAccelerationY = 240028U,
    DeadReckoningLinearAccelerationZ = 240029U,
    DeadReckoningAngularVelocityX = 240030U,
    DeadReckoningAngularVelocityY = 240031U,
    DeadReckoningAngularVelocityZ = 240032U,
    EntityAppearance = 240033U,
    EntityMarkingCharacterSet = 240034U,
    EntityMarking11Bytes = 240035U,
    Capability = 240036U,
    NumberArticulationParameters = 240037U,
    ArticulationParameterID = 240038U,
    ArticulationParameterType_New = 240039U,
    ArticulationParameterValue_New = 240040U,
    TypeOfStores = 240041U,
    QuantityOfStores = 240042U,
    FuelQuantity = 240043U,
    RadarSystemStatus = 240044U,
    RadioCommunicationSystemStatus = 240045U,
    DefaultTimeForRadioTransmissionForStationaryTransmitters = 240046U,
    DefaultTimeForRadioTransmissionForMovingTransmitters = 240047U,
    BodyPartDamagedRatio = 240048U,
    NameOfTheTerrainDatabaseFile = 240049U,
    NameOfLocalFile = 240050U,
    AimpointBearing = 240051U,
    AimpointElevation = 240052U,
    AimpointRange = 240053U,
    AirSpeed = 240054U,
    Altitude_AlsoNew = 240055U,
    ApplicationStatus = 240056U,
    AutoIff = 240057U,
    BeaconDelay = 240058U,
    BingoFuelSetting = 240059U,
    CloudBottom = 240060U,
    CloudTop = 240061U,
    Direction = 240062U,
    EndAction = 240063U,
    Frequency = 240064U,
    Freeze = 240065U,
    Heading = 240066U,
    Identification_New = 240067U,
    InitialPointData = 240068U,
    Latitude_New = 240069U,
    Lights_New = 240070U,
    Linear = 240071U,
    Longitude_New = 240072U,
    LowAltitude = 240073U,
    MfdFormats = 240074U,
    Nctr = 240075U,
    NumberProjectiles = 240076U,
    OperationCode = 240077U,
    Pitch = 240078U,
    Profiles = 240079U,
    Quantity_AlsoNew = 240080U,
    RadarModes = 240081U,
    RadarSearchVolume = 240082U,
    Roll = 240083U,
    Rotation_New = 240084U,
    ScaleFactorX = 240085U,
    ScaleFactorY = 240086U,
    Shields = 240087U,
    Steerpoint = 240088U,
    Spare1 = 240089U,
    Spare2 = 240090U,
    Team = 240091U,
    Text = 240092U,
    TimeOfDay = 240093U,
    TrailFlag = 240094U,
    TrailSize = 240095U,
    TypeOfProjectile = 240096U,
    TypeOfTarget = 240097U,
    TypeOfThreat = 240098U,
    UhfFrequency = 240099U,
    UtmAltitude = 240100U,
    UtmLatitude = 240101U,
    UtmLongitude = 240102U,
    VhfFrequency = 240103U,
    VisibilityRange = 240104U,
    VoidAaaHit = 240105U,
    VoidCollision = 240106U,
    VoidEarthHit = 240107U,
    VoidFriendly = 240108U,
    VoidGunHit = 240109U,
    VoidRocketHit = 240110U,
    VoidSamHit = 240111U,
    WeaponData = 240112U,
    WeaponType = 240113U,
    Weather_New = 240114U,
    WindDirection_New = 240115U,
    WindSpeed = 240116U,
    WingStation = 240117U,
    Yaw = 240118U,
    MemoryOffset = 240119U,
    MemoryData = 240120U,
    VASI = 240121U,
    Beacon = 240122U,
    Strobe = 240123U,
    Culture = 240124U,
    Approach = 240125U,
    RunwayEnd = 240126U,
    Obstruction = 240127U,
    RunwayEdge = 240128U,
    RampTaxiway = 240129U,
    LaserBombCode = 240130U,
    RackType = 240131U,
    HUD = 240132U,
    RoleFileName = 240133U,
    PilotName = 240134U,
    PilotDesignation = 240135U,
    ModelType = 240136U,
    DISType = 240137U,
    Class = 240138U,
    Channel = 240139U,
    EntityType_New = 240140U,
    AlternativeEntityType_New = 240141U,
    EntityLocation = 240142U,
    EntityLinearVelocity = 240143U,
    EntityOrientation = 240144U,
    DeadReckoning = 240145U,
    FailureSymptom = 240146U,
    MaxFuel = 240147U,
    RefuelingBoomConnect = 240148U,
    AltitudeAGL = 240149U,
    CalibratedAirspeed = 240150U,
    TACANChannel = 240151U,
    TACANBand = 240152U,
    TACANMode = 240153U,
    Munition = 500001U,
    EngineFuel = 500002U,
    StorageFuel = 500003U,
    NotUsed = 500004U,
    Expendable = 500005U,
    TotalRecordSets = 500006U,
    LaunchedMunition = 500007U,
    Association = 500008U,
    Sensor = 500009U,
    MunitionReload = 500010U,
    EngineFuelReload = 500011U,
    StorageFuelReload = 500012U,
    ExpendableReload = 500013U,
};
```

---

## Values

|Name|Description|
|---:|---|
|Other_Zero||
|HighFidelityHAVEQUICKRadio|High Fidelity HAVE QUICK Radio|
|BlankingSectorattributerecord|Blanking Sector attribute record|
|AngleDeceptionattributerecord|Angle Deception attribute record|
|FalseTargetsattributerecord|False Targets attribute record|
|DEPrecisionAimpointrecord|DE Precision Aimpoint record|
|DEAreaAimpointrecord|DE Area Aimpoint record|
|DirectedEnergyDamageDescriptionrecord|Directed Energy Damage Description record|
|CryptoControl|Crypto Control|
|Mode5_STransponderLocation|Mode 5/S Transponder Location|
|Mode5_STransponderLocationError|Mode 5/S Transponder Location Error|
|SquitterAirbornePositionReport|Squitter Airborne Position Report|
|SquitterAirborneVelocityReport|Squitter Airborne Velocity Report|
|SquitterSurfacePositionReport|Squitter Surface Position Report|
|SquitterIdentificationReport|Squitter Identification Report|
|GICB|GICB|
|SquitterEventDrivenReport|Squitter Event-Driven Report|
|AntennaLocation|Antenna Location|
|BasicInteractive|Basic Interactive|
|InteractiveMode4Reply|Interactive Mode 4 Reply|
|InteractiveMode5Reply|Interactive Mode 5 Reply|
|InteractiveBasicMode5|Interactive Basic Mode 5|
|InteractiveBasicModeS|Interactive Basic Mode S|
|IOEffect|IO Effect|
|IOCommunicationsNode|IO Communications Node|
|Identification|Identification|
|EntityType|Entity Type|
|Concatenated|Concatenated|
|Kind_New|Kind (New)|
|Domain_New|Domain (New)|
|Country_New|Country (New)|
|Category_New|Category (New)|
|Subcategory_New|Subcategory (New)|
|Specific_New|Specific (New)|
|Extra_New|Extra (New)|
|ForceID|Force ID|
|Description_New|Description (New)|
|AlternativeEntityType|Alternative Entity Type|
|Kind_AlsoNew|Kind (Also New)|
|Domain_AlsoNew|Domain (Also New)|
|Country_AlsoNew|Country (Also New)|
|Category_AlsoNew|Category (Also New)|
|Subcategory_AlsoNew|Subcategory (Also New)|
|Specific_AlsoNew|Specific (Also New)|
|Extra_AlsoNew|Extra (Also New)|
|Description_AlsoNew|Description (Also New)|
|EntityMarking|Entity Marking|
|EntityMarkingCharacters|Entity Marking Characters|
|CrewID|Crew ID|
|TaskOrganization|Task Organization|
|RegimentName|Regiment Name|
|BattalionName|Battalion Name|
|CompanyName|Company Name|
|PlatoonName|Platoon Name|
|SquadName|Squad Name|
|TeamName|Team Name|
|BumperNumber|Bumper Number|
|VehicleNumber|Vehicle Number|
|UnitNumber|Unit Number|
|DISIdentity|DIS Identity|
|DISSiteID|DIS Site ID|
|DISHostID|DIS Host ID|
|DISEntityID|DIS Entity ID|
|MountIntent|Mount Intent|
|TetherUnthetherCommandID|Tether-Unthether Command ID|
|TeleportEntityDataRecord|Teleport Entity Data Record|
|DISAggregateIDSetifcommunicationtoaggregate|DIS Aggregate ID (Set if communication to aggregate)|
|OwnershipStatus|Ownership Status|
|Loads|Loads|
|CrewMembers|Crew Members|
|CrewMemberID|Crew Member ID|
|Health|Health|
|JobAssignment|Job Assignment|
|Fuel|Fuel|
|Quantity|Quantity|
|Quantity_New|Quantity (New)|
|Ammunition|Ammunition|
|OneHundredTwentymmHEAT_quantity|120-mm HEAT, quantity|
|OneHundredTwentymmSABOT_quantity|120-mm SABOT, quantity|
|Twelve_7mmM8_quantity|12.7-mm M8, quantity|
|Twelve_7mmM20_quantity|12.7-mm M20, quantity|
|Seven_62mmM62_quantity|7.62-mm M62, quantity|
|M250UKL8A1_quantity|M250 UKL8A1, quantity|
|M250UKL8A3_quantity|M250 UKL8A3, quantity|
|Seven_62mmM80_quantity|7.62-mm M80, quantity|
|Twelve_7mm_quantity|12.7-mm, quantity|
|Seven_62mm_quantity|7.62-mm, quantity|
|Mines_quantity|Mines, quantity|
|Type|Type|
|Kind|Kind|
|Domain|Domain|
|Country|Country|
|Category|Category|
|Subcategory|Subcategory|
|Extra|Extra|
|Description|Description|
|Cargo|Cargo|
|VehicleMass|Vehicle Mass|
|SupplyQuantity|Supply Quantity|
|Armament|Armament|
|Status|Status|
|Activateentity|Activate entity|
|SubscriptionState|Subscription State|
|Roundtriptimedelay|Round trip time delay|
|TADILJmessagecountlabel0|TADIL J message count (label 0)|
|TADILJmessagecountlabel1|TADIL J message count (label 1)|
|TADILJmessagecountlabel2|TADIL J message count (label 2)|
|TADILJmessagecountlabel3|TADIL J message count (label 3)|
|TADILJmessagecountlabel4|TADIL J message count (label 4)|
|TADILJmessagecountlabel5|TADIL J message count (label 5)|
|TADILJmessagecountlabel6|TADIL J message count (label 6)|
|TADILJmessagecountlabel7|TADIL J message count (label 7)|
|TADILJmessagecountlabel8|TADIL J message count (label 8)|
|TADILJmessagecountlabel9|TADIL J message count (label 9)|
|TADILJmessagecountlabel10|TADIL J message count (label 10)|
|TADILJmessagecountlabel11|TADIL J message count (label 11)|
|TADILJmessagecountlabel12|TADIL J message count (label 12)|
|TADILJmessagecountlabel13|TADIL J message count (label 13)|
|TADILJmessagecountlabel14|TADIL J message count (label 14)|
|TADILJmessagecountlabel15|TADIL J message count (label 15)|
|TADILJmessagecountlabel16|TADIL J message count (label 16)|
|TADILJmessagecountlabel17|TADIL J message count (label 17)|
|TADILJmessagecountlabel18|TADIL J message count (label 18)|
|TADILJmessagecountlabel19|TADIL J message count (label 19)|
|TADILJmessagecountlabel20|TADIL J message count (label 20)|
|TADILJmessagecountlabel21|TADIL J message count (label 21)|
|TADILJmessagecountlabel22|TADIL J message count (label 22)|
|TADILJmessagecountlabel23|TADIL J message count (label 23)|
|TADILJmessagecountlabel24|TADIL J message count (label 24)|
|TADILJmessagecountlabel25|TADIL J message count (label 25)|
|TADILJmessagecountlabel26|TADIL J message count (label 26)|
|TADILJmessagecountlabel27|TADIL J message count (label 27)|
|TADILJmessagecountlabel28|TADIL J message count (label 28)|
|TADILJmessagecountlabel29|TADIL J message count (label 29)|
|TADILJmessagecountlabel30|TADIL J message count (label 30)|
|TADILJmessagecountlabel31|TADIL J message count (label 31)|
|Position|Position|
|RouteWaypointtype|Route (Waypoint) type|
|MilGrid10|MilGrid10|
|GeocentricCoordinates|Geocentric Coordinates|
|X_New|X (New)|
|Y_New|Y (New)|
|Z_New|Z (New)|
|Latitude|Latitude|
|Longitude|Longitude|
|LineofSight|Line of Sight|
|X_AlsoNew|X (Also New)|
|Y_AlsoNew|Y (Also New)|
|Z_AlsoNew|Z (Also New)|
|Altitude|Altitude|
|DestinationLatitude|Destination Latitude|
|DestinationLongitude|Destination Longitude|
|DestinationAltitude|Destination Altitude|
|Orientation|Orientation|
|HullHeadingAngle|Hull Heading Angle|
|HullPitchAngle|Hull Pitch Angle|
|RollAngle|Roll Angle|
|X_FinalNew|X (Final New)|
|Y_FinalNew|Y (Final New)|
|Z_FinalNew|Z (Final New)|
|Appearance|Appearance|
|AmbientLighting|Ambient Lighting|
|Lights|Lights|
|PaintScheme|Paint Scheme|
|Smoke|Smoke|
|TrailingEffects|Trailing Effects|
|Flaming|Flaming|
|Marking|Marking|
|MinePlowsAttached|Mine Plows Attached|
|MineRollersAttached|Mine Rollers Attached|
|TankTurretAzimuth|Tank Turret Azimuth|
|FailuresandMalfunctions|Failures and Malfunctions|
|Age|Age|
|Kilometers|Kilometers|
|Damage|Damage|
|Cause|Cause|
|MobilityKill|Mobility Kill|
|FirePowerKill|Fire-Power Kill|
|PersonnelCasualties|Personnel Casualties|
|Velocity|Velocity|
|Xvelocity|X-velocity|
|Yvelocity|Y-velocity|
|Zvelocity|Z-velocity|
|Speed_New|Speed (New)|
|Acceleration|Acceleration|
|Xacceleration|X-acceleration|
|Yacceleration|Y-acceleration|
|Zacceleration|Z-acceleration|
|EngineStatus|Engine Status|
|PrimaryTargetLinePTL|Primary Target Line (PTL)|
|Exercise|Exercise|
|ExerciseState|Exercise State|
|Restart_Refresh|Restart/Refresh|
|AFATDSFileName|AFATDS File Name|
|TerrainDatabase|Terrain Database|
|Missions|Missions|
|MissionID|Mission ID|
|MissionType|Mission Type|
|MissionRequestTimeStamp|Mission Request Time Stamp|
|ExerciseDescription|Exercise Description|
|Name|Name|
|Entities|Entities|
|Version|Version|
|GuiseMode|Guise Mode|
|SimulationApplicationActiveStatus|Simulation Application Active Status|
|SimulationApplicationRoleRecord|Simulation Application Role Record|
|SimulationApplicationState|Simulation Application State|
|VisualOutputMode|Visual Output Mode|
|SimulationManagerRole|Simulation Manager Role|
|SimulationManagerSiteID|Simulation Manager Site ID|
|SimulationManagerApplic_ID|Simulation Manager Applic. ID|
|SimulationManagerEntityID|Simulation Manager Entity ID|
|SimulationManagerActiveStatus|Simulation Manager Active Status|
|AfterActiveReviewRole|After Active Review Role|
|AfterActiveReviewSiteID|After Active Review Site ID|
|AfterActiveApplic_ID|After Active Applic. ID|
|AfterActiveReviewEntityID|After Active Review Entity ID|
|AfterActiveReviewActiveStatus|After Active Review Active Status|
|ExerciseLoggerRole|Exercise Logger Role|
|ExerciseLoggerSiteID|Exercise Logger Site ID|
|ExerciseLoggerApplic_ID|Exercise Logger Applic. ID|
|ExerciseEntityID|Exercise Entity ID|
|ExerciseLoggerActiveStatus|Exercise Logger Active Status|
|SyntheticEnvironmentManagerRole|Synthetic Environment Manager Role|
|SyntheticEnvironmentManagerSiteID|Synthetic Environment Manager Site ID|
|SyntheticEnvironmentManagerApplic_ID|Synthetic Environment Manager Applic. ID|
|SyntheticEnvironmentManagerEntityID|Synthetic Environment Manager Entity ID|
|SyntheticEnvironmentManagerActiveStatus|Synthetic Environment Manager Active Status|
|SIMNETDISTranslatorRole|SIMNET-DIS Translator Role|
|SIMNETDISTranslatorSiteID|SIMNET-DIS Translator Site ID|
|SIMNETDISTranslatorApplic_ID|SIMNET-DIS Translator Applic. ID|
|SIMNETDISTranslatorEntityID|SIMNET-DIS Translator Entity ID|
|SIMNETDISTranslatorActiveStatus|SIMNET-DIS Translator Active Status|
|ApplicationRate|Application Rate|
|ApplicationTime|Application Time|
|ApplicationTimestep|Application Timestep|
|FeedbackTime|Feedback Time|
|SimulationRate|Simulation Rate|
|SimulationTime|Simulation Time|
|SimulationTimestep|Simulation Timestep|
|TimeInterval|Time Interval|
|TimeLatency|Time Latency|
|TimeScheme|Time Scheme|
|ExerciseElapsedTime|Exercise Elapsed Time|
|ElapsedTime|Elapsed Time|
|Environment|Environment|
|Weather|Weather|
|WeatherCondition|Weather Condition|
|ThermalCondition|Thermal Condition|
|ThermalVisibility|Thermal Visibility|
|ThermalVisibility_New|Thermal Visibility (New)|
|Time|Time|
|Time_New|Time (New)|
|TimeofDay_Discrete|Time of Day, Discrete|
|TimeofDay_Continuous|Time of Day, Continuous|
|TimeMode|Time Mode|
|TimeScene|Time Scene|
|CurrentHour|Current Hour|
|CurrentMinute|Current Minute|
|CurrentSecond|Current Second|
|Azimuth_New|Azimuth (New)|
|MaximumElevation|Maximum Elevation|
|TimeZone|Time Zone|
|TimeRate|Time Rate|
|SimSecondsSinceExerciseStart|The number of simulation seconds since the start of the exercise (simulation time)|
|TimeSunriseEnabled|Time Sunrise Enabled|
|SunriseHour|Sunrise Hour|
|SunriseMinute|Sunrise Minute|
|SunriseSecond|Sunrise Second|
|SunriseAzimuth|Sunrise Azimuth|
|TimeSunsetEnabled|Time Sunset Enabled|
|SunsetHour|Sunset Hour|
|SunsetHour_New|Sunset Hour (New)|
|SunsetMinute|Sunset Minute|
|SunsetSecond|Sunset Second|
|Date|Date|
|DateEuropean|Date (European)|
|DateUS|Date (US)|
|Month|Month|
|Day|Day|
|Year|Year|
|Clouds|Clouds|
|CloudLayerEnable|Cloud Layer Enable|
|CloudLayerSelection|Cloud Layer Selection|
|Visibility|Visibility|
|BaseAltitude|Base Altitude|
|BaseAltitude_New|Base Altitude (New)|
|Ceiling|Ceiling|
|Ceiling_New|Ceiling (New)|
|Characteristics|Characteristics|
|ConcentrationLength|Concentration Length|
|Transmittance|Transmittance|
|Radiance|Radiance|
|Precipitation|Precipitation|
|Rain|Rain|
|Fog|Fog|
|Visibility_New|Visibility (New)|
|Visibility_AlsoNew|Visibility (Also New)|
|Visibility_NewAsWell|Visibility (New As Well)|
|Density|Density|
|Base|Base|
|ViewLayerfromabove_|View Layer from above.|
|TransitionRange|Transition Range|
|Bottom|Bottom|
|Bottom_New|Bottom (New)|
|Ceiling_AlsoNew|Ceiling (Also New)|
|Ceiling_NewAsWell|Ceiling (New As Well)|
|HeavenlyBodies|Heavenly Bodies|
|Sun|Sun|
|SunVisible|Sun Visible|
|Position_New|Position (New)|
|SunPositionElevation_Degrees|Sun Position Elevation, Degrees|
|PositionAzimuth|Position Azimuth|
|SunPositionAzimuth_Degrees|Sun Position Azimuth, Degrees|
|PositionElevation|Position Elevation|
|PositionIntensity|Position Intensity|
|Moon|Moon|
|MoonVisible|Moon Visible|
|Position_AlsoNew|Position (Also New)|
|PositionAzimuth_New|Position Azimuth (New)|
|MoonPositionAzimuth_Degrees|Moon Position Azimuth, Degrees|
|PositionElevation_New|Position Elevation (New)|
|MoonPositionElevation_Degrees|Moon Position Elevation, Degrees|
|PositionIntensity_New|Position Intensity (New)|
|Horizon|Horizon|
|HorizonAzimuth|Horizon Azimuth|
|HorizonElevation|Horizon Elevation|
|HorizonHeading|Horizon Heading|
|HorizonIntensity|Horizon Intensity|
|Humidity|Humidity|
|Visibility_YetAnother|Visibility (Yet Another)|
|Winds|Winds|
|Speed|Speed|
|WindSpeed_Knots|Wind Speed, Knots|
|WindDirection|Wind Direction|
|WindDirection_Degrees|Wind Direction, Degrees|
|Rainsoak|Rainsoak|
|TideSpeed|Tide Speed|
|TideSpeed_Knots|Tide Speed, Knots|
|TideDirection|Tide Direction|
|TideDirection_Degrees|Tide Direction, Degrees|
|Haze|Haze|
|Visibility_AnotherNew|Visibility (Another New)|
|Visibility_FinalNew|Visibility (Final New)|
|Density_New|Density_New|
|Ceiling_AnotherNew|Ceiling (Another New)|
|Ceiling_FinalNew|Ceiling (Final New)|
|ContaminantsandObscurants|Contaminants and Obscurants|
|Contaminant_ObscurantType|Contaminant/Obscurant Type|
|Persistence|Persistence|
|ChemicalDosage|Chemical Dosage|
|ChemicalAirConcentration|Chemical Air Concentration|
|ChemicalGroundDeposition|Chemical Ground Deposition|
|ChemicalMaximumGroundDeposition|Chemical Maximum Ground Deposition|
|ChemicalDosageThreshold|Chemical Dosage Threshold|
|BiologicalDosage|Biological Dosage|
|BiologicalAirConcentration|Biological Air Concentration|
|BiologicalDosageThreshold|Biological Dosage Threshold|
|BiologicalBinnedParticleCount|Biological Binned Particle Count|
|RadiologicalDosage|Radiological Dosage|
|Communications|Communications|
|ChannelType|Channel Type|
|ChannelType_New|Channel Type (New)|
|ChannelIdentification|Channel Identification|
|AlphaIdentification|Alpha Identification|
|RadioIdentification|Radio Identification|
|LandLineIdentification|Land Line Identification|
|IntercomIdentification|Intercom Identification|
|GroupNetworkChannelNumber|Group Network Channel Number|
|RadioCommunicationsStatus|Radio Communications Status|
|StationaryRadioTransmittersDefaultTime|Stationary Radio Transmitters Default Time|
|MovingRadioTransmittersDefaultTime|Moving Radio Transmitters Default Time|
|StationaryRadioSignalsDefaultTime|Stationary Radio Signals Default Time|
|MovingRadioSignalDefaultTime|Moving Radio Signal Default Time|
|RadioInitializationTransecSecurityKey|Radio Initialization Transec Security Key|
|RadioInitializationInternalNoiseLevel|Radio Initialization Internal Noise Level|
|RadioInitializationSquelchThreshold|Radio Initialization Squelch Threshold|
|RadioInitializationAntennaLocation|Radio Initialization Antenna Location|
|RadioInitializationAntennaPatternType|Radio Initialization Antenna Pattern Type|
|RadioInitializationAntennaPatternLength|Radio Initialization Antenna Pattern Length|
|RadioInitializationBeamDefinition|Radio Initialization Beam Definition|
|RadioInitializationTransmitHeartbeatTime|Radio Initialization Transmit Heartbeat Time|
|RadioInitializationTransmitDistanceThresholdVariableRecord|Radio Initialization Transmit Distance Threshold Variable Record|
|RadioChannelInitializationLockoutID|Radio Channel Initialization Lockout ID|
|RadioChannelInitializationHopsetID|Radio Channel Initialization Hopset ID|
|RadioChannelInitializationPresetFrequency|Radio Channel Initialization Preset Frequency|
|RadioChannelInitializationFrequencySyncTime|Radio Channel Initialization Frequency Sync Time|
|RadioChannelInitializationComsecKey|Radio Channel Initialization Comsec Key|
|RadioChannelInitializationAlpha|Radio Channel Initialization Alpha|
|AlgorithmParameters|Algorithm Parameters|
|DeadReckoningAlgorithmDRA|Dead Reckoning Algorithm (DRA)|
|DRALocationThreshold|DRA Location Threshold|
|DRAOrientationThreshold|DRA Orientation Threshold|
|DRATimeThreshold|DRA Time Threshold|
|SimulationManagementParameters|Simulation Management Parameters|
|CheckpointInterval|Checkpoint Interval|
|TransmitterTimeThreshold|Transmitter Time Threshold|
|ReceiverTimeThreshold|Receiver Time Threshold|
|InteroperabilityMode|Interoperability Mode|
|SIMNETDataCollection|SIMNET Data Collection|
|EventID|Event ID|
|SourceSiteID|Source Site ID|
|SourceHostID|Source Host ID|
|ArticulatedParts|Articulated Parts|
|PartID|Part ID|
|Index|Index [UID 55]|
|Position_NewAsWell|Position (New As Well)|
|PositionRate|Position Rate|
|Extension|Extension|
|ExtensionRate|Extension Rate|
|X|X|
|Xrate|X-rate|
|Y|Y|
|Yrate|Y-rate|
|Z|Z|
|Zrate|Z-rate|
|Azimuth|Azimuth|
|AzimuthRate|Azimuth Rate|
|Elevation|Elevation|
|ElevationRate|Elevation Rate|
|Rotation|Rotation|
|RotationRate|Rotation Rate|
|DRAAngularXVelocity|DRA Angular X-Velocity|
|DRAAngularYVelocity|DRA Angular Y-Velocity|
|DRAAngularZVelocity|DRA Angular Z-Velocity|
|Appearance_TrailingEffects|Appearance, Trailing Effects|
|Appearance_Hatch|Appearance, Hatch|
|Appearance_CharacterSet|Appearance, Character Set|
|Capability_AmmunitionSupplier|Capability, Ammunition Supplier|
|Capability_MiscellaneousSupplier|Capability, Miscellaneous Supplier|
|Capability_RepairProvider|Capability, Repair Provider|
|ArticulationParameter|Articulation Parameter|
|ArticulationParameterType|Articulation Parameter Type|
|ArticulationParameterValue|Articulation Parameter Value|
|TimeofDayScene|Time of Day-Scene|
|LatitudeNorthLocationofweathercell|Latitude-North (Location of weather cell)|
|LongitudeEastLocationofweathercell|Longitude-East (Location of weather cell)|
|TacticalDriverStatus|Tactical Driver Status|
|SonarSystemStatus|Sonar System Status|
|Upperlatitude|Upper latitude|
|LatitudeSouthLocationofweathercell|Latitude-South (Location of weather cell)|
|Westernlongitude|Western longitude|
|LongitudeWestlocationofweathercell|Longitude-West (location of weather cell)|
|Accomplishedaccept|Accomplished accept|
|CDROMNumberDiskIDforterrain|CD ROM Number (Disk ID for terrain)|
|DTEDdiskID|DTED disk ID|
|Altitude_New|Altitude (New)|
|TacticalSystemStatus|Tactical System Status|
|JTIDSStatus|JTIDS Status|
|TADILJStatus|TADIL-J Status|
|DSDDStatus|DSDD Status|
|WeaponSystemStatus|Weapon System Status|
|Subsystemstatus|Subsystem status|
|Numberofinterceptorsfired|Number of interceptors fired|
|Numberofinterceptordetonations|Number of interceptor detonations|
|Numberofmessagebuffersdropped|Number of message buffers dropped|
|Satellitesensorbackgroundyear_day|Satellite sensor background (year, day)|
|Satellitesensorbackgroundhour_minute|Satellite sensor background (hour, minute)|
|ScriptNumber|Script Number|
|Entity_Track_UpdateData|Entity/Track/Update Data|
|Local_ForceTraining|Local/Force Training|
|Entity_TrackIdentityData|Entity/Track Identity Data|
|EntityforTrackEvent|Entity for Track Event|
|IFFFriendFoestatus|IFF (Friend-Foe) status|
|EngagementData|Engagement Data|
|TargetLatitude|Target Latitude|
|TargetLongitude|Target Longitude|
|AreaofInterestGroundImpactCircleCenterLatitude|Area of Interest (Ground Impact Circle) Center Latitude|
|AreaofInterestGroundImpactCircleCenterLongitude|Area of Interest (Ground Impact Circle) Center Longitude|
|AreaofInterestGroundImpactCircleRadius|Area of Interest (Ground Impact Circle) Radius|
|AreaofInterestType|Area of Interest Type|
|TargetAggregateID|Target Aggregate ID|
|GICIdentificationNumber|GIC Identification Number|
|EstimatedTimeofFlighttoTBMImpact|Estimated Time of Flight to TBM Impact|
|EstimatedInterceptTime|Estimated Intercept Time|
|EstimatedTimeofFlighttoNextWaypoint|Estimated Time of Flight to Next Waypoint|
|Entity_TrackEquipmentData|Entity/Track Equipment Data|
|Emission_EWData|Emission/EW Data|
|AppearanceData|Appearance Data|
|Command_OrderData|Command/Order Data|
|EnvironmentalData|Environmental Data|
|SignificantEventData|Significant Event Data|
|OperatorActionData|Operator Action Data|
|ADAEngagementMode|ADA Engagement Mode|
|ADAShootingStatus|ADA Shooting Status|
|ADAMode|ADA Mode|
|ADARadarStatus|ADA Radar Status|
|ShootCommand|Shoot Command|
|ADAWeaponStatus|ADA Weapon Status|
|ADAFiringDisciple|ADA Firing Disciple|
|OrderStatus|Order Status|
|TimeSynchronization|Time Synchronization|
|TomahawkData|Tomahawk Data|
|NumberofDetonations|Number of Detonations|
|NumberofIntercepts|Number of Intercepts|
|OBTControlMT201|OBT Control MT-201|
|SensorDataMT202|Sensor Data MT-202|
|EnvironmentalDataMT203|Environmental Data MT-203|
|OwnshipDataMT204|Ownship Data MT-204|
|AcousticContactDataMT205|Acoustic Contact Data MT-205|
|SonobuoyDataMT207|Sonobuoy Data MT-207|
|SonobuoyContactDataMT210|Sonobuoy Contact Data MT-210|
|HeloControlMT211|Helo Control MT-211|
|ESMControlData|ESM Control Data|
|ESMContactDataMT214|ESM Contact Data MT-214|
|ESMEmitterDataMT215|ESM Emitter Data MT-215|
|WeaponDefinitionDataMT217|Weapon Definition Data MT-217|
|WeaponPresetDataMT217|Weapon Preset Data MT-217|
|OBTControlMT301|OBT Control MT-301|
|SensorDataMT302|Sensor Data MT-302|
|EnvironmentalDataMT303m|Environmental Data MT-303m|
|OwnshipDataMT304|Ownship Data MT-304|
|AcousticContactDataMT305|Acoustic Contact Data MT-305|
|SonobuoyDataMT307|Sonobuoy Data MT-307|
|SonobuoyContactDataMT310|Sonobuoy Contact Data MT-310|
|HeloScenario_EquipmentStatus|Helo Scenario / Equipment Status|
|ESMControlDataMT313|ESM Control Data MT-313|
|ESMContactDataMT314|ESM Contact Data MT-314|
|ESMEmitterDataMT315|ESM Emitter Data MT-315|
|WeaponDefinitionDataMT316|Weapon Definition Data MT-316|
|WeaponPresetDataMT317|Weapon Preset Data MT-317|
|Pairing_AssociationeMT56|Pairing/Association (eMT-56)|
|PointereMT57|Pointer (eMT-57)|
|ReportingResponsibilityeMT58|Reporting Responsibility (eMT-58)|
|TrackNumbereMT59|Track Number (eMT-59)|
|IDforLink11ReportingeMT60|ID for Link-11 Reporting (eMT-60)|
|RemoteTrackeMT62|Remote Track (eMT-62)|
|Link11ErrorRateeMT63|Link-11 Error Rate (eMT-63)|
|TrackQualityeMT64|Track Quality (eMT-64)|
|GridlockeMT65|Gridlock (eMT-65)|
|KilleMT66|Kill (eMT-66)|
|TrackIDChange_ResolutioneMT68|Track ID Change / Resolution (eMT-68)|
|WeaponsStatuseMT69|Weapons Status (eMT-69)|
|Link11OperatoreMT70|Link-11 Operator (eMT-70)|
|ForceTrainingTransmiteMT71|Force Training Transmit (eMT-71)|
|ForceTrainingReceiveeMT72|Force Training Receive (eMT-72)|
|InterceptorAmplificationeMT75|Interceptor Amplification (eMT-75)|
|ConsumableseMT78|Consumables (eMT-78)|
|Link11LocalTrackQualityeMT95|Link-11 Local Track Quality (eMT-95)|
|DLRPeMT19|DLRP (eMT-19)|
|ForceOrdereMT52|Force Order (eMT-52)|
|Wilco_CantcoeMT53|Wilco / Cantco (eMT-53)|
|EMCBearingeMT54|EMC Bearing (eMT-54)|
|ChangeTrackEligibilityeMT55|Change Track Eligibility (eMT-55)|
|LandMassReferencePoint|Land Mass Reference Point|
|SystemReferencePoint|System Reference Point|
|PUAmplification|PU Amplification|
|Set_Drift|Set/Drift|
|BeginInitializationMT1|Begin Initialization (MT-1)|
|StatusandControlMT3|Status and Control (MT-3)|
|ScintillationChangeMT39|Scintillation Change (MT-39)|
|Link11IDControlMT61|Link 11 ID Control (MT-61)|
|PUGuardList|PU Guard List|
|WindsAloftMT14|Winds Aloft (MT-14)|
|SurfaceWindsMT15|Surface Winds (MT-15)|
|SeaStateMT17|Sea State (MT-17)|
|MagneticVariationMT37|Magnetic Variation (MT-37)|
|TrackEligibilityMT29|Track Eligibility (MT-29)|
|TrainingTrackNotification|Training Track Notification|
|TacanDataMT32|Tacan Data (MT-32)|
|InterceptorAmplificationMT75|Interceptor Amplification (MT-75)|
|TacanAssignmentMT76|Tacan Assignment (MT-76)|
|AutopilotStatusMT77|Autopilot Status (MT-77)|
|ConsumablesMT78|Consumables (MT-78)|
|DownlinkMT79|Downlink (MT-79)|
|TINReportMT80|TIN Report (MT-80)|
|SpecialPointControlMT81|Special Point Control (MT-81)|
|ControlDiscretesMT82|Control Discretes (MT-82)|
|RequestTargetDiscretesMT83|Request Target Discretes(MT-83)|
|TargetDiscretesMT84|Target Discretes (MT-84)|
|ReplyDiscretesMT85|Reply Discretes (MT-85)|
|CommandManeuversMT86|Command Maneuvers (MT-86)|
|TargetDataMT87|Target Data (MT-87)|
|TargetPointerMT88|Target Pointer (MT-88)|
|InterceptDataMT89|Intercept Data (MT-89)|
|DecrementMissileInventoryMT90|Decrement Missile Inventory (MT-90)|
|Link4AAlertMT91|Link-4A Alert (MT-91)|
|StrikeControlMT92|Strike Control (MT-92)|
|SpeedChangeMT25|Speed Change (MT-25)|
|CourseChangeMT26|Course Change (MT-26)|
|AltitudeChangeMT27|Altitude Change (MT-27)|
|ACLSAN_SPN46Status|ACLS AN/SPN-46 Status|
|ACLSAircraftReport|ACLS Aircraft Report|
|SPS67RadarOperatorFunctions|SPS-67 Radar Operator Functions|
|SPS55RadarOperatorFunctions|SPS-55 Radar Operator Functions|
|SPQ9ARadarOperatorFunctions|SPQ-9A Radar Operator Functions|
|SPS49RadarOperatorFunctions|SPS-49 Radar Operator Functions|
|MK23RadarOperatorFunctions|MK-23 Radar Operator Functions|
|SPS48RadarOperatorFunctions|SPS-48 Radar Operator Functions|
|SPS40RadarOperatorFunctions|SPS-40 Radar Operator Functions|
|MK95RadarOperatorFunctions|MK-95 Radar Operator Functions|
|Kill_NoKill|Kill/No Kill|
|CMTpc|CMT pc|
|CMC4AirGlobalData|CMC4AirGlobalData|
|CMC4GlobalData|CMC4GlobalData|
|LINKSIM_COMMENT_PDU|LINKSIM_COMMENT_PDU|
|NSSTOwnshipControl|NSST Ownship Control|
|Other|Other|
|MassOfTheVehicle|Mass Of The Vehicle|
|ForceID_New|Force ID (New)|
|EntityTypeKind|Entity Type Kind|
|EntityTypeDomain|Entity Type Domain|
|EntityTypeCountry|Entity Type Country|
|EntityTypeCategory|Entity Type Category|
|EntityTypeSubCategory|Entity Type Sub Category|
|EntityTypeSpecific|Entity Type Specific|
|EntityTypeExtra|Entity Type Extra|
|AlternativeEntityTypeKind|Alternative Entity Type Kind|
|AlternativeEntityTypeDomain|Alternative Entity Type Domain|
|AlternativeEntityTypeCountry|Alternative Entity Type Country|
|AlternativeEntityTypeCategory|Alternative Entity Type Category|
|AlternativeEntityTypeSubCategory|Alternative Entity Type Sub Category|
|AlternativeEntityTypeSpecific|Alternative Entity Type Specific|
|AlternativeEntityTypeExtra|Alternative Entity Type Extra|
|EntityLocationX|Entity Location X|
|EntityLocationY|Entity Location Y|
|EntityLocationZ|Entity Location Z|
|EntityLinearVelocityX|Entity Linear Velocity X|
|EntityLinearVelocityY|Entity Linear Velocity Y|
|EntityLinearVelocityZ|Entity Linear Velocity Z|
|EntityOrientationPsi|Entity Orientation Psi|
|EntityOrientationTheta|Entity Orientation Theta|
|EntityOrientationPhi|Entity Orientation Phi|
|DeadReckoningAlgorithm|Dead Reckoning Algorithm|
|DeadReckoningLinearAccelerationX|Dead Reckoning Linear Acceleration X|
|DeadReckoningLinearAccelerationY|Dead Reckoning Linear Acceleration Y|
|DeadReckoningLinearAccelerationZ|Dead Reckoning Linear Acceleration Z|
|DeadReckoningAngularVelocityX|Dead Reckoning Angular Velocity X|
|DeadReckoningAngularVelocityY|Dead Reckoning Angular Velocity Y|
|DeadReckoningAngularVelocityZ|Dead Reckoning Angular Velocity Z|
|EntityAppearance|Entity Appearance|
|EntityMarkingCharacterSet|Entity Marking Character Set|
|EntityMarking11Bytes|Entity Marking 11 Bytes|
|Capability|Capability|
|NumberArticulationParameters|Number Articulation Parameters|
|ArticulationParameterID|Articulation Parameter ID|
|ArticulationParameterType_New|Articulation Parameter Type (New)|
|ArticulationParameterValue_New|Articulation Parameter Value (New)|
|TypeOfStores|Type Of Stores|
|QuantityOfStores|Quantity Of Stores|
|FuelQuantity|Fuel Quantity|
|RadarSystemStatus|Radar System Status|
|RadioCommunicationSystemStatus|Radio Communication System Status|
|DefaultTimeForRadioTransmissionForStationaryTransmitters|Default Time For Radio Transmission For Stationary Transmitters|
|DefaultTimeForRadioTransmissionForMovingTransmitters|Default Time For Radio Transmission For Moving Transmitters|
|BodyPartDamagedRatio|Body Part Damaged Ratio|
|NameOfTheTerrainDatabaseFile|Name Of The Terrain Database File|
|NameOfLocalFile|Name Of Local File|
|AimpointBearing|Aimpoint Bearing|
|AimpointElevation|Aimpoint Elevation|
|AimpointRange|Aimpoint Range|
|AirSpeed|Air Speed|
|Altitude_AlsoNew|Altitude (Also New)|
|ApplicationStatus|Application Status|
|AutoIff|Auto Iff|
|BeaconDelay|Beacon Delay|
|BingoFuelSetting|Bingo Fuel Setting|
|CloudBottom|Cloud Bottom|
|CloudTop|Cloud Top|
|Direction|Direction|
|EndAction|End Action|
|Frequency|Frequency|
|Freeze|Freeze|
|Heading|Heading|
|Identification_New|Identification (New)|
|InitialPointData|Initial Point Data|
|Latitude_New|Latitude (New)|
|Lights_New|Lights (New)|
|Linear|Linear|
|Longitude_New|Longitude (New)|
|LowAltitude|Low Altitude|
|MfdFormats|Mfd Formats|
|Nctr|Nctr|
|NumberProjectiles|Number Projectiles|
|OperationCode|Operation Code|
|Pitch|Pitch|
|Profiles|Profiles|
|Quantity_AlsoNew|Quantity (Also New)|
|RadarModes|Radar Modes|
|RadarSearchVolume|Radar Search Volume|
|Roll|Roll|
|Rotation_New|Rotation (New)|
|ScaleFactorX|Scale Factor X|
|ScaleFactorY|Scale Factor Y|
|Shields|Shields|
|Steerpoint|Steerpoint|
|Spare1|Spare1|
|Spare2|Spare2|
|Team|Team|
|Text|Text|
|TimeOfDay|Time Of Day|
|TrailFlag|Trail Flag|
|TrailSize|Trail Size|
|TypeOfProjectile|Type Of Projectile|
|TypeOfTarget|Type Of Target|
|TypeOfThreat|Type Of Threat|
|UhfFrequency|Uhf Frequency|
|UtmAltitude|Utm Altitude|
|UtmLatitude|Utm Latitude|
|UtmLongitude|Utm Longitude|
|VhfFrequency|Vhf Frequency|
|VisibilityRange|Visibility Range|
|VoidAaaHit|Void Aaa Hit|
|VoidCollision|Void Collision|
|VoidEarthHit|Void Earth Hit|
|VoidFriendly|Void Friendly|
|VoidGunHit|Void Gun Hit|
|VoidRocketHit|Void Rocket Hit|
|VoidSamHit|Void Sam Hit|
|WeaponData|Weapon Data|
|WeaponType|Weapon Type|
|Weather_New|Weather (New)|
|WindDirection_New|Wind Direction (New)|
|WindSpeed|Wind Speed|
|WingStation|Wing Station|
|Yaw|Yaw|
|MemoryOffset|Memory Offset|
|MemoryData|Memory Data|
|VASI|VASI|
|Beacon|Beacon|
|Strobe|Strobe|
|Culture|Culture|
|Approach|Approach|
|RunwayEnd|Runway End|
|Obstruction|Obstruction|
|RunwayEdge|Runway Edge|
|RampTaxiway|Ramp Taxiway|
|LaserBombCode|Laser Bomb Code|
|RackType|Rack Type|
|HUD|HUD|
|RoleFileName|RoleFileName|
|PilotName|PilotName|
|PilotDesignation|PilotDesignation|
|ModelType|Model Type|
|DISType|DIS Type|
|Class|Class|
|Channel|Channel|
|EntityType_New|Entity Type (New)|
|AlternativeEntityType_New|Alternative Entity Type (New)|
|EntityLocation|Entity Location|
|EntityLinearVelocity|Entity Linear Velocity|
|EntityOrientation|Entity Orientation|
|DeadReckoning|Dead Reckoning|
|FailureSymptom|Failure Symptom|
|MaxFuel|Max Fuel|
|RefuelingBoomConnect|Refueling Boom Connect|
|AltitudeAGL|Altitude AGL|
|CalibratedAirspeed|Calibrated Airspeed|
|TACANChannel|TACAN Channel|
|TACANBand|TACAN Band|
|TACANMode|TACAN Mode|
|Munition|Munition|
|EngineFuel|Engine Fuel|
|StorageFuel|Storage Fuel|
|NotUsed|Not Used|
|Expendable|Expendable|
|TotalRecordSets|Total Record Sets|
|LaunchedMunition|Launched Munition|
|Association|Association|
|Sensor|Sensor|
|MunitionReload|Munition Reload|
|EngineFuelReload|Engine Fuel Reload|
|StorageFuelReload|Storage Fuel Reload|
|ExpendableReload|Expendable Reload|

---
