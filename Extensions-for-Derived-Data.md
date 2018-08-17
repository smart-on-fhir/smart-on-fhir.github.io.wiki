# Background
Shared thoughts on how to represent resources that have been produced by things like NLP pipelines on free-text note (to extract, say, conditions), or OCR from a faxed note, or risk assessments derived from ML algorithms.

# Extensions in use today
For each extension include: source organization, the use case for which the extension or tag is employed, the implementation (e.g., extension or tag URI used, and where the tag or extension is allowed to appear including the resources or elements that can be annotated). If possible, please also include an example of its use.

## Spontaneous Generation (Example)
*Source: Josh's imagination.*  

*Use case*: This is a fake extension used for resources that occasionally [appear, fully-formed, out of the aether](https://en.wikipedia.org/wiki/Spontaneous_generation) that fills the interstices of our data ingestion pipelines.  

*Implementation*: When we find resources like this, we tag them with `{"system": "https://fhir.example.org", "code": "spontaneously-generated"}`.  

*Example*: For example, we found this dust mite:

```
{
  "resourceType": "Substance",
  "id": "f201",
  "meta": {
    "tag": [
      {
        "system": "https://fhir.example.org",
        "code": "spontaneously-generated"
      }
    ]
  },
  "code": {
    "coding": [
      {
        "system": "http://snomed.info/sct",
        "code": "406466009",
        "display": "House dust allergen"
      }
    ]
  }
}
```