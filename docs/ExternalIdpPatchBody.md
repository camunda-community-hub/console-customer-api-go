# ExternalIdpPatchBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AdditionalJwkSetUris** | Pointer to **[]string** |  | [optional] 
**Audiences** | Pointer to **[]string** |  | [optional] 
**ClientId** | Pointer to **string** |  | [optional] 
**ClientIdClaim** | Pointer to **string** |  | [optional] 
**ClientName** | Pointer to **string** |  | [optional] 
**Enabled** | Pointer to **bool** |  | [optional] 
**IssuerUri** | Pointer to **string** |  | [optional] 
**PreferUsernameClaim** | Pointer to **bool** |  | [optional] 
**Protocol** | Pointer to **string** |  | [optional] 
**Scopes** | Pointer to **[]string** |  | [optional] 
**UsernameClaim** | Pointer to **string** |  | [optional] 

## Methods

### NewExternalIdpPatchBody

`func NewExternalIdpPatchBody() *ExternalIdpPatchBody`

NewExternalIdpPatchBody instantiates a new ExternalIdpPatchBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExternalIdpPatchBodyWithDefaults

`func NewExternalIdpPatchBodyWithDefaults() *ExternalIdpPatchBody`

NewExternalIdpPatchBodyWithDefaults instantiates a new ExternalIdpPatchBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAdditionalJwkSetUris

`func (o *ExternalIdpPatchBody) GetAdditionalJwkSetUris() []string`

GetAdditionalJwkSetUris returns the AdditionalJwkSetUris field if non-nil, zero value otherwise.

### GetAdditionalJwkSetUrisOk

`func (o *ExternalIdpPatchBody) GetAdditionalJwkSetUrisOk() (*[]string, bool)`

GetAdditionalJwkSetUrisOk returns a tuple with the AdditionalJwkSetUris field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalJwkSetUris

`func (o *ExternalIdpPatchBody) SetAdditionalJwkSetUris(v []string)`

SetAdditionalJwkSetUris sets AdditionalJwkSetUris field to given value.

### HasAdditionalJwkSetUris

`func (o *ExternalIdpPatchBody) HasAdditionalJwkSetUris() bool`

HasAdditionalJwkSetUris returns a boolean if a field has been set.

### GetAudiences

`func (o *ExternalIdpPatchBody) GetAudiences() []string`

GetAudiences returns the Audiences field if non-nil, zero value otherwise.

### GetAudiencesOk

`func (o *ExternalIdpPatchBody) GetAudiencesOk() (*[]string, bool)`

GetAudiencesOk returns a tuple with the Audiences field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAudiences

`func (o *ExternalIdpPatchBody) SetAudiences(v []string)`

SetAudiences sets Audiences field to given value.

### HasAudiences

`func (o *ExternalIdpPatchBody) HasAudiences() bool`

HasAudiences returns a boolean if a field has been set.

### GetClientId

`func (o *ExternalIdpPatchBody) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *ExternalIdpPatchBody) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *ExternalIdpPatchBody) SetClientId(v string)`

SetClientId sets ClientId field to given value.

### HasClientId

`func (o *ExternalIdpPatchBody) HasClientId() bool`

HasClientId returns a boolean if a field has been set.

### GetClientIdClaim

`func (o *ExternalIdpPatchBody) GetClientIdClaim() string`

GetClientIdClaim returns the ClientIdClaim field if non-nil, zero value otherwise.

### GetClientIdClaimOk

`func (o *ExternalIdpPatchBody) GetClientIdClaimOk() (*string, bool)`

GetClientIdClaimOk returns a tuple with the ClientIdClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientIdClaim

`func (o *ExternalIdpPatchBody) SetClientIdClaim(v string)`

SetClientIdClaim sets ClientIdClaim field to given value.

### HasClientIdClaim

`func (o *ExternalIdpPatchBody) HasClientIdClaim() bool`

HasClientIdClaim returns a boolean if a field has been set.

### GetClientName

`func (o *ExternalIdpPatchBody) GetClientName() string`

