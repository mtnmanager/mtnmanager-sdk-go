# LiftSchedule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Uuid** | **string** | Lift UUID | 
**Name** | **string** | Lift name | 
**Number** | Pointer to **NullableInt32** | Optional lift number. | [optional] 
**LiftType** | [**LiftType**](LiftType.md) | Type of lift. | 
**Schedules** | [**[]Schedule**](Schedule.md) | Operating schedules for this lift | 

## Methods

### NewLiftSchedule

`func NewLiftSchedule(uuid string, name string, liftType LiftType, schedules []Schedule, ) *LiftSchedule`

NewLiftSchedule instantiates a new LiftSchedule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLiftScheduleWithDefaults

`func NewLiftScheduleWithDefaults() *LiftSchedule`

NewLiftScheduleWithDefaults instantiates a new LiftSchedule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUuid

`func (o *LiftSchedule) GetUuid() string`

GetUuid returns the Uuid field if non-nil, zero value otherwise.

### GetUuidOk

`func (o *LiftSchedule) GetUuidOk() (*string, bool)`

GetUuidOk returns a tuple with the Uuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUuid

`func (o *LiftSchedule) SetUuid(v string)`

SetUuid sets Uuid field to given value.


### GetName

`func (o *LiftSchedule) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *LiftSchedule) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *LiftSchedule) SetName(v string)`

SetName sets Name field to given value.


### GetNumber

`func (o *LiftSchedule) GetNumber() int32`

GetNumber returns the Number field if non-nil, zero value otherwise.

### GetNumberOk

`func (o *LiftSchedule) GetNumberOk() (*int32, bool)`

GetNumberOk returns a tuple with the Number field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNumber

`func (o *LiftSchedule) SetNumber(v int32)`

SetNumber sets Number field to given value.

### HasNumber

`func (o *LiftSchedule) HasNumber() bool`

HasNumber returns a boolean if a field has been set.

### SetNumberNil

`func (o *LiftSchedule) SetNumberNil(b bool)`

 SetNumberNil sets the value for Number to be an explicit nil

### UnsetNumber
`func (o *LiftSchedule) UnsetNumber()`

UnsetNumber ensures that no value is present for Number, not even an explicit nil
### GetLiftType

`func (o *LiftSchedule) GetLiftType() LiftType`

GetLiftType returns the LiftType field if non-nil, zero value otherwise.

### GetLiftTypeOk

`func (o *LiftSchedule) GetLiftTypeOk() (*LiftType, bool)`

GetLiftTypeOk returns a tuple with the LiftType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLiftType

`func (o *LiftSchedule) SetLiftType(v LiftType)`

SetLiftType sets LiftType field to given value.


### GetSchedules

`func (o *LiftSchedule) GetSchedules() []Schedule`

GetSchedules returns the Schedules field if non-nil, zero value otherwise.

### GetSchedulesOk

`func (o *LiftSchedule) GetSchedulesOk() (*[]Schedule, bool)`

GetSchedulesOk returns a tuple with the Schedules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchedules

`func (o *LiftSchedule) SetSchedules(v []Schedule)`

SetSchedules sets Schedules field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


