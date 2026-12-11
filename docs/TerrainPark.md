# TerrainPark

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Uuid** | **string** | Unique identifier for the terrain park. | 
**Name** | **string** | Display name of the terrain park. | 
**Slug** | **string** | URL-friendly name of the terrain park. | 
**Number** | Pointer to **NullableInt32** | Optional terrain park number. | [optional] 
**Status** | [**TerrainParkStatus**](TerrainParkStatus.md) | Current operational status (open, closed, on_hold, or unknown). | 
**LastGroomed** | Pointer to **NullableTime** | When the terrain park was last groomed.  &#x60;null&#x60; if not groomed this season (since the snow year began: Aug 1, or  Jan 1 in the southern hemisphere), if the terrain park is closed, or if  the terrain park grooming feature is disabled. | [optional] 
**GroomedToday** | **bool** | Whether the terrain park has been groomed since the resort last closed  (or, for a resort with no operating hours set, within the last 24 hours). | 
**SnowSinceGroomedCm** | Pointer to **NullableInt32** | New snow (cm) reported since &#x60;last_groomed&#x60;. Absent unless the park  was groomed within the last 24 hours and the resort keeps a snow report. | [optional] 
**SnowSinceGroomedIn** | Pointer to **NullableInt32** | New snow (inches) reported since &#x60;last_groomed&#x60;; see  &#x60;snow_since_groomed_cm&#x60;. | [optional] 
**ConditionNotes** | **string** | Notes about current conditions in this terrain park. | 
**AreaUuid** | Pointer to **NullableString** | UUID of the area this terrain park belongs to, if assigned. | [optional] 
**AreaName** | Pointer to **NullableString** | Name of the area this terrain park belongs to, if assigned. | [optional] 
**AreaDisplayOrder** | Pointer to **NullableInt32** | Display order of the area this terrain park belongs to, if assigned, for sorting purposes. | [optional] 
**Features** | [**[]TerrainParkFeature**](TerrainParkFeature.md) | Features within this terrain park (jumps, boxes, rails, etc.). | 
**UpdatedAt** | **time.Time** | When this terrain park or any of its features was last updated. | 
**Lifts** | Pointer to [**[]LinkedLift**](LinkedLift.md) | The lifts that give access to this terrain park, in lift display order.  Empty when none are set. | [optional] [default to {}]
**Images** | Pointer to [**[]EntityImage**](EntityImage.md) | Images attached to this terrain park, ordered for display. Each includes  a ThumbHash for rendering a blurred placeholder while the image loads. | [optional] [default to {}]

## Methods

### NewTerrainPark

`func NewTerrainPark(uuid string, name string, slug string, status TerrainParkStatus, groomedToday bool, conditionNotes string, features []TerrainParkFeature, updatedAt time.Time, ) *TerrainPark`

NewTerrainPark instantiates a new TerrainPark object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTerrainParkWithDefaults

`func NewTerrainParkWithDefaults() *TerrainPark`

NewTerrainParkWithDefaults instantiates a new TerrainPark object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUuid

`func (o *TerrainPark) GetUuid() string`

GetUuid returns the Uuid field if non-nil, zero value otherwise.

### GetUuidOk

`func (o *TerrainPark) GetUuidOk() (*string, bool)`

GetUuidOk returns a tuple with the Uuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUuid

`func (o *TerrainPark) SetUuid(v string)`

SetUuid sets Uuid field to given value.


### GetName

`func (o *TerrainPark) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *TerrainPark) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *TerrainPark) SetName(v string)`

SetName sets Name field to given value.


### GetSlug

`func (o *TerrainPark) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *TerrainPark) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *TerrainPark) SetSlug(v string)`

SetSlug sets Slug field to given value.


### GetNumber

`func (o *TerrainPark) GetNumber() int32`

GetNumber returns the Number field if non-nil, zero value otherwise.

### GetNumberOk

`func (o *TerrainPark) GetNumberOk() (*int32, bool)`

GetNumberOk returns a tuple with the Number field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumber

`func (o *TerrainPark) SetNumber(v int32)`

SetNumber sets Number field to given value.

### HasNumber

`func (o *TerrainPark) HasNumber() bool`

HasNumber returns a boolean if a field has been set.

### SetNumberNil

`func (o *TerrainPark) SetNumberNil(b bool)`

 SetNumberNil sets the value for Number to be an explicit nil

### UnsetNumber
`func (o *TerrainPark) UnsetNumber()`

UnsetNumber ensures that no value is present for Number, not even an explicit nil
### GetStatus

`func (o *TerrainPark) GetStatus() TerrainParkStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *TerrainPark) GetStatusOk() (*TerrainParkStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *TerrainPark) SetStatus(v TerrainParkStatus)`

