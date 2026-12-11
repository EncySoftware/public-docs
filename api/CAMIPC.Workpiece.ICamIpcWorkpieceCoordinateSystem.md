# <a id="CAMIPC_Workpiece_ICamIpcWorkpieceCoordinateSystem"></a> Interface ICamIpcWorkpieceCoordinateSystem

Namespace: [CAMIPC.Workpiece](CAMIPC.Workpiece.md)  
Assembly: CAMIPC.Workpiece.dll  

```csharp
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
[Guid("5CB4785F-FFDD-4388-B51D-58991080D88B")]
public interface ICamIpcWorkpieceCoordinateSystem
```

## Properties

### <a id="CAMIPC_Workpiece_ICamIpcWorkpieceCoordinateSystem_CoordinateSystemName"></a> CoordinateSystemName

```csharp
string CoordinateSystemName { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Workpiece_ICamIpcWorkpieceCoordinateSystem_ID"></a> ID

```csharp
string ID { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Workpiece_ICamIpcWorkpieceCoordinateSystem_Mode"></a> Mode

```csharp
TCamApiWorkpieceCoordinateSystemMode Mode { get; set; }
```

#### Property Value

 [TCamApiWorkpieceCoordinateSystemMode](CAMAPI.Workpiece.TCamApiWorkpieceCoordinateSystemMode.md)

### <a id="CAMIPC_Workpiece_ICamIpcWorkpieceCoordinateSystem_Offset"></a> Offset

```csharp
TST3DPoint Offset { get; set; }
```

#### Property Value

 [TST3DPoint](STTypes.TST3DPoint.md)

## Methods

### <a id="CAMIPC_Workpiece_ICamIpcWorkpieceCoordinateSystem_GetInstanceId"></a> GetInstanceId\(\)

```csharp
string GetInstanceId()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMIPC_Workpiece_ICamIpcWorkpieceCoordinateSystem_SetCoordinateSystemName_System_String_CAMIPC_ExecuteContext_TExecuteContext__"></a> SetCoordinateSystemName\(string, ref TExecuteContext\)

```csharp
void SetCoordinateSystemName(string Value, ref TExecuteContext ExecuteContext)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

`ExecuteContext` [TExecuteContext](CAMIPC.ExecuteContext.TExecuteContext.md)

