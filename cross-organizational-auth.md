## Thinking about Cross-organization Data Access

This is a first-pass sketch. The approach relies on https://tools.ietf.org/html/rfc7523 for two purposes:

1. JWT Client Authentication
2. JWT Authorization Grants

### Open questions / discussion

##### Server-to-server vs. a browser-based OAuth flow?
This proposal allows one EHR system to interact directly with another, on a user's behalf. Alternatively, we could actively involve the user with an in-browser flow. There are trade-offs here, but in our estimation usability was key (fewer steps for the user, and a more integrated experience).


##### Need for authentication JWT *and* authorization JWT?

An authorization JWT could be used to authenticate the client, too. We've chosen to use a separate authentication claim because we can imagine downstream use cases where a third party might generate an authorization JWT to be presented by an authenticated app. And we wanted one consistent set of processing rules regardless. But this may be over-engineering ([YAGNI](https://en.wikipedia.org/wiki/You_aren't_gonna_need_it)?).

##### Extract patient matching?

The design below is silent about how patient matching should occur. It might be worth factoring the "match" step into a separate operation, which would then be called like:

1. EHR A calls EHR B's "match" to obtain a match iD (opaque string representing the match).
2. EHR A passes the match string as a claim in the authorization JWT (rather than including a `Patient` resource directly.

### High-level interaction

![seq diagram](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=T3ZlciBFSFIgQSBBcHA6IFdhbnRzIGFjY2VzcyB0byBhbgAZBUIgUmVzb3J1Y2UKACQJIC0-ADIIdXRoeiBTZXJ2ZXI6IEluaXRpYXRlIHJlcXVlc3QgKGRldGFpbHMgb3V0IG9mIGJhbmQpCgpub3RlIG8AdQsAOQ1NZWQAOA1pbiBhY2NvcmRhbmNlIHdpdGgAgTAHcG9saWNpZXMuICAANB9QcmVwYXIAgQ8JOlxuIDEuIENyZWF0ZSBhbmQgc2lnbiBhdXRob3JpemF0aW9uIEpXVCBcbiAyABIWZW50aWMAIAkKfSAtLT4AQAYAgRwFYXBwJ3MgcHJpdmF0ZSBrZXkgKFJTQSBTSEEtMjU2KQoKAIJFCACCNQstPgCCagYAgkYOIFBPU1QgaHR0cHM6Ly97dG9rZW4gdXJsfQCBUyBPU1QgYm9keTogXG5ncmFudF90eXBlPXVybjppZXRmOnBhcmFtczpvYXV0aDoAHAUtdHlwZTpqd3QtYmVhcmVyJlxuYXNzZXJ0aW9uPXtzaWduZWQAghMSfSZcbmNsaWVudF8AJQkATxwAJgYtAFEJAGMTAD8QAHANAIJsDn0KAIQ_EACCMRBWYWxpZGF0ZSBKV1RzAA0hSXNzdWUgbmV3IE9BdXRoIEEAhgoGVACCcgUAhHwOXG4AhQMJQgCFAwk6XG57XG4iAIZBBl8AgykFIjogInNlY3JldC0AgzkFLXh5eiIsXG4iZXhwaXJlc19pbiI6IDMwMCxcbi4uLlxufQCBMyAgUmVjb3JkIGFjAIUlBWFzIGEgZGlzY2xvc3VyZSBvZiBQSEkuICAAhGAGAIREDgCEYAYAhyoQWwCHbwlrZW4gcmVzcG9uc2VdAIUTFACHcgtwcDogUmV0dXIAhx0FADYKAIdgF04Ah2cQcHA6ICBVc2UAMA50b1xucmV0cmlldmUgRkhJUiByZXNvdXJjZQCGLQkAiHkKQgAcBgCGJQlHRQCGIgtmaGlyIGJhc2UgdXJpfS9QYXRpZW50LzEyMwCCEggAMgsAgUkPIFtyAIFUBgB1CF0K&s=qsd)

[edit](http://www.websequencediagrams.com/?lz=T3ZlciBFSFIgQSBBcHA6IFdhbnRzIGFjY2VzcyB0byBhbgAZBUIgUmVzb3J1Y2UKACQJIC0-ADIIdXRoeiBTZXJ2ZXI6IEluaXRpYXRlIHJlcXVlc3QgKGRldGFpbHMgb3V0IG9mIGJhbmQpCgpub3RlIG8AdQsAOQ1NZWQAOA1pbiBhY2NvcmRhbmNlIHdpdGgAgTAHcG9saWNpZXMuICAANB9QcmVwYXIAgQ8JOlxuIDEuIENyZWF0ZSBhbmQgc2lnbiBhdXRob3JpemF0aW9uIEpXVCBcbiAyABIWZW50aWMAIAkKfSAtLT4AQAYAgRwFYXBwJ3MgcHJpdmF0ZSBrZXkgKFJTQSBTSEEtMjU2KQoKAIJFCACCNQstPgCCagYAgkYOIFBPU1QgaHR0cHM6Ly97dG9rZW4gdXJsfQCBUyBPU1QgYm9keTogXG5ncmFudF90eXBlPXVybjppZXRmOnBhcmFtczpvYXV0aDoAHAUtdHlwZTpqd3QtYmVhcmVyJlxuYXNzZXJ0aW9uPXtzaWduZWQAghMSfSZcbmNsaWVudF8AJQkATxwAJgYtAFEJAGMTAD8QAHANAIJsDn0KAIQ_EACCMRBWYWxpZGF0ZSBKV1RzAA0hSXNzdWUgbmV3IE9BdXRoIEEAhgoGVACCcgUAhHwOXG4AhQMJQgCFAwk6XG57XG4iAIZBBl8AgykFIjogInNlY3JldC0AgzkFLXh5eiIsXG4iZXhwaXJlc19pbiI6IDMwMCxcbi4uLlxufQCBMyAgUmVjb3JkIGFjAIUlBWFzIGEgZGlzY2xvc3VyZSBvZiBQSEkuICAAhGAGAIREDgCEYAYAhyoQWwCHbwlrZW4gcmVzcG9uc2VdAIUTFACHcgtwcDogUmV0dXIAhx0FADYKAIdgF04Ah2cQcHA6ICBVc2UAMA50b1xucmV0cmlldmUgRkhJUiByZXNvdXJjZQCGLQkAiHkKQgAcBgCGJQlHRQCGIgtmaGlyIGJhc2UgdXJpfS9QYXRpZW50LzEyMwCCEggAMgsAgUkPIFtyAIFUBgB1CF0K&s=qsd)

### Details about Authorization JWT

The authorization JWT contains the details a remote EHR's authorization server should need to know in order to provide data access. These include:

 * Patient record we're trying to access (`requested_record`, a FHIR Patient resource)
 * Data required (`requested_scopes`, e.g. "patient/*.read")
 * Requesting user (`requesting_practitioner`, a FHIR Practitioner resource)
 * Level of assurance of the requesting user's identity (`acr`, e.g. NIST level 0-4)
 * Reason for request (`reason_for_request`, treatment? payment? research? ...)

It also contains claims to necessary to ensure the security of the exchange (expiration time, issuer, subject, a token identifier -- see https://tools.ietf.org/html/rfc7523 for deatils):


|claim |required? |description |
|------|----------|------------|
iss |required | Requesting EHR's issuer URI.
sub |required | EHR A's id for the user on whose behalf this request is being made. Matches `requesting_practitioner.id`
aud|required| EHR B authorization server's "token URL" (the same URL to which this authentication JWT will be posted)
exp|required|Expiration time integer for this authentication JWT, expressed in seconds since the "Epoch" (1970-01-01T00:00:00Z UTC). This time MUST be no more than five minutes in the future
jti|required|A nonce string value that uniquely identifies this authentication JWT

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

The following claims are required. Note the similarity to claims in the Authorization JWT, **except that `sub` here represents EHR A's `client_id` -- not the user on whose behalf the request is being made.**


|claim |required? |description |
|------|----------|------------|
iss |required | Requesting EHR's issuer URI
sub |required | The OAuth `client_id` by which EHR B knows EHR A. This is likely the same as `iss`
aud|required|EHR B authorization server's "token URL" (the same URL to which this authentication JWT will be posted)
exp|required|Expiration time integer for this authentication JWT, expressed in seconds since the "Epoch" (1970-01-01T00:00:00Z UTC). This time MUST be no more than five minutes in the future
jti|required|A nonce string value that uniquely identifies this authentication JWT