SetStatus sets Status field to given value.


### GetLastGroomed

`func (o *TerrainPark) GetLastGroomed() time.Time`

GetLastGroomed returns the LastGroomed field if non-nil, zero value otherwise.

### GetLastGroomedOk

`func (o *TerrainPark) GetLastGroomedOk() (*time.Time, bool)`

GetLastGroomedOk returns a tuple with the LastGroomed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastGroomed

`func (o *TerrainPark) SetLastGroomed(v time.Time)`

SetLastGroomed sets LastGroomed field to given value.

### HasLastGroomed

`func (o *TerrainPark) HasLastGroomed() bool`

HasLastGroomed returns a boolean if a field has been set.

### SetLastGroomedNil

`func (o *TerrainPark) SetLastGroomedNil(b bool)`

 SetLastGroomedNil sets the value for LastGroomed to be an explicit nil

### UnsetLastGroomed
`func (o *TerrainPark) UnsetLastGroomed()`

UnsetLastGroomed ensures that no value is present for LastGroomed, not even an explicit nil
### GetGroomedToday

`func (o *TerrainPark) GetGroomedToday() bool`

GetGroomedToday returns the GroomedToday field if non-nil, zero value otherwise.

### GetGroomedTodayOk

`func (o *TerrainPark) GetGroomedTodayOk() (*bool, bool)`

GetGroomedTodayOk returns a tuple with the GroomedToday field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroomedToday

`func (o *TerrainPark) SetGroomedToday(v bool)`

SetGroomedToday sets GroomedToday field to given value.


### GetSnowSinceGroomedCm

`func (o *TerrainPark) GetSnowSinceGroomedCm() int32`

GetSnowSinceGroomedCm returns the SnowSinceGroomedCm field if non-nil, zero value otherwise.

### GetSnowSinceGroomedCmOk

`func (o *TerrainPark) GetSnowSinceGroomedCmOk() (*int32, bool)`

GetSnowSinceGroomedCmOk returns a tuple with the SnowSinceGroomedCm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnowSinceGroomedCm

`func (o *TerrainPark) SetSnowSinceGroomedCm(v int32)`

SetSnowSinceGroomedCm sets SnowSinceGroomedCm field to given value.

### HasSnowSinceGroomedCm

`func (o *TerrainPark) HasSnowSinceGroomedCm() bool`

HasSnowSinceGroomedCm returns a boolean if a field has been set.

### SetSnowSinceGroomedCmNil

`func (o *TerrainPark) SetSnowSinceGroomedCmNil(b bool)`

 SetSnowSinceGroomedCmNil sets the value for SnowSinceGroomedCm to be an explicit nil

### UnsetSnowSinceGroomedCm
`func (o *TerrainPark) UnsetSnowSinceGroomedCm()`

UnsetSnowSinceGroomedCm ensures that no value is present for SnowSinceGroomedCm, not even an explicit nil
### GetSnowSinceGroomedIn

`func (o *TerrainPark) GetSnowSinceGroomedIn() int32`

GetSnowSinceGroomedIn returns the SnowSinceGroomedIn field if non-nil, zero value otherwise.

### GetSnowSinceGroomedInOk

`func (o *TerrainPark) GetSnowSinceGroomedInOk() (*int32, bool)`

GetSnowSinceGroomedInOk returns a tuple with the SnowSinceGroomedIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSnowSinceGroomedIn

`func (o *TerrainPark) SetSnowSinceGroomedIn(v int32)`

SetSnowSinceGroomedIn sets SnowSinceGroomedIn field to given value.

### HasSnowSinceGroomedIn

`func (o *TerrainPark) HasSnowSinceGroomedIn() bool`

HasSnowSinceGroomedIn returns a boolean if a field has been set.

### SetSnowSinceGroomedInNil

`func (o *TerrainPark) SetSnowSinceGroomedInNil(b bool)`

 SetSnowSinceGroomedInNil sets the value for SnowSinceGroomedIn to be an explicit nil

### UnsetSnowSinceGroomedIn
`func (o *TerrainPark) UnsetSnowSinceGroomedIn()`

UnsetSnowSinceGroomedIn ensures that no value is present for SnowSinceGroomedIn, not even an explicit nil
### GetConditionNotes

`func (o *TerrainPark) GetConditionNotes() string`

GetConditionNotes returns the ConditionNotes field if non-nil, zero value otherwise.

### GetConditionNotesOk

`func (o *TerrainPark) GetConditionNotesOk() (*string, bool)`

GetConditionNotesOk returns a tuple with the ConditionNotes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConditionNotes

`func (o *TerrainPark) SetConditionNotes(v string)`

SetConditionNotes sets ConditionNotes field to given value.


### GetAreaUuid