GetClientName returns the ClientName field if non-nil, zero value otherwise.

### GetClientNameOk

`func (o *ExternalIdpPatchBody) GetClientNameOk() (*string, bool)`

GetClientNameOk returns a tuple with the ClientName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientName

`func (o *ExternalIdpPatchBody) SetClientName(v string)`

SetClientName sets ClientName field to given value.

### HasClientName

`func (o *ExternalIdpPatchBody) HasClientName() bool`

HasClientName returns a boolean if a field has been set.

### GetEnabled

`func (o *ExternalIdpPatchBody) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *ExternalIdpPatchBody) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *ExternalIdpPatchBody) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *ExternalIdpPatchBody) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetIssuerUri

`func (o *ExternalIdpPatchBody) GetIssuerUri() string`

GetIssuerUri returns the IssuerUri field if non-nil, zero value otherwise.

### GetIssuerUriOk

`func (o *ExternalIdpPatchBody) GetIssuerUriOk() (*string, bool)`

GetIssuerUriOk returns a tuple with the IssuerUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssuerUri

`func (o *ExternalIdpPatchBody) SetIssuerUri(v string)`

SetIssuerUri sets IssuerUri field to given value.

### HasIssuerUri

`func (o *ExternalIdpPatchBody) HasIssuerUri() bool`

HasIssuerUri returns a boolean if a field has been set.

### GetPreferUsernameClaim

`func (o *ExternalIdpPatchBody) GetPreferUsernameClaim() bool`

GetPreferUsernameClaim returns the PreferUsernameClaim field if non-nil, zero value otherwise.

### GetPreferUsernameClaimOk

`func (o *ExternalIdpPatchBody) GetPreferUsernameClaimOk() (*bool, bool)`

GetPreferUsernameClaimOk returns a tuple with the PreferUsernameClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreferUsernameClaim

`func (o *ExternalIdpPatchBody) SetPreferUsernameClaim(v bool)`

SetPreferUsernameClaim sets PreferUsernameClaim field to given value.

### HasPreferUsernameClaim

`func (o *ExternalIdpPatchBody) HasPreferUsernameClaim() bool`

HasPreferUsernameClaim returns a boolean if a field has been set.

### GetProtocol

`func (o *ExternalIdpPatchBody) GetProtocol() string`

GetProtocol returns the Protocol field if non-nil, zero value otherwise.

### GetProtocolOk

`func (o *ExternalIdpPatchBody) GetProtocolOk() (*string, bool)`

GetProtocolOk returns a tuple with the Protocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtocol

`func (o *ExternalIdpPatchBody) SetProtocol(v string)`

SetProtocol sets Protocol field to given value.

### HasProtocol

`func (o *ExternalIdpPatchBody) HasProtocol() bool`

HasProtocol returns a boolean if a field has been set.

### GetScopes

`func (o *ExternalIdpPatchBody) GetScopes() []string`

GetScopes returns the Scopes field if non-nil, zero value otherwise.

### GetScopesOk

`func (o *ExternalIdpPatchBody) GetScopesOk() (*[]string, bool)`

GetScopesOk returns a tuple with the Scopes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopes

`func (o *ExternalIdpPatchBody) SetScopes(v []string)`

SetScopes sets Scopes field to given value.

### HasScopes

`func (o *ExternalIdpPatchBody) HasScopes() bool`

HasScopes returns a boolean if a field has been set.

### GetUsernameClaim

`func (o *ExternalIdpPatchBody) GetUsernameClaim() string`

GetUsernameClaim returns the UsernameClaim field if non-nil, zero value otherwise.

### GetUsernameClaimOk

`func (o *ExternalIdpPatchBody) GetUsernameClaimOk() (*string, bool)`

GetUsernameClaimOk returns a tuple with the UsernameClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsernameClaim

`func (o *ExternalIdpPatchBody) SetUsernameClaim(v string)`

SetUsernameClaim sets UsernameClaim field to given value.

### HasUsernameClaim

`func (o *ExternalIdpPatchBody) HasUsernameClaim() bool`

HasUsernameClaim returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


