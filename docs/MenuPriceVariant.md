# MenuPriceVariant

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Label** | **string** | The variant&#39;s label (\&quot;Glass\&quot;, \&quot;Bottle\&quot;). | 
**Price** | **int64** | Price in the currency&#39;s smallest unit (cents for USD). | 

## Methods

### NewMenuPriceVariant

`func NewMenuPriceVariant(label string, price int64, ) *MenuPriceVariant`

NewMenuPriceVariant instantiates a new MenuPriceVariant object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMenuPriceVariantWithDefaults

`func NewMenuPriceVariantWithDefaults() *MenuPriceVariant`

NewMenuPriceVariantWithDefaults instantiates a new MenuPriceVariant object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLabel

`func (o *MenuPriceVariant) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *MenuPriceVariant) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *MenuPriceVariant) SetLabel(v string)`

SetLabel sets Label field to given value.


### GetPrice

`func (o *MenuPriceVariant) GetPrice() int64`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *MenuPriceVariant) GetPriceOk() (*int64, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *MenuPriceVariant) SetPrice(v int64)`

SetPrice sets Price field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


