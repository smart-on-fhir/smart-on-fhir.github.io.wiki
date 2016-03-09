## How do apps communicate with the EHR's UX and each other?

**Note: I think we should rewrite these to avoid requiring apps to pull in JS from the EHR **

For apps that run embedded inside the EHR, there are some key use cases SMART doesn't address today:

1. Learning about change of context, or system shutdown. Apps should have a way to learn when they are about to be closed, (e.g. when patient context changes), so they can have an opportunity to save any unfinished business.

2. Learning about ongoing events in the EHR. Some apps that run in the context of an EHR session could benefit from knowing about the stream of events occurring in the frame around them (navigation to an e-prescribing page; creation of a new note; prescription of a new drug).

3. Coordinating with other apps. When multiple apps are running simultaneously inside of the EHR, they might want to communicate with one another to help coordinate activity.

4. Allowing an app to communicate UX-relevant results back to the EHR, e.g. a decision-support recommendation, or an "I'm done signal". (Note that apps can communicate clinical data via the FHIR REST API -- e.g. by POSTing a `CommunicationRequset` or a new clinical note.)

---

## A *de minimus* approach

At launch time, the EHR's `access_token` response already contains some EHR UX-specific data, including the URL for a set of stylesheet properties. This response could be augmented with another field:

```
  "smart_messaging_js": "https://my-ehr.example.org/prod/ehr-messaging.js"
```

This property indicates the URL of a JavaScript file the app can dynamically include (at launch time) to provide a global `SMART` object with the following capabilities:

#### SMART.subscribe(topic, callback)

This function allows the app to subscribe to messaging event from the EHR. When a new event arrives, it invokes the registered `callback(topic, data)`, including the relevant data.


#### SMART.publish(topic, data)

This function allows the app to publish messaging events to the EHR.

## Rationale

This de-coupling allows the app to use a consistent interface even across diverse infrastructures where, for example:

 * Some EHRs embed a browser widget in a thick-client frame, where new functions can be programmatically added to the `window` object from the embedding framework.

 * Some EHRs run in a browser where the `window` object of a launched app can't be altered without client opt-in.

The thick-client-embedded apps might simply bridge to the thick-client via inter-process communication, where the browser-embedded apps might use a web socket to talk to the EHR's server. But by abstracting the process out to the point where the app just includes a single JavaScript file, these differences can be made invisible to the app. A consistent interface is provided in either case.
 
## Applying to the use cases above


1. Learning about change of context, or system shutdown. EHR publishes a message with a topic of `context-change` and data of `{"patient": "123"}`. Or a topic of `close-app`.

2. Learning about ongoing events in the EHR. EHR publishes events on an ongoing basis such as topic of `navigation` with data of `{"from": "face-sheet", "to": "document-list"}`, or a topic of `new-prescription` with data of `{"resourceType": "MedicationPrescription", ...}`. Unless these events and navigation points are substantially standardized, this may have little value.

3. Coordinating with other apps. In this case, totally ad-hoc events, published by a given app and subscribed from others, might be useful in their own right. Even if they weren't standardized in any why.

4. Allowing an app to communicate UX-relevant results back to the EHR. For example, an app could notify the EHR that it's done by sending topic `app-done`. Perhaps with some data indicating a status.