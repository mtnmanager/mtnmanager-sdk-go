# AmenityMenuSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Uuid** | **string** | The menu&#39;s uuid, as in &#x60;GET /api/v1/report/amenities/menus&#x60;. | 
**Name** | **string** | The menu&#39;s name in the language that best matches the request&#39;s  &#x60;Accept-Language&#x60; (chosen as for the full menu). | 
**Kind** | [**MenuKind**](MenuKind.md) | &#x60;structured&#x60; (sections of items) or &#x60;pdf&#x60;. | 
**PdfUrl** | Pointer to **NullableString** | A PDF menu&#39;s file, in the served language or else the menu&#39;s primary  language. &#x60;null&#x60; for a structured menu, or a PDF menu with no file yet. | [optional] 

## Methods

### NewAmenityMenuSummary

`func NewAmenityMenuSummary(uuid string, name string, kind MenuKind, ) *AmenityMenuSummary`

NewAmenityMenuSummary instantiates a new AmenityMenuSummary object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAmenityMenuSummaryWithDefaults

`func NewAmenityMenuSummaryWithDefaults() *AmenityMenuSummary`

NewAmenityMenuSummaryWithDefaults instantiates a new AmenityMenuSummary object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUuid

`func (o *AmenityMenuSummary) GetUuid() string`

GetUuid returns the Uuid field if non-nil, zero value otherwise.

### GetUuidOk

`func (o *AmenityMenuSummary) GetUuidOk() (*string, bool)`

GetUuidOk returns a tuple with the Uuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUuid

`func (o *AmenityMenuSummary) SetUuid(v string)`

SetUuid sets Uuid field to given value.


### GetName

`func (o *AmenityMenuSummary) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AmenityMenuSummary) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AmenityMenuSummary) SetName(v string)`

SetName sets Name field to given value.


### GetKind

`func (o *AmenityMenuSummary) GetKind() MenuKind`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *AmenityMenuSummary) GetKindOk() (*MenuKind, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *AmenityMenuSummary) SetKind(v MenuKind)`

SetKind sets Kind field to given value.


### GetPdfUrl

`func (o *AmenityMenuSummary) GetPdfUrl() string`

GetPdfUrl returns the PdfUrl field if non-nil, zero value otherwise.

### GetPdfUrlOk

`func (o *AmenityMenuSummary) GetPdfUrlOk() (*string, bool)`

GetPdfUrlOk returns a tuple with the PdfUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPdfUrl

`func (o *AmenityMenuSummary) SetPdfUrl(v string)`

SetPdfUrl sets PdfUrl field to given value.

### HasPdfUrl

`func (o *AmenityMenuSummary) HasPdfUrl() bool`

HasPdfUrl returns a boolean if a field has been set.

### SetPdfUrlNil

`func (o *AmenityMenuSummary) SetPdfUrlNil(b bool)`

 SetPdfUrlNil sets the value for PdfUrl to be an explicit nil

### UnsetPdfUrl
`func (o *AmenityMenuSummary) UnsetPdfUrl()`

UnsetPdfUrl ensures that no value is present for PdfUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


