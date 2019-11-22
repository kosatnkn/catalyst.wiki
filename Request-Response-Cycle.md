### Overview
Here is the request, response cycle that Catalyst works with. We will discuss implementation details of each of these parts in details in the following sections.

```text
     + -------- +                + ------- +
     | RESPONSE |                | REQUEST |
     + -------- +                + ------- +
          /\                         ||
          ||                         \/
          ||                  + ------------ +  =>  + ---------- +
          ||                  |    Router    |      | Middleware |
          ||                  + ------------ +  <=  + ---------- +
          ||                             ||
          ||                             ||
     + --------------------------- +     ||
     | Transformer | Error Handler |     ||
     + --------------------------- +     ||
                                /\       ||
                                ||       \/
                            + -------------- +  =>  + -------------------- +
                            |   Controller   |      | Unpacker | Validator |
                            + -------------- +  <=  + -------------------- +
                                /\       ||
                                ||       \/
                            + -------------- +
                            |    Use Case    |
                            + -------------- +
                                /\       ||
                                ||       \/
              ______________________________________________
               + ------- +    + ---------- +    + ------- +
               | Adapter |    | Repository |    | Service |
               + ------- +    + ---------- +    + ------- +
                  /\  ||         /\    ||          /\  ||
                  ||  \/         ||    \/          ||  \/
               + ------- +    + ---------- +    + ------- +
               | Library |    |  Database  |    |   APIs  |
               + ------- +    + ---------- +    + ------- +
```

A request goes through the following stages in sequence.

- Router/Middleware
- Controller (coming in)
- Unpacker
- Validator
- Map to Entities
- UseCase 
- Controller (going out)
- Transformer/Error Handler


### Router
`Catalyst` uses [gorilla/mux](https://github.com/gorilla/mux) as the router.


### Middleware
Middleware is also from gorilla/mux. Middleware are attached to the router and these middleware will run every time a request comes to the router.


### Controller
Controllers contain handler functions of routes. They have the following signature. The best example to demonstrate this is the edit function as it covers almost all steps in the handling sequence (the step that is missing is the `transformation` because edits do not return data).
```go
// Edit updates an existing sample entry.
func (ctl *SampleController) Edit(w http.ResponseWriter, r *http.Request) {

	// get the context
	ctx := r.Context()

	// append a prefix value to the context passed within the request
	ctx = globals.AppendToContextPrefix(ctx, "SampleController.Edit")

	// unpack request
	sampleUnpacker := unpackers.NewSampleUnpacker()
	err := request.Unpack(r, sampleUnpacker)
	if err != nil {
		response.Error(ctx, w, err, ctl.container.Adapters.Log)
		return
	}

	// get id from request
	vars := mux.Vars(r)
	id, _ := strconv.Atoi(vars["id"])

	// validate request parameters
	errs := ctl.container.Adapters.Validator.ValidateField(id, "required,gt=0")
	if errs != nil {
		response.Error(ctx, w, errs, ctl.container.Adapters.Log)
		return
	}

	// validate unpacked data
	errs = ctl.container.Adapters.Validator.Validate(sampleUnpacker)
	if errs != nil {
		response.Error(ctx, w, errs, ctl.container.Adapters.Log)
		return
	}

	// bind unpacked data to entities
	sample := entities.Sample{
		ID:       id,
		Name:     sampleUnpacker.Name,
		Password: sampleUnpacker.Password,
	}

	// edit
	err = ctl.sampleUseCase.Edit(ctx, sample)
	if err != nil {
		response.Error(ctx, w, err, ctl.container.Adapters.Log)
		return
	}

	// send response
	response.Send(w, nil, http.StatusNoContent)
}
```

A handler function **controls** the flow of actions from request to response.
- Unpacks the request body in to an **Unpacker** object
- Validates the unpacked data
- Maps data in unpackers or in the request to domain entity objects
- Pass data in to use cases
- Transform data that is returned by use cases
- Handle errors using a global error handler


### Unpacker
The unpacker is the **input boundary** for data coming through the request. It is a struct with json mapping and validation tags for the incoming data. The request package has a `request.Unpack(r, unpacker)` method to unpack the request body in to an unpacker object.
```go
    // unpack request
	sampleUnpacker := unpackers.NewSampleUnpacker()
	err := request.Unpack(r, sampleUnpacker)
	if err != nil {
		response.Error(ctx, w, err, ctl.container.Adapters.Log)
		return
	}
```

### Validator
Validator validates the unpacked data using the rules provided in the unpacker. Apart from validating unpackers the validator can also validate single fields.
```go
    // validate request parameters
	errs := ctl.container.Adapters.Validator.ValidateField(id, "required,gt=0")
	if errs != nil {
		response.Error(ctx, w, errs, ctl.container.Adapters.Log)
		return
	}

	// validate unpacked data
	errs = ctl.container.Adapters.Validator.Validate(sampleUnpacker)
	if errs != nil {
		response.Error(ctx, w, errs, ctl.container.Adapters.Log)
		return
	}
```


### Error Handler
Errors needs to be bubbled up until the controller layer where they can be passes to the global error handler which resides in the `response` package.
```go
    if errs != nil {
		response.Error(ctx, w, errs, ctl.container.Adapters.Log)
		return
	}
```


### Transformer
Transformer is the **output boundary** for data going out through the response. It will transform data provided by use cases to suit the end user needs.
```go
    // get data
	sample, err := ctl.sampleUseCase.GetByID(ctx, id)
	if err != nil {
		response.Error(ctx, w, err, ctl.container.Adapters.Log)
		return
	}

	// transform
	tr := response.Transform(sample, transformers.NewSampleTransformer(), false)

	// send response
	response.Send(w, tr, http.StatusOK)
```


### UseCases
All business logic resides inside use cases. They should only use domain entities, slices of domain entities or base types to communicate with the outside world.

> NOTE: Avoid using maps to pass data from and to use cases as it will beat the purpose of having domain entities.


### Repositories
Wrappers around database tables. Needs to be injected in to the use case.


### Adapters
Wrappers around third party libraries. Needs to be injected in to the use case.


### Services
Wrappers around third party web APIs. Needs to be injected in to the use case.