`func (o *TerrainPark) GetAreaUuid() string`

GetAreaUuid returns the AreaUuid field if non-nil, zero value otherwise.

### GetAreaUuidOk

`func (o *TerrainPark) GetAreaUuidOk() (*string, bool)`

GetAreaUuidOk returns a tuple with the AreaUuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAreaUuid

`func (o *TerrainPark) SetAreaUuid(v string)`

SetAreaUuid sets AreaUuid field to given value.

### HasAreaUuid

`func (o *TerrainPark) HasAreaUuid() bool`

HasAreaUuid returns a boolean if a field has been set.

### SetAreaUuidNil

`func (o *TerrainPark) SetAreaUuidNil(b bool)`

 SetAreaUuidNil sets the value for AreaUuid to be an explicit nil

### UnsetAreaUuid
`func (o *TerrainPark) UnsetAreaUuid()`

UnsetAreaUuid ensures that no value is present for AreaUuid, not even an explicit nil
### GetAreaName

`func (o *TerrainPark) GetAreaName() string`

GetAreaName returns the AreaName field if non-nil, zero value otherwise.

### GetAreaNameOk

`func (o *TerrainPark) GetAreaNameOk() (*string, bool)`

GetAreaNameOk returns a tuple with the AreaName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAreaName

`func (o *TerrainPark) SetAreaName(v string)`

SetAreaName sets AreaName field to given value.

### HasAreaName

`func (o *TerrainPark) HasAreaName() bool`

HasAreaName returns a boolean if a field has been set.

### SetAreaNameNil

`func (o *TerrainPark) SetAreaNameNil(b bool)`

 SetAreaNameNil sets the value for AreaName to be an explicit nil

### UnsetAreaName
`func (o *TerrainPark) UnsetAreaName()`

UnsetAreaName ensures that no value is present for AreaName, not even an explicit nil
### GetAreaDisplayOrder

`func (o *TerrainPark) GetAreaDisplayOrder() int32`

GetAreaDisplayOrder returns the AreaDisplayOrder field if non-nil, zero value otherwise.

### GetAreaDisplayOrderOk

`func (o *TerrainPark) GetAreaDisplayOrderOk() (*int32, bool)`

GetAreaDisplayOrderOk returns a tuple with the AreaDisplayOrder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAreaDisplayOrder

`func (o *TerrainPark) SetAreaDisplayOrder(v int32)`

SetAreaDisplayOrder sets AreaDisplayOrder field to given value.

### HasAreaDisplayOrder

`func (o *TerrainPark) HasAreaDisplayOrder() bool`

HasAreaDisplayOrder returns a boolean if a field has been set.

### SetAreaDisplayOrderNil

`func (o *TerrainPark) SetAreaDisplayOrderNil(b bool)`

 SetAreaDisplayOrderNil sets the value for AreaDisplayOrder to be an explicit nil

### UnsetAreaDisplayOrder
`func (o *TerrainPark) UnsetAreaDisplayOrder()`

UnsetAreaDisplayOrder ensures that no value is present for AreaDisplayOrder, not even an explicit nil
### GetFeatures

`func (o *TerrainPark) GetFeatures() []TerrainParkFeature`

GetFeatures returns the Features field if non-nil, zero value otherwise.

### GetFeaturesOk

`func (o *TerrainPark) GetFeaturesOk() (*[]TerrainParkFeature, bool)`

GetFeaturesOk returns a tuple with the Features field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeatures

`func (o *TerrainPark) SetFeatures(v []TerrainParkFeature)`

SetFeatures sets Features field to given value.


### GetUpdatedAt

`func (o *TerrainPark) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *TerrainPark) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *TerrainPark) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetLifts

`func (o *TerrainPark) GetLifts() []LinkedLift`

GetLifts returns the Lifts field if non-nil, zero value otherwise.

### GetLiftsOk

`func (o *TerrainPark) GetLiftsOk() (*[]LinkedLift, bool)`

GetLiftsOk returns a tuple with the Lifts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLifts

`func (o *TerrainPark) SetLifts(v []LinkedLift)`

SetLifts sets Lifts field to given value.

### HasLifts

`func (o *TerrainPark) HasLifts() bool`

HasLifts returns a boolean if a field has been set.

### GetImages

`func (o *TerrainPark) GetImages() []EntityImage`

GetImages returns the Images field if non-nil, zero value otherwise.

### GetImagesOk

`func (o *TerrainPark) GetImagesOk() (*[]EntityImage, bool)`

GetImagesOk returns a tuple with the Images field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImages

`func (o *TerrainPark) SetImages(v []EntityImage)`

SetImages sets Images field to given value.

### HasImages

`func (o *TerrainPark) HasImages() bool`

HasImages returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


