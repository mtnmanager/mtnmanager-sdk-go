# Menu

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** |  | 
**Uuid** | **string** |  | 
**AmenityUuid** | **string** | The amenity serving the menu. | 
**AmenitySlug** | **string** |  | 
**AmenityName** | **string** |  | 
**Kind** | [**MenuKind**](MenuKind.md) | &#x60;structured&#x60; (sections of items) or &#x60;pdf&#x60; (see &#x60;pdf&#x60;). | 
**Language** | [**Language**](Language.md) | The language the menu is served in: the best match for the request&#39;s  &#x60;Accept-Language&#x60; among the menu&#39;s languages, else the resort&#39;s  default language, else the menu&#39;s primary language. A field not  translated into it is given in the primary language. | 
**Languages** | [**[]Language**](Language.md) | Every language the menu is written in, primary first. | 
**Name** | **string** |  | 
**Currency** | **string** | ISO 4217 code the prices are in. | 
**Availability** | [**[]MenuAvailability**](MenuAvailability.md) | When the menu is served, in the resort&#39;s timezone; empty for whenever  the amenity is open. Days are 0-6 where 0 is Sunday; an &#x60;end&#x60; before  its &#x60;start&#x60; runs past midnight. | 
**ValidFrom** | Pointer to **NullableString** | First day of the menu&#39;s season (&#x60;YYYY-MM-DD&#x60;), if it has one. | [optional] 
**ValidUntil** | Pointer to **NullableString** | Last day of the menu&#39;s season (&#x60;YYYY-MM-DD&#x60;), if it has one. | [optional] 
**Sections** | [**[]MenuSection**](MenuSection.md) | A structured menu&#39;s sections, in order. Empty for a PDF menu. | 
**Pdf** | Pointer to [**NullableMenuPdf**](MenuPdf.md) | A PDF menu&#39;s file. &#x60;null&#x60; for a structured menu, or a PDF menu with no  file uploaded yet. | [optional] 

## Methods

### NewMenu

`func NewMenu(description string, uuid string, amenityUuid string, amenitySlug string, amenityName string, kind MenuKind, language Language, languages []Language, name string, currency string, availability []MenuAvailability, sections []MenuSection, ) *Menu`

NewMenu instantiates a new Menu object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMenuWithDefaults

`func NewMenuWithDefaults() *Menu`

NewMenuWithDefaults instantiates a new Menu object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *Menu) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *Menu) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *Menu) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetUuid

`func (o *Menu) GetUuid() string`

GetUuid returns the Uuid field if non-nil, zero value otherwise.

### GetUuidOk

`func (o *Menu) GetUuidOk() (*string, bool)`

GetUuidOk returns a tuple with the Uuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUuid

`func (o *Menu) SetUuid(v string)`

SetUuid sets Uuid field to given value.


### GetAmenityUuid

`func (o *Menu) GetAmenityUuid() string`

GetAmenityUuid returns the AmenityUuid field if non-nil, zero value otherwise.

### GetAmenityUuidOk

`func (o *Menu) GetAmenityUuidOk() (*string, bool)`

GetAmenityUuidOk returns a tuple with the AmenityUuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmenityUuid

`func (o *Menu) SetAmenityUuid(v string)`

SetAmenityUuid sets AmenityUuid field to given value.


### GetAmenitySlug

`func (o *Menu) GetAmenitySlug() string`

GetAmenitySlug returns the AmenitySlug field if non-nil, zero value otherwise.

### GetAmenitySlugOk

`func (o *Menu) GetAmenitySlugOk() (*string, bool)`

GetAmenitySlugOk returns a tuple with the AmenitySlug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmenitySlug

`func (o *Menu) SetAmenitySlug(v string)`

SetAmenitySlug sets AmenitySlug field to given value.


### GetAmenityName

`func (o *Menu) GetAmenityName() string`

GetAmenityName returns the AmenityName field if non-nil, zero value otherwise.

### GetAmenityNameOk

`func (o *Menu) GetAmenityNameOk() (*string, bool)`

GetAmenityNameOk returns a tuple with the AmenityName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmenityName

`func (o *Menu) SetAmenityName(v string)`

SetAmenityName sets AmenityName field to given value.


### GetKind

