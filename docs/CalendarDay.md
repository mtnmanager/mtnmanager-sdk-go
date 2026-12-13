# CalendarDay

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Date** | **string** | Calendar date (YYYY-MM-DD). | 
**DayOfWeek** | [**DayOfWeek**](DayOfWeek.md) | Day of the week. | 
**IsOpen** | **bool** | Whether the resort is open on this day. | 
**OpensAt** | Pointer to **NullableString** | Opening time in 24-hour format (HH:MM), in resort&#39;s local timezone.  &#x60;null&#x60; if closed on this day. | [optional] 
**ClosesAt** | Pointer to **NullableString** | Closing time in 24-hour format (HH:MM), in resort&#39;s local timezone.  &#x60;null&#x60; if closed on this day. | [optional] 
**ClosureReason** | Pointer to [**NullableClosureReason**](ClosureReason.md) | Optional reason code for closure. | [optional] 
**Amenities** | Pointer to [**[]AmenityCalendarEntry**](AmenityCalendarEntry.md) | Per-amenity hours for this day. Only included when amenity hours are configured. | [optional] 
**Lifts** | Pointer to [**[]LiftCalendarEntry**](LiftCalendarEntry.md) | Per-lift hours for this day. Only included when lift hours are configured. | [optional] 

## Methods

### NewCalendarDay

`func NewCalendarDay(date string, dayOfWeek DayOfWeek, isOpen bool, ) *CalendarDay`

NewCalendarDay instantiates a new CalendarDay object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCalendarDayWithDefaults

`func NewCalendarDayWithDefaults() *CalendarDay`

NewCalendarDayWithDefaults instantiates a new CalendarDay object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDate

`func (o *CalendarDay) GetDate() string`

GetDate returns the Date field if non-nil, zero value otherwise.

### GetDateOk

`func (o *CalendarDay) GetDateOk() (*string, bool)`

GetDateOk returns a tuple with the Date field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDate

`func (o *CalendarDay) SetDate(v string)`

SetDate sets Date field to given value.


### GetDayOfWeek

`func (o *CalendarDay) GetDayOfWeek() DayOfWeek`

GetDayOfWeek returns the DayOfWeek field if non-nil, zero value otherwise.

### GetDayOfWeekOk

`func (o *CalendarDay) GetDayOfWeekOk() (*DayOfWeek, bool)`

GetDayOfWeekOk returns a tuple with the DayOfWeek field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDayOfWeek

`func (o *CalendarDay) SetDayOfWeek(v DayOfWeek)`

SetDayOfWeek sets DayOfWeek field to given value.


### GetIsOpen

`func (o *CalendarDay) GetIsOpen() bool`

GetIsOpen returns the IsOpen field if non-nil, zero value otherwise.

### GetIsOpenOk

`func (o *CalendarDay) GetIsOpenOk() (*bool, bool)`

GetIsOpenOk returns a tuple with the IsOpen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsOpen

`func (o *CalendarDay) SetIsOpen(v bool)`

SetIsOpen sets IsOpen field to given value.


### GetOpensAt

`func (o *CalendarDay) GetOpensAt() string`

GetOpensAt returns the OpensAt field if non-nil, zero value otherwise.

### GetOpensAtOk

`func (o *CalendarDay) GetOpensAtOk() (*string, bool)`

GetOpensAtOk returns a tuple with the OpensAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOpensAt

`func (o *CalendarDay) SetOpensAt(v string)`

SetOpensAt sets OpensAt field to given value.

### HasOpensAt

`func (o *CalendarDay) HasOpensAt() bool`

HasOpensAt returns a boolean if a field has been set.

### SetOpensAtNil

`func (o *CalendarDay) SetOpensAtNil(b bool)`

 SetOpensAtNil sets the value for OpensAt to be an explicit nil

### UnsetOpensAt
`func (o *CalendarDay) UnsetOpensAt()`

UnsetOpensAt ensures that no value is present for OpensAt, not even an explicit nil
### GetClosesAt

`func (o *CalendarDay) GetClosesAt() string`

GetClosesAt returns the ClosesAt field if non-nil, zero value otherwise.

### GetClosesAtOk

`func (o *CalendarDay) GetClosesAtOk() (*string, bool)`

GetClosesAtOk returns a tuple with the ClosesAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClosesAt

`func (o *CalendarDay) SetClosesAt(v string)`

SetClosesAt sets ClosesAt field to given value.

### HasClosesAt

`func (o *CalendarDay) HasClosesAt() bool`

HasClosesAt returns a boolean if a field has been set.

### SetClosesAtNil

`func (o *CalendarDay) SetClosesAtNil(b bool)`

 SetClosesAtNil sets the value for ClosesAt to be an explicit nil

### UnsetClosesAt
`func (o *CalendarDay) UnsetClosesAt()`

UnsetClosesAt ensures that no value is present for ClosesAt, not even an explicit nil
### GetClosureReason

`func (o *CalendarDay) GetClosureReason() ClosureReason`

GetClosureReason returns the ClosureReason field if non-nil, zero value otherwise.

### GetClosureReasonOk

`func (o *CalendarDay) GetClosureReasonOk() (*ClosureReason, bool)`

GetClosureReasonOk returns a tuple with the ClosureReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClosureReason

`func (o *CalendarDay) SetClosureReason(v ClosureReason)`

SetClosureReason sets ClosureReason field to given value.

### HasClosureReason

`func (o *CalendarDay) HasClosureReason() bool`

HasClosureReason returns a boolean if a field has been set.

### SetClosureReasonNil

`func (o *CalendarDay) SetClosureReasonNil(b bool)`

 SetClosureReasonNil sets the value for ClosureReason to be an explicit nil

### UnsetClosureReason
`func (o *CalendarDay) UnsetClosureReason()`

UnsetClosureReason ensures that no value is present for ClosureReason, not even an explicit nil
### GetAmenities

`func (o *CalendarDay) GetAmenities() []AmenityCalendarEntry`

GetAmenities returns the Amenities field if non-nil, zero value otherwise.

### GetAmenitiesOk

`func (o *CalendarDay) GetAmenitiesOk() (*[]AmenityCalendarEntry, bool)`

GetAmenitiesOk returns a tuple with the Amenities field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmenities

`func (o *CalendarDay) SetAmenities(v []AmenityCalendarEntry)`

SetAmenities sets Amenities field to given value.

### HasAmenities

`func (o *CalendarDay) HasAmenities() bool`

HasAmenities returns a boolean if a field has been set.

### GetLifts

`func (o *CalendarDay) GetLifts() []LiftCalendarEntry`

GetLifts returns the Lifts field if non-nil, zero value otherwise.

### GetLiftsOk

`func (o *CalendarDay) GetLiftsOk() (*[]LiftCalendarEntry, bool)`

GetLiftsOk returns a tuple with the Lifts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLifts

`func (o *CalendarDay) SetLifts(v []LiftCalendarEntry)`

SetLifts sets Lifts field to given value.

### HasLifts

`func (o *CalendarDay) HasLifts() bool`

HasLifts returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


