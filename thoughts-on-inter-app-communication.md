## How do apps communicate with the EHR's UX (and each other)?

For apps that run embedded inside the EHR, there are some key use cases SMART doesn't address today:

1. Learning about change of context, or system shutdown. Apps should have a way to learn when they are about to be closed, (e.g. when patient context changes), so they can have an opportunity to save any unfinished business.

2. Learning about ongoing events in the EHR. Some apps that run in the context of an EHR session could benefit from knowing about the stream of events occurring in the frame around them (navigation to an e-prescribing page; creation of a new note; prescription of a new drug).

3. Coordinating with other apps. When multiple apps are running simultaneously inside of the EHR, they might want to communicate with one another to help coordinate activity.

4. Allowing an app to communicate UX-relevant results back to the EHR, e.g. a decision-support recommendation, or an "I'm done signal". (Note that apps can communicate clinical data via the FHIR REST API — e.g. by `POST`ing a `CommunicationRequset` or a new clinical note.)

---

## A *de minimus* approach

We publish a client-side "message bus" library that implements a simple messaging API. Under the hood it's powered by establishing a `window.postMessage` channel with `window.opener || window.parent` (though the publication channels could expand over time, if needed). 

#### Subscribe to messages to the message bus

This function API the app to subscribe to messaging events from the EHR that match a hierarchical topic. Topics consist of a `.`-separated path, and subscriptions match based on exact path or `*` wildcard segments.

When a new message arrives with a matching topic, the registered callback is invoked with a single argument (the relevant data).
```js

var topic = "context.*";

SMART
  .messageBus
  .subscribe(topic, onTopic)
  .catch(failedSubscription)
```

Where `onTopic` is a function like:

```js
function onTopic(data){
  console.log("saw an event: ", topic, data);
}
```

A client can unsubscribe via:

```js
SMART
  .messageBus
  .unsubscribe(topic, onTopic)
```


#### Publish a message

```js
SMART
  .messageBus
  .publish(topic, data)
```

This function allows the app to publish messaging events to the EHR.

## Rationale

Using a `postMessage`-based message bus allows flexible, standards-based integration that works across windows and frames, and should be readily supportable in custom browser widgetse for thick-client EHRs.
 
## Applying to the use cases above

1. Learning about change of context, or system shutdown. EHR publishes a message with a topic of `context.change` and data of `{"patient": "123"}`. Or a topic of `command.close`.

2. Learning about ongoing events in the EHR. EHR publishes events on an ongoing basis such as topic of `navigation` with data of `{"from": "face-sheet", "to": "document-list"}`, or a topic of `prescription.new` with data of `{"resourceType": "MedicationPrescription", ...}`. Unless these events and navigation points are substantially standardized, this may have little value.

3. Coordinating with other apps. In this case, totally ad-hoc events, published by a given app and subscribed from others, might be useful in their own right. Even if they weren't standardized in any why.  There is value in standardizing a mechanism to pass SMART context information (IE patient and provider information as well as the id_token and access_token) between SoF applications.  There could be a situation where developers build small SoF applications that can support being launched to directly, as well as embedded in a parent application.  Things like risk score calculators could be such a use case case.

4. Allowing an app to communicate UX-relevant results back to the EHR.

For example, an app could notify the EHR that it's done by sending:

```js
SMART
  .messageBus
  .publish("status.done")
```

An app could also pass along hints or instructions about what the EHR should do next, as in:

```js
SMART
  .messageBus
  .publish("status.done", {
    navigateTo: "medication.prescribe",
    recommendations: [{
      create: {
        resourceType: "MedicationOrder",
        medicationCodeableConcept: {
          coding: [{
            display: "Hydrochlorothiazide 12.5 MG Oral Capsule",
            system: "http://www.nlm.nih.gov/research/umls/rxnorm",
            code: "199903"
          }]
        }
      }
    }]
  })
```