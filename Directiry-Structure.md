The complete directory structure of Catalyst is as follows.

Catalyst follows the following set of rules when naming directories and files.
- All directory names are in **LOWER CASE**
- Use separate files for separate structs and interfaces (Only a single struct or interface can be withing a file)
- Use **PASCAL CASE** to name a file that has a **struct** or an **interface**
- Use **LOWER SNAKE CASE** for files that only has functions
- USE **LOWER SNAKE CASE** for configuration file names 

```text
catalyst
    ├── app/
    |   ├── config/
    |   |   ├── Config.go
    |   |   ├── parser_test.go
    |   |   ├── parser.go
    |   |   ├── reader_test.go
    |   |   └── reader.go
    |   ├── container/
    |   |   ├── Container.go
    |   |   ├── resolver_adapters.go
    |   |   ├── resolver_repositories.go
    |   |   ├── resolver_services.go
    |   |   └── resolver.go
    |   ├── errors/
    |   |   └── ServerError.go
    |   ├── http/
    |   |   ├── controllers/
    |   |   |   └── SampleController.go
    |   |   ├── error/
    |   |   |   ├── formatter.go
    |   |   |   └── handler.go
    |   |   ├── errors/
    |   |   |   ├── MiddlewareError.go
    |   |   |   └── ValidationError.go
    |   |   ├── transformers/
    |   |   |   ├── ErrorTransformer.go
    |   |   |   └── ValidationErrorTransformer.go
    |   |   ├── metrics/
    |   |   |   └── metrics.go
    |   |   ├── middleware/
    |   |   |   ├── MetricsMiddleware.go
    |   |   |   ├── RequestAlterMiddleware.go
    |   |   |   └── RequestCheckerMiddleware.go
    |   |   ├── request/
    |   |   |   ├── unpackers/
    |   |   |   |   └── SampleUnpacker.go
    |   |   |   ├── unpacker.go
    |   |   |   └── UnpackerInterface.go
    |   |   └── response/
    |   |   |   ├── mappers/
    |   |   |   |   ├── Data.go
    |   |   |   |   └── Error.go 
    |   |   |   ├── transformers/
    |   |   |   |   ├── ErrorTransformer.go
    |   |   |   |   ├── SampleTransformer.go
    |   |   |   |   ├── TransformerInterface.go
    |   |   |   |   └── ValidationErrorTransformer.go
    |   |   |   ├── responder.go
    |   |   |   ├── transformer.go
    |   |   ├── router/
    |   |   |   └── router.go
    |   |   ├── server/
    |   |   |   └── runner.go
    |   ├── metrics/
    |   |   ├── registerer.go
    |   |   └── server.go
    |   ├── splash/
    |   |   ├── shower.go
    |   |   └── styles.go
    |   └── validator/
    |       └── validator.go
    ├── config/
    |   ├── app.yaml
    |   ├── database.yaml
    |   ├── logger.yaml
    |   └── services.yaml
    ├── doc/
    |   └── api/
    |       ├── openapi.yaml
    |       └── README.md
    ├── domain/
    |   ├── boundary/
    |   |   ├── adapters/
    |   |   |   ├── DBAdapterInterface.go
    |   |   |   ├── DBTxAdapterInterface.go
    |   |   |   ├── LogAdapterInterface.go
    |   |   |   └── ValidatorAdapterInterface.go
    |   |   ├── repositories/
    |   |   |   └── SampleRepositoryInterface.go
    |   |   └── services/
    |   |       └── SampleServiceInterface.go
    |   ├── entities/
    |   |   └── Sample.go
    |   ├── errors/
    |   |   └── DomainError.go
    |   ├── globals/
    |   |   └── context.go
    |   └── usecases/
    |       └── sample/
    |           ├── creator.go
    |           ├── deleter.go
    |           ├── error.go
    |           ├── fetcher.go
    |           ├── Sample.go
    |           └── updater.go
    ├── externals/
    |   ├── adapters/
    |   |   ├── LogAdapter.go
    |   |   ├── PostgresAdapter.go
    |   |   ├── PostgresTxAdapter.go
    |   |   └── ValidatorAdapter.go
    |   ├── errors/   
    |   |   ├── AdapterError.go
    |   |   ├── RepositoryError.go
    |   |   └── ServiceError.go
    |   ├── repositories/
    |   |   └── SampleRepository.go
    |   └── services/
    |       └── SampleService.go
    ├── logs/
    |   └── .gitignore
    ├── .gitignore
    ├── .travis.yaml
    ├── doc.go
    ├── LICENSE
    ├── README.md
    ├── go.mod
    ├── go.sum
    ├── LICENSE
    ├── main.go
    └── README.md
```