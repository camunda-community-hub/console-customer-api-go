# ExternalIdp

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AdditionalJwkSetUris** | Pointer to **[]string** | More https JWKS endpoints of the provider. At most 10. | [optional] 
**Audiences** | Pointer to **[]string** | Accepted token audiences. At most 20. | [optional] 
**ClientId** | Pointer to **string** |  | [optional] 
**ClientIdClaim** | Pointer to **string** |  | [optional] 
**ClientName** | Pointer to **string** | The display name of the provider on the login page. | [optional] 
**Credential** | Pointer to [**ExternalIdpCredential**](ExternalIdpCredential.md) |  | [optional] 
**Enabled** | Pointer to **bool** |  | [optional] 
**IssuerUri** | Pointer to **string** | The issuer URL. An absolute https URL that serves &#x60;/.well-known/openid-configuration&#x60;. | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**PreferUsernameClaim** | Pointer to **bool** |  | [optional] 
**Protocol** | Pointer to **string** |  | [optional] 
**Scopes** | Pointer to **[]string** |  | [optional] 
**UsernameClaim** | Pointer to **string** |  | [optional] 

## Methods

### NewExternalIdp

`func NewExternalIdp() *ExternalIdp`

NewExternalIdp instantiates a new ExternalIdp object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExternalIdpWithDefaults

`func NewExternalIdpWithDefaults() *ExternalIdp`

NewExternalIdpWithDefaults instantiates a new ExternalIdp object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAdditionalJwkSetUris

`func (o *ExternalIdp) GetAdditionalJwkSetUris() []string`

GetAdditionalJwkSetUris returns the AdditionalJwkSetUris field if non-nil, zero value otherwise.

### GetAdditionalJwkSetUrisOk

`func (o *ExternalIdp) GetAdditionalJwkSetUrisOk() (*[]string, bool)`

GetAdditionalJwkSetUrisOk returns a tuple with the AdditionalJwkSetUris field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalJwkSetUris

`func (o *ExternalIdp) SetAdditionalJwkSetUris(v []string)`

SetAdditionalJwkSetUris sets AdditionalJwkSetUris field to given value.

### HasAdditionalJwkSetUris

`func (o *ExternalIdp) HasAdditionalJwkSetUris() bool`

HasAdditionalJwkSetUris returns a boolean if a field has been set.

### GetAudiences

`func (o *ExternalIdp) GetAudiences() []string`

GetAudiences returns the Audiences field if non-nil, zero value otherwise.

### GetAudiencesOk

`func (o *ExternalIdp) GetAudiencesOk() (*[]string, bool)`

GetAudiencesOk returns a tuple with the Audiences field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAudiences

`func (o *ExternalIdp) SetAudiences(v []string)`

SetAudiences sets Audiences field to given value.

### HasAudiences

`func (o *ExternalIdp) HasAudiences() bool`

HasAudiences returns a boolean if a field has been set.

### GetClientId

`func (o *ExternalIdp) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *ExternalIdp) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *ExternalIdp) SetClientId(v string)`

SetClientId sets ClientId field to given value.

### HasClientId

`func (o *ExternalIdp) HasClientId() bool`

HasClientId returns a boolean if a field has been set.

### GetClientIdClaim

`func (o *ExternalIdp) GetClientIdClaim() string`

GetClientIdClaim returns the ClientIdClaim field if non-nil, zero value otherwise.

### GetClientIdClaimOk

`func (o *ExternalIdp) GetClientIdClaimOk() (*string, bool)`

GetClientIdClaimOk returns a tuple with the ClientIdClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientIdClaim

`func (o *ExternalIdp) SetClientIdClaim(v string)`

SetClientIdClaim sets ClientIdClaim field to given value.

### HasClientIdClaim

`func (o *ExternalIdp) HasClientIdClaim() bool`

HasClientIdClaim returns a boolean if a field has been set.

### GetClientName

`func (o *ExternalIdp) GetClientName() string`

GetClientName returns the ClientName field if non-nil, zero value otherwise.

### GetClientNameOk

`func (o *ExternalIdp) GetClientNameOk() (*string, bool)`

GetClientNameOk returns a tuple with the ClientName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientName

`func (o *ExternalIdp) SetClientName(v string)`

SetClientName sets ClientName field to given value.

