# <a id="STNCConnect_INCT_Connect"></a> Interface INCT\_Connect

Namespace: [STNCConnect](STNCConnect.md)  
Assembly: STNCConnect.dll  

```csharp
[Guid("87614476-1F96-4718-8B7A-C20743426EE1")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface INCT_Connect
```

## Properties

### <a id="STNCConnect_INCT_Connect_Count"></a> Count

```csharp
int Count { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="STNCConnect_INCT_Connect_Data_System_Int32_"></a> Data\[int\]

```csharp
byte Data[int Index] { get; }
```

#### Property Value

 [byte](https://learn.microsoft.com/dotnet/api/system.byte)

## Methods

### <a id="STNCConnect_INCT_Connect_Get_SCData_System_IntPtr__"></a> Get\_SCData\(out nint\)

```csharp
void Get_SCData(out nint Data)
```

#### Parameters

`Data` [nint](https://learn.microsoft.com/dotnet/api/system.intptr)

