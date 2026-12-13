# MenuItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** |  | 
**Uuid** | **string** |  | 
**Name** | **string** |  | 
**Price** | Pointer to **NullableInt64** | Price in the currency&#39;s smallest unit (cents for USD). &#x60;null&#x60; for an  item without one (\&quot;market price\&quot;, or priced only by its variants). | [optional] 
**Variants** | [**[]MenuPriceVariant**](MenuPriceVariant.md) | Prices by size or measure. | 
**Dietary** | [**[]DietaryTag**](DietaryTag.md) | What the item is (vegetarian, gluten-free, …). | 
**DietaryOptions** | [**[]DietaryTag**](DietaryTag.md) | What the item can be made on request (\&quot;vegetarian option\&quot;). Never  repeats a tag in &#x60;dietary&#x60;. | 
**Allergens** | [**[]Allergen**](Allergen.md) | Allergens the item contains: the 14 the EU requires to be declared. | 
**Labels** | **[]string** | Free-form badges (\&quot;Local\&quot;, \&quot;New\&quot;), in the served language. | 
**ImageUrl** | Pointer to **NullableString** | Full public URL of the item&#39;s photo, if it has one. | [optional] 
**Featured** | **bool** | Highlighted on the menu (a house special). | 
**SoldOut** | **bool** | Not available right now. | 

## Methods

### NewMenuItem

`func NewMenuItem(description string, uuid string, name string, variants []MenuPriceVariant, dietary []DietaryTag, dietaryOptions []DietaryTag, allergens []Allergen, labels []string, featured bool, soldOut bool, ) *MenuItem`

NewMenuItem instantiates a new MenuItem object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMenuItemWithDefaults

`func NewMenuItemWithDefaults() *MenuItem`

NewMenuItemWithDefaults instantiates a new MenuItem object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *MenuItem) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *MenuItem) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *MenuItem) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetUuid

`func (o *MenuItem) GetUuid() string`

GetUuid returns the Uuid field if non-nil, zero value otherwise.

### GetUuidOk

`func (o *MenuItem) GetUuidOk() (*string, bool)`

GetUuidOk returns a tuple with the Uuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUuid

`func (o *MenuItem) SetUuid(v string)`

SetUuid sets Uuid field to given value.


### GetName

`func (o *MenuItem) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MenuItem) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MenuItem) SetName(v string)`

SetName sets Name field to given value.


### GetPrice

`func (o *MenuItem) GetPrice() int64`

GetPrice returns the Price field if non-nil, zero value otherwise.

### GetPriceOk

`func (o *MenuItem) GetPriceOk() (*int64, bool)`

GetPriceOk returns a tuple with the Price field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrice

`func (o *MenuItem) SetPrice(v int64)`

SetPrice sets Price field to given value.

### HasPrice

`func (o *MenuItem) HasPrice() bool`

HasPrice returns a boolean if a field has been set.

### SetPriceNil

`func (o *MenuItem) SetPriceNil(b bool)`

 SetPriceNil sets the value for Price to be an explicit nil

### UnsetPrice
`func (o *MenuItem) UnsetPrice()`

UnsetPrice ensures that no value is present for Price, not even an explicit nil
### GetVariants

`func (o *MenuItem) GetVariants() []MenuPriceVariant`

GetVariants returns the Variants field if non-nil, zero value otherwise.

### GetVariantsOk

`func (o *MenuItem) GetVariantsOk() (*[]MenuPriceVariant, bool)`

GetVariantsOk returns a tuple with the Variants field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariants

`func (o *MenuItem) SetVariants(v []MenuPriceVariant)`

SetVariants sets Variants field to given value.


### GetDietary

`func (o *MenuItem) GetDietary() []DietaryTag`

GetDietary returns the Dietary field if non-nil, zero value otherwise.

### GetDietaryOk

`func (o *MenuItem) GetDietaryOk() (*[]DietaryTag, bool)`

GetDietaryOk returns a tuple with the Dietary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDietary

`func (o *MenuItem) SetDietary(v []DietaryTag)`

SetDietary sets Dietary field to given value.


### GetDietaryOptions

`func (o *MenuItem) GetDietaryOptions() []DietaryTag`

GetDietaryOptions returns the DietaryOptions field if non-nil, zero value otherwise.

### GetDietaryOptionsOk

`func (o *MenuItem) GetDietaryOptionsOk() (*[]DietaryTag, bool)`

GetDietaryOptionsOk returns a tuple with the DietaryOptions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDietaryOptions

`func (o *MenuItem) SetDietaryOptions(v []DietaryTag)`

SetDietaryOptions sets DietaryOptions field to given value.


### GetAllergens

`func (o *MenuItem) GetAllergens() []Allergen`

GetAllergens returns the Allergens field if non-nil, zero value otherwise.

### GetAllergensOk

`func (o *MenuItem) GetAllergensOk() (*[]Allergen, bool)`

GetAllergensOk returns a tuple with the Allergens field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllergens

`func (o *MenuItem) SetAllergens(v []Allergen)`

SetAllergens sets Allergens field to given value.


### GetLabels

`func (o *MenuItem) GetLabels() []string`

GetLabels returns the Labels field if non-nil, zero value otherwise.

### GetLabelsOk

`func (o *MenuItem) GetLabelsOk() (*[]string, bool)`

GetLabelsOk returns a tuple with the Labels field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabels

`func (o *MenuItem) SetLabels(v []string)`

SetLabels sets Labels field to given value.


### GetImageUrl

`func (o *MenuItem) GetImageUrl() string`

GetImageUrl returns the ImageUrl field if non-nil, zero value otherwise.

### GetImageUrlOk

`func (o *MenuItem) GetImageUrlOk() (*string, bool)`

GetImageUrlOk returns a tuple with the ImageUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImageUrl

`func (o *MenuItem) SetImageUrl(v string)`

SetImageUrl sets ImageUrl field to given value.

### HasImageUrl

`func (o *MenuItem) HasImageUrl() bool`

HasImageUrl returns a boolean if a field has been set.

### SetImageUrlNil

`func (o *MenuItem) SetImageUrlNil(b bool)`

 SetImageUrlNil sets the value for ImageUrl to be an explicit nil

### UnsetImageUrl
`func (o *MenuItem) UnsetImageUrl()`

UnsetImageUrl ensures that no value is present for ImageUrl, not even an explicit nil
### GetFeatured

`func (o *MenuItem) GetFeatured() bool`

GetFeatured returns the Featured field if non-nil, zero value otherwise.

### GetFeaturedOk

`func (o *MenuItem) GetFeaturedOk() (*bool, bool)`

GetFeaturedOk returns a tuple with the Featured field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeatured

`func (o *MenuItem) SetFeatured(v bool)`

SetFeatured sets Featured field to given value.


### GetSoldOut

`func (o *MenuItem) GetSoldOut() bool`

GetSoldOut returns the SoldOut field if non-nil, zero value otherwise.

### GetSoldOutOk

`func (o *MenuItem) GetSoldOutOk() (*bool, bool)`

GetSoldOutOk returns a tuple with the SoldOut field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSoldOut

`func (o *MenuItem) SetSoldOut(v bool)`

SetSoldOut sets SoldOut field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


