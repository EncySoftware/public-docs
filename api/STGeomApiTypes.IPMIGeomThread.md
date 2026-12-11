# <a id="STGeomApiTypes_IPMIGeomThread"></a> Interface IPMIGeomThread

Namespace: [STGeomApiTypes](STGeomApiTypes.md)  
Assembly: STGeomApiTypes.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("BCB03CCD-0484-4969-8917-A8EB72DC383B")]
public interface IPMIGeomThread
```

## Methods

### <a id="STGeomApiTypes_IPMIGeomThread_AddBaseObjectCADID_System_String_"></a> AddBaseObjectCADID\(string\)

```csharp
void AddBaseObjectCADID(string Value)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STGeomApiTypes_IPMIGeomThread_AddFinalBorderCADID_System_String_"></a> AddFinalBorderCADID\(string\)

```csharp
void AddFinalBorderCADID(string Value)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STGeomApiTypes_IPMIGeomThread_AddInitialBorderCADID_System_String_"></a> AddInitialBorderCADID\(string\)

```csharp
void AddInitialBorderCADID(string Value)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STGeomApiTypes_IPMIGeomThread_BaseObjectCADIDsCount"></a> BaseObjectCADIDsCount\(\)

```csharp
int BaseObjectCADIDsCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STGeomApiTypes_IPMIGeomThread_FinalBorderCADIDsCount"></a> FinalBorderCADIDsCount\(\)

```csharp
int FinalBorderCADIDsCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STGeomApiTypes_IPMIGeomThread_GetBaseObjectCADID_System_Int32_"></a> GetBaseObjectCADID\(int\)

```csharp
string GetBaseObjectCADID(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STGeomApiTypes_IPMIGeomThread_GetBottomHeight"></a> GetBottomHeight\(\)

```csharp
double GetBottomHeight()
```

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STGeomApiTypes_IPMIGeomThread_GetConeAngle"></a> GetConeAngle\(\)

```csharp
double GetConeAngle()
```

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STGeomApiTypes_IPMIGeomThread_GetDesignation"></a> GetDesignation\(\)

```csharp
string GetDesignation()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STGeomApiTypes_IPMIGeomThread_GetDiameterMax"></a> GetDiameterMax\(\)

```csharp
double GetDiameterMax()
```

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STGeomApiTypes_IPMIGeomThread_GetDiameterMin"></a> GetDiameterMin\(\)

```csharp
double GetDiameterMin()
```

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STGeomApiTypes_IPMIGeomThread_GetDirectionIsLeft"></a> GetDirectionIsLeft\(\)

```csharp
bool GetDirectionIsLeft()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_IPMIGeomThread_GetFinalBorderCADID_System_Int32_"></a> GetFinalBorderCADID\(int\)

```csharp
string GetFinalBorderCADID(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STGeomApiTypes_IPMIGeomThread_GetInitialBorderCADID_System_Int32_"></a> GetInitialBorderCADID\(int\)

```csharp
string GetInitialBorderCADID(int Index)
```

#### Parameters

`Index` [int](https://learn.microsoft.com/dotnet/api/system.int32)

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STGeomApiTypes_IPMIGeomThread_GetIsOuterThread"></a> GetIsOuterThread\(\)

```csharp
bool GetIsOuterThread()
```

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_IPMIGeomThread_GetLCS"></a> GetLCS\(\)

```csharp
TST3DMatrix GetLCS()
```

#### Returns

 [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="STGeomApiTypes_IPMIGeomThread_GetPitch"></a> GetPitch\(\)

```csharp
double GetPitch()
```

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STGeomApiTypes_IPMIGeomThread_GetStartCount"></a> GetStartCount\(\)

```csharp
int GetStartCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STGeomApiTypes_IPMIGeomThread_GetTopHeight"></a> GetTopHeight\(\)

```csharp
double GetTopHeight()
```

#### Returns

 [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STGeomApiTypes_IPMIGeomThread_InitialBorderCADIDsCount"></a> InitialBorderCADIDsCount\(\)

```csharp
int InitialBorderCADIDsCount()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STGeomApiTypes_IPMIGeomThread_SetBottomHeight_System_Double_"></a> SetBottomHeight\(double\)

```csharp
void SetBottomHeight(double Value)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STGeomApiTypes_IPMIGeomThread_SetConeAngle_System_Double_"></a> SetConeAngle\(double\)

```csharp
void SetConeAngle(double Value)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STGeomApiTypes_IPMIGeomThread_SetDesignation_System_String_"></a> SetDesignation\(string\)

```csharp
void SetDesignation(string Value)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="STGeomApiTypes_IPMIGeomThread_SetDiameterMax_System_Double_"></a> SetDiameterMax\(double\)

```csharp
void SetDiameterMax(double Value)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STGeomApiTypes_IPMIGeomThread_SetDiameterMin_System_Double_"></a> SetDiameterMin\(double\)

```csharp
void SetDiameterMin(double Value)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STGeomApiTypes_IPMIGeomThread_SetDirectionIsLeft_System_Boolean_"></a> SetDirectionIsLeft\(bool\)

```csharp
void SetDirectionIsLeft(bool Value)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_IPMIGeomThread_SetIsOuterThread_System_Boolean_"></a> SetIsOuterThread\(bool\)

```csharp
void SetIsOuterThread(bool Value)
```

#### Parameters

`Value` [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STGeomApiTypes_IPMIGeomThread_SetLCS_STTypes_TST3DMatrix_"></a> SetLCS\(TST3DMatrix\)

```csharp
void SetLCS(TST3DMatrix Value)
```

#### Parameters

`Value` [TST3DMatrix](STTypes.TST3DMatrix.md)

### <a id="STGeomApiTypes_IPMIGeomThread_SetPitch_System_Double_"></a> SetPitch\(double\)

```csharp
void SetPitch(double Value)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

### <a id="STGeomApiTypes_IPMIGeomThread_SetStartCount_System_Int32_"></a> SetStartCount\(int\)

```csharp
void SetStartCount(int Value)
```

#### Parameters

`Value` [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STGeomApiTypes_IPMIGeomThread_SetTopHeight_System_Double_"></a> SetTopHeight\(double\)

```csharp
void SetTopHeight(double Value)
```

#### Parameters

`Value` [double](https://learn.microsoft.com/dotnet/api/system.double)