### HasClientName

`func (o *ExternalIdp) HasClientName() bool`

HasClientName returns a boolean if a field has been set.

### GetCredential

`func (o *ExternalIdp) GetCredential() ExternalIdpCredential`

GetCredential returns the Credential field if non-nil, zero value otherwise.

### GetCredentialOk

`func (o *ExternalIdp) GetCredentialOk() (*ExternalIdpCredential, bool)`

GetCredentialOk returns a tuple with the Credential field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredential

`func (o *ExternalIdp) SetCredential(v ExternalIdpCredential)`

SetCredential sets Credential field to given value.

### HasCredential

`func (o *ExternalIdp) HasCredential() bool`

HasCredential returns a boolean if a field has been set.

### GetEnabled

`func (o *ExternalIdp) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *ExternalIdp) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *ExternalIdp) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.

### HasEnabled

`func (o *ExternalIdp) HasEnabled() bool`

HasEnabled returns a boolean if a field has been set.

### GetIssuerUri

`func (o *ExternalIdp) GetIssuerUri() string`

GetIssuerUri returns the IssuerUri field if non-nil, zero value otherwise.

### GetIssuerUriOk

`func (o *ExternalIdp) GetIssuerUriOk() (*string, bool)`

GetIssuerUriOk returns a tuple with the IssuerUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssuerUri

`func (o *ExternalIdp) SetIssuerUri(v string)`

SetIssuerUri sets IssuerUri field to given value.

### HasIssuerUri

`func (o *ExternalIdp) HasIssuerUri() bool`

HasIssuerUri returns a boolean if a field has been set.

### GetName

`func (o *ExternalIdp) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ExternalIdp) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ExternalIdp) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ExternalIdp) HasName() bool`

HasName returns a boolean if a field has been set.

### GetPreferUsernameClaim

`func (o *ExternalIdp) GetPreferUsernameClaim() bool`

GetPreferUsernameClaim returns the PreferUsernameClaim field if non-nil, zero value otherwise.

### GetPreferUsernameClaimOk

`func (o *ExternalIdp) GetPreferUsernameClaimOk() (*bool, bool)`

GetPreferUsernameClaimOk returns a tuple with the PreferUsernameClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreferUsernameClaim

`func (o *ExternalIdp) SetPreferUsernameClaim(v bool)`

SetPreferUsernameClaim sets PreferUsernameClaim field to given value.

### HasPreferUsernameClaim

`func (o *ExternalIdp) HasPreferUsernameClaim() bool`

HasPreferUsernameClaim returns a boolean if a field has been set.

### GetProtocol

`func (o *ExternalIdp) GetProtocol() string`

GetProtocol returns the Protocol field if non-nil, zero value otherwise.

### GetProtocolOk

`func (o *ExternalIdp) GetProtocolOk() (*string, bool)`

GetProtocolOk returns a tuple with the Protocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtocol

`func (o *ExternalIdp) SetProtocol(v string)`

SetProtocol sets Protocol field to given value.

### HasProtocol

`func (o *ExternalIdp) HasProtocol() bool`

HasProtocol returns a boolean if a field has been set.

### GetScopes

`func (o *ExternalIdp) GetScopes() []string`

GetScopes returns the Scopes field if non-nil, zero value otherwise.

### GetScopesOk

`func (o *ExternalIdp) GetScopesOk() (*[]string, bool)`

GetScopesOk returns a tuple with the Scopes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopes

`func (o *ExternalIdp) SetScopes(v []string)`

SetScopes sets Scopes field to given value.

### HasScopes

`func (o *ExternalIdp) HasScopes() bool`

HasScopes returns a boolean if a field has been set.

### GetUsernameClaim

`func (o *ExternalIdp) GetUsernameClaim() string`

GetUsernameClaim returns the UsernameClaim field if non-nil, zero value otherwise.

### GetUsernameClaimOk

`func (o *ExternalIdp) GetUsernameClaimOk() (*string, bool)`

GetUsernameClaimOk returns a tuple with the UsernameClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsernameClaim

`func (o *ExternalIdp) SetUsernameClaim(v string)`

SetUsernameClaim sets UsernameClaim field to given value.

### HasUsernameClaim

`func (o *ExternalIdp) HasUsernameClaim() bool`

HasUsernameClaim returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


