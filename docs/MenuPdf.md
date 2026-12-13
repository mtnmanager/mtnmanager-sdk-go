# MenuPdf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** | Full public URL of the PDF. | 
**FileName** | **string** |  | 
**FileSize** | **int64** | Size in bytes. | 
**Language** | [**Language**](Language.md) | The language the PDF is in: the served language, or the menu&#39;s  primary language when it has no PDF in that one. | 

## Methods

### NewMenuPdf

`func NewMenuPdf(url string, fileName string, fileSize int64, language Language, ) *MenuPdf`

NewMenuPdf instantiates a new MenuPdf object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMenuPdfWithDefaults

`func NewMenuPdfWithDefaults() *MenuPdf`

NewMenuPdfWithDefaults instantiates a new MenuPdf object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *MenuPdf) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *MenuPdf) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *MenuPdf) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetFileName

`func (o *MenuPdf) GetFileName() string`

GetFileName returns the FileName field if non-nil, zero value otherwise.

### GetFileNameOk

`func (o *MenuPdf) GetFileNameOk() (*string, bool)`

GetFileNameOk returns a tuple with the FileName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFileName

`func (o *MenuPdf) SetFileName(v string)`

SetFileName sets FileName field to given value.


### GetFileSize

`func (o *MenuPdf) GetFileSize() int64`

GetFileSize returns the FileSize field if non-nil, zero value otherwise.

### GetFileSizeOk

`func (o *MenuPdf) GetFileSizeOk() (*int64, bool)`

GetFileSizeOk returns a tuple with the FileSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFileSize

`func (o *MenuPdf) SetFileSize(v int64)`

SetFileSize sets FileSize field to given value.


### GetLanguage

`func (o *MenuPdf) GetLanguage() Language`

GetLanguage returns the Language field if non-nil, zero value otherwise.

### GetLanguageOk

`func (o *MenuPdf) GetLanguageOk() (*Language, bool)`

GetLanguageOk returns a tuple with the Language field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguage

`func (o *MenuPdf) SetLanguage(v Language)`

SetLanguage sets Language field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


