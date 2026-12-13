# Amenity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** | Description of the amenity. | 
**Uuid** | **string** | Unique identifier for the amenity. | 
**Name** | **string** | Display name of the amenity. | 
**Slug** | **string** | URL-friendly name of the amenity. | 
**Category** | [**AmenityCategory**](AmenityCategory.md) | Category classification (e.g. restaurant, lodge, ski_school). | 
**Website** | **string** | Website URL for the amenity, if available. | 
**BookingUrl** | **string** | Booking URL for the amenity, empty if it has none. Either a plain link  to open as it is, or, for booking a stay, a template in Google Hotel  Ads&#39; variables to fill with the guest&#39;s choices: the check-in date as  &#x60;(CHECKINYEAR)&#x60;, &#x60;(CHECKINMONTH)&#x60; and &#x60;(CHECKINDAY)&#x60; (zero-padded),  with &#x60;(LENGTH)&#x60; (nights) or the check-out date as &#x60;(CHECKOUTYEAR)&#x60;,  &#x60;(CHECKOUTMONTH)&#x60; and &#x60;(CHECKOUTDAY)&#x60;. It may also take the guests,  &#x60;(NUM-ADULTS)&#x60; and &#x60;(NUM-CHILDREN)&#x60; or &#x60;(NUM-GUESTS)&#x60;, and the  two-letter language, &#x60;(USER-LANGUAGE)&#x60;. Ask only for what it uses. | 
**Status** | [**AmenityStatus**](AmenityStatus.md) | Current operational status (open, closed, on_hold, or unknown). Always  &#x60;unknown&#x60; when the resort doesn&#39;t track amenity status, or this amenity  doesn&#39;t report one. | 
**HasOperatingHours** | **bool** | Whether this amenity reports operating hours. When false, clients should  not expect &#x60;opens_at&#x60;, &#x60;closes_at&#x60;, or &#x60;schedules&#x60; to ever be populated. | 
**OpensAt** | Pointer to **NullableString** | Today&#39;s scheduled opening time in 24-hour format (HH:MM), in resort&#39;s local timezone. | [optional] 
**ClosesAt** | Pointer to **NullableString** | Today&#39;s scheduled closing time in 24-hour format (HH:MM), in resort&#39;s local timezone. | [optional] 
**Schedules** | [**[]Schedule**](Schedule.md) | Recurring operating schedules for this amenity (e.g. \&quot;Saturday &amp; Sunday,  9:00 a.m. to 4:00 p.m.\&quot;), with both human-readable and structured fields. | 
**LogoUrl** | Pointer to **NullableString** | Full public URL to the amenity&#39;s logo image (a PNG, separate from its  images). &#x60;null&#x60; if no logo is set. | [optional] 
**Images** | Pointer to [**[]EntityImage**](EntityImage.md) | Images attached to this amenity, ordered for display. Each includes a  ThumbHash for rendering a blurred placeholder while the image loads. | [optional] [default to {}]
**Menus** | Pointer to [**[]AmenityMenuSummary**](AmenityMenuSummary.md) | The amenity&#39;s published menus that are in season, in order. Empty when  it has none. The full menus are at &#x60;GET /api/v1/report/amenities/menus&#x60;. | [optional] [default to {}]

## Methods

### NewAmenity

`func NewAmenity(description string, uuid string, name string, slug string, category AmenityCategory, website string, bookingUrl string, status AmenityStatus, hasOperatingHours bool, schedules []Schedule, ) *Amenity`

NewAmenity instantiates a new Amenity object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAmenityWithDefaults

`func NewAmenityWithDefaults() *Amenity`

NewAmenityWithDefaults instantiates a new Amenity object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *Amenity) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *Amenity) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *Amenity) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetUuid

`func (o *Amenity) GetUuid() string`

GetUuid returns the Uuid field if non-nil, zero value otherwise.

### GetUuidOk

`func (o *Amenity) GetUuidOk() (*string, bool)`

GetUuidOk returns a tuple with the Uuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUuid

`func (o *Amenity) SetUuid(v string)`

SetUuid sets Uuid field to given value.


### GetName

`func (o *Amenity) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Amenity) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Amenity) SetName(v string)`

SetName sets Name field to given value.


### GetSlug

`func (o *Amenity) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *Amenity) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *Amenity) SetSlug(v string)`

SetSlug sets Slug field to given value.


### GetCategory

`func (o *Amenity) GetCategory() AmenityCategory`

GetCategory returns the Category field if non-nil, zero value otherwise.

### GetCategoryOk

`func (o *Amenity) GetCategoryOk() (*AmenityCategory, bool)`

GetCategoryOk returns a tuple with the Category field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategory

`func (o *Amenity) SetCategory(v AmenityCategory)`

SetCategory sets Category field to given value.


### GetWebsite

`func (o *Amenity) GetWebsite() string`

GetWebsite returns the Website field if non-nil, zero value otherwise.

### GetWebsiteOk

`func (o *Amenity) GetWebsiteOk() (*string, bool)`

GetWebsiteOk returns a tuple with the Website field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebsite

`func (o *Amenity) SetWebsite(v string)`

SetWebsite sets Website field to given value.


### GetBookingUrl

`func (o *Amenity) GetBookingUrl() string`

GetBookingUrl returns the BookingUrl field if non-nil, zero value otherwise.

