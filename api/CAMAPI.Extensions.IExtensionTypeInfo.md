# <a id="CAMAPI_Extensions_IExtensionTypeInfo"></a> Interface IExtensionTypeInfo

Namespace: [CAMAPI.Extensions](CAMAPI.Extensions.md)  
Assembly: CAMAPI.Extensions.dll  

```csharp
[Guid("7ADE4684-6779-4392-A48F-83D0C6011720")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IExtensionTypeInfo
```

## Properties

### <a id="CAMAPI_Extensions_IExtensionTypeInfo_Group"></a> Group

```csharp
string Group { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionTypeInfo_Id"></a> Id

```csharp
string Id { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionTypeInfo_MaxApiVersion"></a> MaxApiVersion

```csharp
string MaxApiVersion { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionTypeInfo_MinApiVersion"></a> MinApiVersion

```csharp
string MinApiVersion { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionTypeInfo_Name"></a> Name

```csharp
string Name { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionTypeInfo_Priority"></a> Priority

```csharp
int Priority { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Extensions_IExtensionTypeInfo_Version"></a> Version

```csharp
string Version { get; set; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_Extensions_IExtensionTypeInfo_Copy_CAMAPI_Extensions_IExtensionTypeInfo_"></a> Copy\(IExtensionTypeInfo\)

```csharp
void Copy(IExtensionTypeInfo source)
```

#### Parameters

`source` [IExtensionTypeInfo](CAMAPI.Extensions.IExtensionTypeInfo.md)

### <a id="CAMAPI_Extensions_IExtensionTypeInfo_EmptyValues"></a> EmptyValues\(\)

```csharp
void EmptyValues()
```

### <a id="CAMAPI_Extensions_IExtensionTypeInfo_SetMaxApiVersion_System_String_"></a> SetMaxApiVersion\(string\)

```csharp
void SetMaxApiVersion(string Value)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionTypeInfo_SetMinApiVersion_System_String_"></a> SetMinApiVersion\(string\)

```csharp
void SetMinApiVersion(string Value)
```

#### Parameters

`Value` [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="CAMAPI_Extensions_IExtensionTypeInfo_Update_System_String_"></a> Update\(string\)

```csharp
void Update(string source)
```

#### Parameters

`source` [string](https://learn.microsoft.com/dotnet/api/system.string)

