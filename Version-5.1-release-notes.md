In this release:

A new value in the `PayloadFormat` enum: `PayloadFormat.FormUrlEncoded` and all the supporting code to make it work, i.e. handle turning an object into a `POST` body in `application/x-www-form-urlencoded` format. 

This format has the limitation that it is a collection of `name=value` pairs and so is not suitable for complex or deeply nested objects – for these cases we already support json and xml post bodies.  But it is preferred by some `POST` endpoints where security is important, as the names and values are fed into the Oauth signature, so changes to the form-urlencoded data will invalidate the request's authorisation.


e.g to produce a form-url encoded body like `“Id=42&Name=Fred”` you would do:

```
var data = new EndpointPayload { Id = 42, Name = “Fred” };

var request = _api.Create<SomeEndpoint>()
	.WithPayload(data, PayloadFormat.FormUrlEncoded);