### GetBookingUrlOk

`func (o *Amenity) GetBookingUrlOk() (*string, bool)`

GetBookingUrlOk returns a tuple with the BookingUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBookingUrl

`func (o *Amenity) SetBookingUrl(v string)`

SetBookingUrl sets BookingUrl field to given value.


### GetStatus

`func (o *Amenity) GetStatus() AmenityStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *Amenity) GetStatusOk() (*AmenityStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *Amenity) SetStatus(v AmenityStatus)`

SetStatus sets Status field to given value.


### GetHasOperatingHours

`func (o *Amenity) GetHasOperatingHours() bool`

GetHasOperatingHours returns the HasOperatingHours field if non-nil, zero value otherwise.

### GetHasOperatingHoursOk

`func (o *Amenity) GetHasOperatingHoursOk() (*bool, bool)`

GetHasOperatingHoursOk returns a tuple with the HasOperatingHours field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasOperatingHours

`func (o *Amenity) SetHasOperatingHours(v bool)`

SetHasOperatingHours sets HasOperatingHours field to given value.


### GetOpensAt

`func (o *Amenity) GetOpensAt() string`

GetOpensAt returns the OpensAt field if non-nil, zero value otherwise.

### GetOpensAtOk

`func (o *Amenity) GetOpensAtOk() (*string, bool)`

GetOpensAtOk returns a tuple with the OpensAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOpensAt

`func (o *Amenity) SetOpensAt(v string)`

SetOpensAt sets OpensAt field to given value.

### HasOpensAt

`func (o *Amenity) HasOpensAt() bool`

HasOpensAt returns a boolean if a field has been set.

### SetOpensAtNil

`func (o *Amenity) SetOpensAtNil(b bool)`

 SetOpensAtNil sets the value for OpensAt to be an explicit nil

### UnsetOpensAt
`func (o *Amenity) UnsetOpensAt()`

UnsetOpensAt ensures that no value is present for OpensAt, not even an explicit nil
### GetClosesAt

`func (o *Amenity) GetClosesAt() string`

GetClosesAt returns the ClosesAt field if non-nil, zero value otherwise.

### GetClosesAtOk

`func (o *Amenity) GetClosesAtOk() (*string, bool)`

GetClosesAtOk returns a tuple with the ClosesAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClosesAt

`func (o *Amenity) SetClosesAt(v string)`

SetClosesAt sets ClosesAt field to given value.

### HasClosesAt

`func (o *Amenity) HasClosesAt() bool`

HasClosesAt returns a boolean if a field has been set.

### SetClosesAtNil

`func (o *Amenity) SetClosesAtNil(b bool)`

 SetClosesAtNil sets the value for ClosesAt to be an explicit nil

### UnsetClosesAt
`func (o *Amenity) UnsetClosesAt()`

UnsetClosesAt ensures that no value is present for ClosesAt, not even an explicit nil
### GetSchedules

`func (o *Amenity) GetSchedules() []Schedule`

GetSchedules returns the Schedules field if non-nil, zero value otherwise.

### GetSchedulesOk

`func (o *Amenity) GetSchedulesOk() (*[]Schedule, bool)`

GetSchedulesOk returns a tuple with the Schedules field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSchedules

`func (o *Amenity) SetSchedules(v []Schedule)`

SetSchedules sets Schedules field to given value.


### GetLogoUrl

`func (o *Amenity) GetLogoUrl() string`

GetLogoUrl returns the LogoUrl field if non-nil, zero value otherwise.

### GetLogoUrlOk

`func (o *Amenity) GetLogoUrlOk() (*string, bool)`

GetLogoUrlOk returns a tuple with the LogoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogoUrl

`func (o *Amenity) SetLogoUrl(v string)`

SetLogoUrl sets LogoUrl field to given value.

### HasLogoUrl

`func (o *Amenity) HasLogoUrl() bool`

HasLogoUrl returns a boolean if a field has been set.

### SetLogoUrlNil

`func (o *Amenity) SetLogoUrlNil(b bool)`

 SetLogoUrlNil sets the value for LogoUrl to be an explicit nil

### UnsetLogoUrl
`func (o *Amenity) UnsetLogoUrl()`

UnsetLogoUrl ensures that no value is present for LogoUrl, not even an explicit nil
### GetImages

`func (o *Amenity) GetImages() []EntityImage`

GetImages returns the Images field if non-nil, zero value otherwise.

### GetImagesOk

`func (o *Amenity) GetImagesOk() (*[]EntityImage, bool)`

GetImagesOk returns a tuple with the Images field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImages

`func (o *Amenity) SetImages(v []EntityImage)`

SetImages sets Images field to given value.

### HasImages

`func (o *Amenity) HasImages() bool`

HasImages returns a boolean if a field has been set.

### GetMenus

`func (o *Amenity) GetMenus() []AmenityMenuSummary`

GetMenus returns the Menus field if non-nil, zero value otherwise.

### GetMenusOk

`func (o *Amenity) GetMenusOk() (*[]AmenityMenuSummary, bool)`

GetMenusOk returns a tuple with the Menus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMenus

`func (o *Amenity) SetMenus(v []AmenityMenuSummary)`

SetMenus sets Menus field to given value.

### HasMenus

`func (o *Amenity) HasMenus() bool`

HasMenus returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


