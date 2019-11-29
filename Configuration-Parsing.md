**Package** `/app/config`

### Overview

Catalyst uses a single **Config** object that holds more fine grained configuration objects. It looks like this.
```go
    type Config struct {
	AppConfig      AppConfig
	DBConfig       DBConfig
	LogConfig      LogConfig
	ServicesConfig []ServiceConfig
}
```

All configurations reside in `/config` directory as `.yaml` files. Such a `.yaml` file is represented with a struct in the `config` package. For an example all app configurations are in `/config/app.yaml` file and the corresponding config object for the file is in `/app/config/` package and it looks like this.
```go
    type AppConfig struct {
	Name     string       `yaml:"name"`
	Mode     string       `yaml:"mode"`
	Host     string       `yaml:"host"`
	Port     int          `yaml:"port"`
	Timezone string       `yaml:"timezone"`
	Metrics  MetricConfig `yaml:"metrics"`
}
```

### Parsing

When parsing configurations the parser will look for configurations in the specified directory (by default this is `/config`). Once parsed it will populate and return the `Config` object.
