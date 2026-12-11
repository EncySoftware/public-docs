# <a id="CAMAPI_DotnetHelper_Feature25D"></a> Namespace CAMAPI.DotnetHelper.Feature25D

### Classes

 [Feature25DHelper](CAMAPI.DotnetHelper.Feature25D.Feature25DHelper.md)

Helper methods for features of SCAD drawings (CAMAPI.Feature25D): [ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md) (FeatureType
caft25DOutline..caft25DTurned; its shape and turned surfaces — GetRectangle, GetSlot, GetTurned),
[ICamApi25DPart](CAMAPI.Feature25D.ICamApi25DPart.md) (caft25DPart) and their parts — levels,
loops, surfaces of a turned feature, annotations with their binding (the annotation itself — PmiHelper and the other
Pmi helpers). Geometry is in the feature LCS ([Lcs(ComWrapper\<ICamApiFeature\>)](CAMAPI.DotnetHelper.FeatureHelper.md#CAMAPI_DotnetHelper_FeatureHelper_Lcs_CAMAPI_DotnetHelper_ComWrapper_CAMAPI_FeatureFinder_ICamApiFeature__)), project units, angles in degrees;
conventions — see [ICamApi25DFeature](CAMAPI.Feature25D.ICamApi25DFeature.md). Strings are never null (empty when absent);
an absent object is a wrapper with <code>.IsNull</code>. Generated from CAMAPI.Feature25D.idl.

