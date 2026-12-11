# <a id="STCustomPropTypes_IST_CustomBooleanPropWithEdit"></a> Interface IST\_CustomBooleanPropWithEdit

Namespace: [STCustomPropTypes](STCustomPropTypes.md)  
Assembly: STCustomPropTypes.dll  

```csharp
[Guid("C64A87C8-B411-4364-B359-74308DE4999A")]
[InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
public interface IST_CustomBooleanPropWithEdit : IST_CustomBooleanProp, IST_CustomProp
```

#### Implements

[IST\_CustomBooleanProp](STCustomPropTypes.IST\_CustomBooleanProp.md), 
[IST\_CustomProp](STCustomPropTypes.IST\_CustomProp.md)

## Properties

### <a id="STCustomPropTypes_IST_CustomBooleanPropWithEdit_BolValue"></a> BolValue

```csharp
bool BolValue { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="STCustomPropTypes_IST_CustomBooleanPropWithEdit_EditProp"></a> EditProp

```csharp
IST_CustomProp EditProp { get; }
```

#### Property Value

 [IST\_CustomProp](STCustomPropTypes.IST\_CustomProp.md)

### <a id="STCustomPropTypes_IST_CustomBooleanPropWithEdit_PropType"></a> PropType

```csharp
TCustomPropType PropType { get; }
```

#### Property Value

 [TCustomPropType](STCustomPropTypes.TCustomPropType.md)