`func (o *Menu) GetKind() MenuKind`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *Menu) GetKindOk() (*MenuKind, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *Menu) SetKind(v MenuKind)`

SetKind sets Kind field to given value.


### GetLanguage

`func (o *Menu) GetLanguage() Language`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *Menu) GetLanguageOk() (*Language, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *Menu) SetLanguage(v Language)`

SetLanguage sets Language field to given value.


### GetLanguages

`func (o *Menu) GetLanguages() []Language`

GetLanguages returns the Languages field if non-nil, zero value otherwise.

### GetLanguagesOk

`func (o *Menu) GetLanguagesOk() (*[]Language, bool)`

GetLanguagesOk returns a tuple with the Languages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguages

`func (o *Menu) SetLanguages(v []Language)`

SetLanguages sets Languages field to given value.


### GetName

`func (o *Menu) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Menu) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Menu) SetName(v string)`

SetName sets Name field to given value.


### GetCurrency

`func (o *Menu) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *Menu) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *Menu) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetAvailability

`func (o *Menu) GetAvailability() []MenuAvailability`

GetAvailability returns the Availability field if non-nil, zero value otherwise.

### GetAvailabilityOk

`func (o *Menu) GetAvailabilityOk() (*[]MenuAvailability, bool)`

GetAvailabilityOk returns a tuple with the Availability field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAvailability

`func (o *Menu) SetAvailability(v []MenuAvailability)`

SetAvailability sets Availability field to given value.


### GetValidFrom

`func (o *Menu) GetValidFrom() string`

GetValidFrom returns the ValidFrom field if non-nil, zero value otherwise.

### GetValidFromOk

`func (o *Menu) GetValidFromOk() (*string, bool)`

GetValidFromOk returns a tuple with the ValidFrom field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValidFrom

`func (o *Menu) SetValidFrom(v string)`

SetValidFrom sets ValidFrom field to given value.

### HasValidFrom

`func (o *Menu) HasValidFrom() bool`

HasValidFrom returns a boolean if a field has been set.

### SetValidFromNil

`func (o *Menu) SetValidFromNil(b bool)`

 SetValidFromNil sets the value for ValidFrom to be an explicit nil

### UnsetValidFrom
`func (o *Menu) UnsetValidFrom()`

UnsetValidFrom ensures that no value is present for ValidFrom, not even an explicit nil
### GetValidUntil

`func (o *Menu) GetValidUntil() string`

GetValidUntil returns the ValidUntil field if non-nil, zero value otherwise.

### GetValidUntilOk

`func (o *Menu) GetValidUntilOk() (*string, bool)`

GetValidUntilOk returns a tuple with the ValidUntil field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValidUntil

`func (o *Menu) SetValidUntil(v string)`

SetValidUntil sets ValidUntil field to given value.

### HasValidUntil

`func (o *Menu) HasValidUntil() bool`

HasValidUntil returns a boolean if a field has been set.

### SetValidUntilNil

`func (o *Menu) SetValidUntilNil(b bool)`

 SetValidUntilNil sets the value for ValidUntil to be an explicit nil

### UnsetValidUntil
`func (o *Menu) UnsetValidUntil()`

UnsetValidUntil ensures that no value is present for ValidUntil, not even an explicit nil
### GetSections

`func (o *Menu) GetSections() []MenuSection`

GetSections returns the Sections field if non-nil, zero value otherwise.

### GetSectionsOk

`func (o *Menu) GetSectionsOk() (*[]MenuSection, bool)`

GetSectionsOk returns a tuple with the Sections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSections

`func (o *Menu) SetSections(v []MenuSection)`

SetSections sets Sections field to given value.


### GetPdf

`func (o *Menu) GetPdf() MenuPdf`

GetPdf returns the Pdf field if non-nil, zero value otherwise.

### GetPdfOk

`func (o *Menu) GetPdfOk() (*MenuPdf, bool)`

GetPdfOk returns a tuple with the Pdf field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPdf

`func (o *Menu) SetPdf(v MenuPdf)`

SetPdf sets Pdf field to given value.

### HasPdf

`func (o *Menu) HasPdf() bool`

HasPdf returns a boolean if a field has been set.

### SetPdfNil

`func (o *Menu) SetPdfNil(b bool)`

 SetPdfNil sets the value for Pdf to be an explicit nil

### UnsetPdf
`func (o *Menu) UnsetPdf()`

UnsetPdf ensures that no value is present for Pdf, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


