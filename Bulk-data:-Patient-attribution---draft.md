As work on https://github.com/smart-on-fhir/fhir-bulk-data-docs proceeds, we're making progress toward a standards-based way to export data for groups of patients, all at once. The Bulk Data specification leaves some important things out of scope -- especially things that are important for shared risk agreements. As part of these agreements, providers receive three critical types of data:

1. *Patient attribution* defines the patients for which the organization is responsible.
2. *Paid claims* describe the attributed patients' utilization of healthcare. 
3. *Quality measures* are the shared understanding of metrics defined in the shared risk contract.

## Patient attribution
A health plan determines the patients that are attributed to a specific provider and communicates the patient's identity through demographics, one or more payer-defined member ids, dates of attribution start and end dates, dates of coverage and the responsible organization and/or individual. Typically, the availability of the data is specified as part of the shared risk contract and is monthly or quarterly.

### Client determines Organization by querying Payer FHIR server
`/Organization?id=<TIN or NPI>`

```
{
  "resourceType": "Organization",
  "id": "goodhealth-7xtebfkae",
  "identifier": [
    {
      "system": "2.16.840.1.113883.4.4",
      "value": "taxid-123"
    }
  ],
  "name": "Good Health Clinic"
}
```

### Client retrieve contracts for its organization
`/Contract?subject=<Organization FHIR id>`

```
{
  "resourceType": "Contract",
  "id": "VBC-123",
  "identifier": {
    "system": "http://happyvalley.com/contract",
    "value": "12347"
  }
  "subject": [
    {
      "reference": "Organization/goodhealth-7xtebfkae",
      "display": "Good Health Clinic"
    },
  "topic": [
    {
      "reference": "Group/goodhealthroster",
      "display": "Attribution roster for Good Health Clinic"
    }
}
```

### Client exports data for the Group specified in `Contract.topic`
`/Group/goodhealthroster/$export?_since=2018-07-01T00:00:00Z`

Per the [bulk data api spec](https://github.com/smart-on-fhir/fhir-bulk-data-docs/blob/master/export.md#endpoint---group-of-patients), the `$export` operation returns the supported and authorized resources. Specifically:

#### Patient
A file of Patient resources contain the attributed patients' demographics and any known mrns.

#### Coverage
A file of Coverage resources contain the attributes patients' payer member identifiers, dates of coverage, etc.