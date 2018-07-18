## Searching by Contract

    /Contract?subject=<Organization FHIR id>

Then pull out `Contract[0].topic.valueReference` to get the Group id.

## Searching by Group

    /Group?code=attribution-list&characteristic-code=attributed-to&characteristic-reference=<Organization FHIR id>

This returns Groups directly, each with a Group id.