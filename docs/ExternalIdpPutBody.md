# ExternalIdpPutBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AdditionalJwkSetUris** | Pointer to **[]string** | More https JWKS endpoints of the provider. At most 10. | [optional] 
**Audiences** | Pointer to **[]string** | Accepted token audiences. At most 20. | [optional] 
**ClientId** | **string** |  | 
**ClientIdClaim** | Pointer to **string** |  | [optional] 
**ClientName** | **string** | The display name of the provider on the login page. | 
**Credential** | Pointer to [**ExternalIdpCredentialInput**](ExternalIdpCredentialInput.md) |  | [optional] 
**Enabled** | **bool** |  | 
**IssuerUri** | **string** | The issuer URL. An absolute https URL that serves &#x60;/.well-known/openid-configuration&#x60;. | 
**PreferUsernameClaim** | Pointer to **bool** |  | [optional] 
**Protocol** | **string** |  | 
**Scopes** | Pointer to **[]string** |  | [optional] 
**UsernameClaim** | Pointer to **string** |  | [optional] 

## Methods

### NewExternalIdpPutBody

`func NewExternalIdpPutBody(clientId string, clientName string, enabled bool, issuerUri string, protocol string, ) *ExternalIdpPutBody`

NewExternalIdpPutBody instantiates a new ExternalIdpPutBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExternalIdpPutBodyWithDefaults

`func NewExternalIdpPutBodyWithDefaults() *ExternalIdpPutBody`

NewExternalIdpPutBodyWithDefaults instantiates a new ExternalIdpPutBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAdditionalJwkSetUris

`func (o *ExternalIdpPutBody) GetAdditionalJwkSetUris() []string`

GetAdditionalJwkSetUris returns the AdditionalJwkSetUris field if non-nil, zero value otherwise.

### GetAdditionalJwkSetUrisOk

`func (o *ExternalIdpPutBody) GetAdditionalJwkSetUrisOk() (*[]string, bool)`

GetAdditionalJwkSetUrisOk returns a tuple with the AdditionalJwkSetUris field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAdditionalJwkSetUris

`func (o *ExternalIdpPutBody) SetAdditionalJwkSetUris(v []string)`

SetAdditionalJwkSetUris sets AdditionalJwkSetUris field to given value.

### HasAdditionalJwkSetUris

`func (o *ExternalIdpPutBody) HasAdditionalJwkSetUris() bool`

HasAdditionalJwkSetUris returns a boolean if a field has been set.

### GetAudiences

`func (o *ExternalIdpPutBody) GetAudiences() []string`

GetAudiences returns the Audiences field if non-nil, zero value otherwise.

### GetAudiencesOk

`func (o *ExternalIdpPutBody) GetAudiencesOk() (*[]string, bool)`

GetAudiencesOk returns a tuple with the Audiences field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAudiences

`func (o *ExternalIdpPutBody) SetAudiences(v []string)`

SetAudiences sets Audiences field to given value.

### HasAudiences

`func (o *ExternalIdpPutBody) HasAudiences() bool`

HasAudiences returns a boolean if a field has been set.

### GetClientId

