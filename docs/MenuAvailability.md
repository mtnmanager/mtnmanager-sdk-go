# MenuAvailability

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Days** | **[]int32** | Days the window starts on, 0-6 where 0 is Sunday (as in operating  hours). | 
**Start** | **string** | Start time, &#x60;HH:MM&#x60;, in the resort&#39;s timezone. | 
**End** | **string** | End time, &#x60;HH:MM&#x60;, in the resort&#39;s timezone. Earlier than &#x60;start&#x60; for  a window that runs past midnight (16:00 to 01:00). | 

## Methods

### NewMenuAvailability

`func NewMenuAvailability(days []int32, start string, end string, ) *MenuAvailability`

NewMenuAvailability instantiates a new MenuAvailability object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMenuAvailabilityWithDefaults

`func NewMenuAvailabilityWithDefaults() *MenuAvailability`

NewMenuAvailabilityWithDefaults instantiates a new MenuAvailability object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDays

`func (o *MenuAvailability) GetDays() []int32`

GetDays returns the Days field if non-nil, zero value otherwise.

### GetDaysOk

`func (o *MenuAvailability) GetDaysOk() (*[]int32, bool)`

GetDaysOk returns a tuple with the Days field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDays

`func (o *MenuAvailability) SetDays(v []int32)`

SetDays sets Days field to given value.


### GetStart

`func (o *MenuAvailability) GetStart() string`

GetStart returns the Start field if non-nil, zero value otherwise.

### GetStartOk

`func (o *MenuAvailability) GetStartOk() (*string, bool)`

GetStartOk returns a tuple with the Start field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStart

`func (o *MenuAvailability) SetStart(v string)`

SetStart sets Start field to given value.


### GetEnd

`func (o *MenuAvailability) GetEnd() string`

GetEnd returns the End field if non-nil, zero value otherwise.

### GetEndOk

`func (o *MenuAvailability) GetEndOk() (*string, bool)`

GetEndOk returns a tuple with the End field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnd

`func (o *MenuAvailability) SetEnd(v string)`

SetEnd sets End field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


