**Package** `/app/response`

A transformer is used to intercept the response and to map internal data structures to outgoing JSON formats.

All transformers should implement the `TransformerInterface`.
```go
package response

// TransformerInterface is the interface implemented by all transformers.
type TransformerInterface interface {

	// TransformAsObject map data to a transformer object.
	TransformAsObject(data interface{}) interface{}

	// TransformAsCollection map data to a collection of transformer objects.
	TransformAsCollection(data interface{}) interface{}
}
```

Following is an example.
```go
package transformers

import (
	"github.com/kosatnkn/catalyst/app/transport/response"
	"github.com/kosatnkn/catalyst/domain/entities"
)

// SampleTransformer is used to transform sample
type SampleTransformer struct {
	ID   int    `json:"transformed_id"`
	Name string `json:"transformed_name"`
}

// NewSampleTransformer creates a new instance of the transformer.
func NewSampleTransformer() response.TransformerInterface {
	return &SampleTransformer{}
}

// TransformAsObject map data to a transformer object.
func (t *SampleTransformer) TransformAsObject(data interface{}) interface{} {

	var sample = data.(entities.Sample)

	return SampleTransformer{
		ID:   sample.ID,
		Name: sample.Name,
	}

}

// TransformAsCollection map data to a collection of transformer objects.
func (t *SampleTransformer) TransformAsCollection(data interface{}) interface{} {

	var tr []SampleTransformer

	for _, sample := range data.([]entities.Sample) {
		tr = append(tr, t.TransformAsObject(sample).(SampleTransformer))
	}

	return tr
}
```

The transformer will be used as follows.
```go
// transform
tr := response.Transform(sample, transformers.NewSampleTransformer(), false)

// send response
response.Send(w, tr, http.StatusOK)
```
