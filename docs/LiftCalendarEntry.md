# LiftCalendarEntry

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Uuid** | **string** | Lift UUID. | 
**Name** | **string** | Lift name. | 
**Number** | Pointer to **NullableInt32** | Optional lift number. | [optional] 
**LiftType** | [**LiftType**](LiftType.md) | Type of lift. | 
**OpensAt** | Pointer to **NullableString** | Opening time in 24-hour format (HH:MM), in resort&#39;s local timezone.  &#x60;null&#x60; if this lift is closed on this day. | [optional] 
**ClosesAt** | Pointer to **NullableString** | Closing time in 24-hour format (HH:MM), in resort&#39;s local timezone.  &#x60;null&#x60; if this lift is closed on this day. | [optional] 

## Methods

### NewLiftCalendarEntry

`func NewLiftCalendarEntry(uuid string, name string, liftType LiftType, ) *LiftCalendarEntry`

NewLiftCalendarEntry instantiates a new LiftCalendarEntry object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLiftCalendarEntryWithDefaults

`func NewLiftCalendarEntryWithDefaults() *LiftCalendarEntry`

NewLiftCalendarEntryWithDefaults instantiates a new LiftCalendarEntry object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUuid

`func (o *LiftCalendarEntry) GetUuid() string`

GetUuid returns the Uuid field if non-nil, zero value otherwise.

### GetUuidOk

`func (o *LiftCalendarEntry) GetUuidOk() (*string, bool)`

GetUuidOk returns a tuple with the Uuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUuid

`func (o *LiftCalendarEntry) SetUuid(v string)`

SetUuid sets Uuid field to given value.


### GetName

`func (o *LiftCalendarEntry) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *LiftCalendarEntry) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *LiftCalendarEntry) SetName(v string)`

SetName sets Name field to given value.


### GetNumber

`func (o *LiftCalendarEntry) GetNumber() int32`

GetNumber returns the Number field if non-nil, zero value otherwise.

### GetNumberOk

`func (o *LiftCalendarEntry) GetNumberOk() (*int32, bool)`

GetNumberOk returns a tuple with the Number field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumber

`func (o *LiftCalendarEntry) SetNumber(v int32)`

SetNumber sets Number field to given value.

### HasNumber

`func (o *LiftCalendarEntry) HasNumber() bool`

HasNumber returns a boolean if a field has been set.

### SetNumberNil

`func (o *LiftCalendarEntry) SetNumberNil(b bool)`

 SetNumberNil sets the value for Number to be an explicit nil

### UnsetNumber
`func (o *LiftCalendarEntry) UnsetNumber()`

UnsetNumber ensures that no value is present for Number, not even an explicit nil
### GetLiftType

`func (o *LiftCalendarEntry) GetLiftType() LiftType`

GetLiftType returns the LiftType field if non-nil, zero value otherwise.

### GetLiftTypeOk

`func (o *LiftCalendarEntry) GetLiftTypeOk() (*LiftType, bool)`

GetLiftTypeOk returns a tuple with the LiftType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLiftType

`func (o *LiftCalendarEntry) SetLiftType(v LiftType)`

SetLiftType sets LiftType field to given value.


### GetOpensAt

`func (o *LiftCalendarEntry) GetOpensAt() string`

GetOpensAt returns the OpensAt field if non-nil, zero value otherwise.

### GetOpensAtOk

`func (o *LiftCalendarEntry) GetOpensAtOk() (*string, bool)`

GetOpensAtOk returns a tuple with the OpensAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOpensAt

`func (o *LiftCalendarEntry) SetOpensAt(v string)`

SetOpensAt sets OpensAt field to given value.

### HasOpensAt

`func (o *LiftCalendarEntry) HasOpensAt() bool`

HasOpensAt returns a boolean if a field has been set.

### SetOpensAtNil

`func (o *LiftCalendarEntry) SetOpensAtNil(b bool)`

 SetOpensAtNil sets the value for OpensAt to be an explicit nil

### UnsetOpensAt
`func (o *LiftCalendarEntry) UnsetOpensAt()`

UnsetOpensAt ensures that no value is present for OpensAt, not even an explicit nil
### GetClosesAt

`func (o *LiftCalendarEntry) GetClosesAt() string`

GetClosesAt returns the ClosesAt field if non-nil, zero value otherwise.

### GetClosesAtOk

`func (o *LiftCalendarEntry) GetClosesAtOk() (*string, bool)`

GetClosesAtOk returns a tuple with the ClosesAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClosesAt

`func (o *LiftCalendarEntry) SetClosesAt(v string)`

SetClosesAt sets ClosesAt field to given value.

### HasClosesAt

`func (o *LiftCalendarEntry) HasClosesAt() bool`

HasClosesAt returns a boolean if a field has been set.

### SetClosesAtNil

`func (o *LiftCalendarEntry) SetClosesAtNil(b bool)`

 SetClosesAtNil sets the value for ClosesAt to be an explicit nil

### UnsetClosesAt
`func (o *LiftCalendarEntry) UnsetClosesAt()`

UnsetClosesAt ensures that no value is present for ClosesAt, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


