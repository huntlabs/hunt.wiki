
## test.config
```conf
app.name = Hunt
app.version = 1.0
app.description = Shanghai Putao Inc.

[dev]
app.buildMode = dev

[release]
app.buildMode = release

```

## Settings model
```D
@Configuration("app")
class TestConfig
{
    string name = "Kiss";
    string buildMode = "deve";
    string description;
    @Value("version")
    string ver = "1.0";
}
```

## Demo
```D
ConfigBuilder builder = new ConfigBuilder("test.config", "release");
TestConfig config = builder.build!(TestConfig)();

assert(config.name == "Hunt", config.name);
assert(config.ver == "1.0", config.time);
assert(config.buildMode == "release", config.name);
```