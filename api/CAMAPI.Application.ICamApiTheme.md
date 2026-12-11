# <a id="CAMAPI_Application_ICamApiTheme"></a> Interface ICamApiTheme

Namespace: [CAMAPI.Application](CAMAPI.Application.md)  
Assembly: CAMAPI.Application.dll  

```csharp
[Guid("8A7C4F31-2E5D-4B91-9C64-1F3A8E92D7A5")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface ICamApiTheme
```

## Properties

### <a id="CAMAPI_Application_ICamApiTheme_Index"></a> Index

```csharp
int Index { get; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="CAMAPI_Application_ICamApiTheme_IsDark"></a> IsDark

```csharp
bool IsDark { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="CAMAPI_Application_ICamApiTheme_Kind"></a> Kind

```csharp
TCamApiThemeKind Kind { get; }
```

#### Property Value

 [TCamApiThemeKind](CAMAPI.Application.TCamApiThemeKind.md)

### <a id="CAMAPI_Application_ICamApiTheme_Name"></a> Name

```csharp
string Name { get; }
```

#### Property Value

 [string](https://learn.microsoft.com/dotnet/api/system.string)

## Methods

### <a id="CAMAPI_Application_ICamApiTheme_GetColor_CAMAPI_Application_TCamApiColorKind_"></a> GetColor\(TCamApiColorKind\)

```csharp
int GetColor(TCamApiColorKind ColorKind)
```

#### Parameters

`ColorKind` [TCamApiColorKind](CAMAPI.Application.TCamApiColorKind.md)

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