`func (o *ExternalIdpPutBody) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *ExternalIdpPutBody) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *ExternalIdpPutBody) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientIdClaim

`func (o *ExternalIdpPutBody) GetClientIdClaim() string`

GetClientIdClaim returns the ClientIdClaim field if non-nil, zero value otherwise.

### GetClientIdClaimOk

`func (o *ExternalIdpPutBody) GetClientIdClaimOk() (*string, bool)`

GetClientIdClaimOk returns a tuple with the ClientIdClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientIdClaim

`func (o *ExternalIdpPutBody) SetClientIdClaim(v string)`

SetClientIdClaim sets ClientIdClaim field to given value.

### HasClientIdClaim

`func (o *ExternalIdpPutBody) HasClientIdClaim() bool`

HasClientIdClaim returns a boolean if a field has been set.

### GetClientName

`func (o *ExternalIdpPutBody) GetClientName() string`

GetClientName returns the ClientName field if non-nil, zero value otherwise.

### GetClientNameOk

`func (o *ExternalIdpPutBody) GetClientNameOk() (*string, bool)`

GetClientNameOk returns a tuple with the ClientName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientName

`func (o *ExternalIdpPutBody) SetClientName(v string)`

SetClientName sets ClientName field to given value.


### GetCredential

`func (o *ExternalIdpPutBody) GetCredential() ExternalIdpCredentialInput`

GetCredential returns the Credential field if non-nil, zero value otherwise.

### GetCredentialOk

`func (o *ExternalIdpPutBody) GetCredentialOk() (*ExternalIdpCredentialInput, bool)`

GetCredentialOk returns a tuple with the Credential field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredential

`func (o *ExternalIdpPutBody) SetCredential(v ExternalIdpCredentialInput)`

SetCredential sets Credential field to given value.

### HasCredential

`func (o *ExternalIdpPutBody) HasCredential() bool`

HasCredential returns a boolean if a field has been set.

### GetEnabled

`func (o *ExternalIdpPutBody) GetEnabled() bool`

GetEnabled returns the Enabled field if non-nil, zero value otherwise.

### GetEnabledOk

`func (o *ExternalIdpPutBody) GetEnabledOk() (*bool, bool)`

GetEnabledOk returns a tuple with the Enabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnabled

`func (o *ExternalIdpPutBody) SetEnabled(v bool)`

SetEnabled sets Enabled field to given value.


### GetIssuerUri

`func (o *ExternalIdpPutBody) GetIssuerUri() string`

GetIssuerUri returns the IssuerUri field if non-nil, zero value otherwise.

### GetIssuerUriOk

`func (o *ExternalIdpPutBody) GetIssuerUriOk() (*string, bool)`

GetIssuerUriOk returns a tuple with the IssuerUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssuerUri

`func (o *ExternalIdpPutBody) SetIssuerUri(v string)`

SetIssuerUri sets IssuerUri field to given value.


### GetPreferUsernameClaim

`func (o *ExternalIdpPutBody) GetPreferUsernameClaim() bool`

GetPreferUsernameClaim returns the PreferUsernameClaim field if non-nil, zero value otherwise.

### GetPreferUsernameClaimOk

`func (o *ExternalIdpPutBody) GetPreferUsernameClaimOk() (*bool, bool)`

GetPreferUsernameClaimOk returns a tuple with the PreferUsernameClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreferUsernameClaim

`func (o *ExternalIdpPutBody) SetPreferUsernameClaim(v bool)`

SetPreferUsernameClaim sets PreferUsernameClaim field to given value.

### HasPreferUsernameClaim

`func (o *ExternalIdpPutBody) HasPreferUsernameClaim() bool`

HasPreferUsernameClaim returns a boolean if a field has been set.

### GetProtocol

`func (o *ExternalIdpPutBody) GetProtocol() string`

GetProtocol returns the Protocol field if non-nil, zero value otherwise.

### GetProtocolOk

`func (o *ExternalIdpPutBody) GetProtocolOk() (*string, bool)`

GetProtocolOk returns a tuple with the Protocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtocol

`func (o *ExternalIdpPutBody) SetProtocol(v string)`

SetProtocol sets Protocol field to given value.


### GetScopes

`func (o *ExternalIdpPutBody) GetScopes() []string`

GetScopes returns the Scopes field if non-nil, zero value otherwise.

### GetScopesOk

`func (o *ExternalIdpPutBody) GetScopesOk() (*[]string, bool)`

GetScopesOk returns a tuple with the Scopes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopes

`func (o *ExternalIdpPutBody) SetScopes(v []string)`

SetScopes sets Scopes field to given value.

### HasScopes

`func (o *ExternalIdpPutBody) HasScopes() bool`

HasScopes returns a boolean if a field has been set.

### GetUsernameClaim

`func (o *ExternalIdpPutBody) GetUsernameClaim() string`

GetUsernameClaim returns the UsernameClaim field if non-nil, zero value otherwise.

### GetUsernameClaimOk

`func (o *ExternalIdpPutBody) GetUsernameClaimOk() (*string, bool)`

GetUsernameClaimOk returns a tuple with the UsernameClaim field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsernameClaim

`func (o *ExternalIdpPutBody) SetUsernameClaim(v string)`

SetUsernameClaim sets UsernameClaim field to given value.

### HasUsernameClaim

`func (o *ExternalIdpPutBody) HasUsernameClaim() bool`

HasUsernameClaim returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


