## Cross-organization Data Access


### High-level interaction
![seq diagrma](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQ3Jvc3Mtb3JnYW5pemF0aW9uYWwgQXV0aG9yAAkHCgpPdmVyIEVIUiBBIEFwcDogV2FudHMgYWNjZXNzIHRvIGFuABkFQiBSZXNvcnVjZQoAJAkgLT4AMgh1dGh6IFNlcnZlcjogSW5pdGlhdGUgcmVxdWVzdCAoZGV0YWlscyBvdXQgb2YgYmFuZCkKCm5vdGUgbwB1CwA5DVByZXBhcmUgZm9yAEEIOlxuIDEuIENyZWF0ZSBhbmQgc2lnbiBhAIFGDCBKV1QgXG4gMgASFmVudGljACAJCn0gLS0-AEAGd2l0aCBhcHAncyBwcml2YXRlIGtleSAoUlNBIFNIQS0yNTYAgRMhZ3JhbnRfdHlwZT11cm46aWV0ZjpwYXJhbXM6b2F1dGg6ABwFLXR5cGU6and0LWJlYXJlciZcbmFzc2VydGlvbj17c2lnbmVkAIFDEn0mXG5jbGllbnRfACUJAE8cACYGLQBRCQBjEwA_EABwDQCCHA59CgCDcAgAg2ALLT4AhBUGAINxDiBQT1NUIGh0dHBzOi8ve3Rva2VuIHVybH0Ag2IPACgQVmFsaWRhdGUgSldUcyBhbmRcbkFwcGx5AIR5B1BvbGljaWVzXG5Jc3N1ZSBuZXcgT0F1dGggQQCFJwZUb2tlbjpcbntcbiIAhToGXwB3BSI6ICJzZWNyZXQtAIEHBS14eXoiLFxuImV4cGlyZXNfaW4iOiAzMDAsXG4uLi5cbgCBZQcAgUoOAIFmBgCFWxBbAIYgCWtlbiByZXNwb25zZV0AghkUAIYjC3BwOiBSZXR1cm4Ahl8Ka2VuAIYSFg&s=qsd)
[edit](http://www.websequencediagrams.com/?lz=dGl0bGUgQ3Jvc3Mtb3JnYW5pemF0aW9uYWwgQXV0aG9yAAkHCgpPdmVyIEVIUiBBIEFwcDogV2FudHMgYWNjZXNzIHRvIGFuABkFQiBSZXNvcnVjZQoAJAkgLT4AMgh1dGh6IFNlcnZlcjogSW5pdGlhdGUgcmVxdWVzdCAoZGV0YWlscyBvdXQgb2YgYmFuZCkKCm5vdGUgbwB1CwA5DVByZXBhcmUgZm9yAEEIOlxuIDEuIENyZWF0ZSBhbmQgc2lnbiBhAIFGDCBKV1QgXG4gMgASFmVudGljACAJCn0gLS0-AEAGd2l0aCBhcHAncyBwcml2YXRlIGtleSAoUlNBIFNIQS0yNTYAgRMhZ3JhbnRfdHlwZT11cm46aWV0ZjpwYXJhbXM6b2F1dGg6ABwFLXR5cGU6and0LWJlYXJlciZcbmFzc2VydGlvbj17c2lnbmVkAIFDEn0mXG5jbGllbnRfACUJAE8cACYGLQBRCQBjEwA_EABwDQCCHA59CgCDcAgAg2ALLT4AhBUGAINxDiBQT1NUIGh0dHBzOi8ve3Rva2VuIHVybH0Ag2IPACgQVmFsaWRhdGUgSldUcyBhbmRcbkFwcGx5AIR5B1BvbGljaWVzXG5Jc3N1ZSBuZXcgT0F1dGggQQCFJwZUb2tlbjpcbntcbiIAhToGXwB3BSI6ICJzZWNyZXQtAIEHBS14eXoiLFxuImV4cGlyZXNfaW4iOiAzMDAsXG4uLi5cbgCBZQcAgUoOAIFmBgCFWxBbAIYgCWtlbiByZXNwb25zZV0AghkUAIYjC3BwOiBSZXR1cm4Ahl8Ka2VuAIYSFg&s=qsd)

### Details about Authorization JWT

The authorization JWT contains the details a remote EHR's authorization server should need to know in order to provide data access. These include:

 * What patient record are we trying to access (`requested_record`, a FHIR Patient resource)
 * What data from the record are we trying to access (`requested_scopes`, e.g. "patient/*.read")
 * Who is the requesting user (`requesting_practitioner`, a FHIR Practitioner resource)
 * What is the level of assurance of the requesting user's identity (`acr`, e.g. NIST level 0-4)
 * What is the purpose of use (`reason_for_request`, treatment? payment? operations? research? ...)

It also contains claims to necessary to ensure the security of the exchange (expiration time, issuer, subject, a token identifier -- see https://tools.ietf.org/html/rfc7523 for deatils):


|claim |required? |description |
|------|----------|------------|
iss |required | URI rep requesting EHR's issuer URI.
sub |required | EHR A's id for the user on whose behalf this request is being made. Matches `requesting_practitioner.id`.
aud|required| EHR B authorization server's "token URL" (the same URL to which this authentication JWT will be posted)
exp|required|Expiration time integer for this authentication JWT, expressed in seconds since the "Epoch" (1970-01-01T00:00:00Z UTC). This time MUST be no more than five minutes in the future.
jti|required|A nonce string value that uniquely identifies this authentication JWT.

```
{
  "iss": "https://ehr-a.com",
  "sub": "128641521",
  "aud": "https://ehr-b.com/authorize",
  "acr": "http://nist.gov/id-proofing/level/3",
  "jit": "some-nonce-abc",
  "exp": 1422568860,
  "requested_record": {
    "resourceType": "Patient",
    "name": {
      "text": "Pauline Smith",
    },
    "address": {
      "postalCode": "94118"
    }
    "gender": "female",
    "birthDate": "1970-05-18"
  },
  "reason_for_request": "treatment",
  "requested_scopes": "patient/*.read",
  "requesting_practitioner": {
    "resourceType": "Practitioner",
    "id": "128641521",
    "identifier": [{
      "system": "https://ehr-a.com",
      "value": "123"
    },{
      "system": "https://nppes.cms.hhs.gov/",
      "value": "1770589525"
    }],
    "name": {
      "text": "Juri van Gelder"
    },
    "practitionerRole": [{
      "role": {
        "coding": [{
          "system": "http://snomed.info/sct",
          "code": "36682004",
          "display": "Physical therapist"
        }]}}]}}
```

### Details about Authentication JWT

The following claims are required (note the similarity to claims in the Authorization JWT, **except that `sub` here represents EHR A's `client_id` -- not the user on whose behalf the request is being made.**


|claim |required? |description |
|------|----------|------------|
iss |required | URI rep requesting EHR's issuer URI.
sub |required | The OAuth `client_id` by which EHR B know of EHR A. This is likely the same as `iss`.
aud|required|EHR B authorization server's "token URL" (the same URL to which this authentication JWT will be posted)
exp|required|Expiration time integer for this authentication JWT, expressed in seconds since the "Epoch" (1970-01-01T00:00:00Z UTC). This time MUST be no more than five minutes in the future.
jti|required|A nonce string value that uniquely identifies this authentication JWT.