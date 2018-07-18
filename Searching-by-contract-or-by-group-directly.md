## Searching by Contract

    /Contract?subject=<Organization FHIR id>

Then pull out `Contract[0].topic.valueReference` to get the Group id.

## Searching by Group

    /Group?code=attribution-list&characteristic-reference=<Organization FHIR id>