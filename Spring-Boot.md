# Spring Boot

Spring Boot integration: SenML support in Boot's mappers, SenML media types in HTTP request and response bodies, and
SenML schemas in springdoc-openapi documents.

## Starter

`jsenml-spring-boot-starter` brings the autoconfiguration, the Jackson JSON backend (`jsenml-json-jackson`) and
`spring-boot-starter-jackson`. Everything else is optional: the autoconfiguration picks it up at runtime when it is on
the classpath.

```kotlin
dependencies {
    implementation("io.github.jsenml:jsenml-spring-boot-starter:<version>")
    // optional, picked up at runtime
    implementation("io.github.jsenml:jsenml-cbor-jackson:<version>")
}
```

*   `jsenml-cbor-jackson` - SenML CBOR in Boot's `CBORMapper`;
*   `jsenml-json-gson` - SenML JSON in Boot's `Gson`, next to `spring-boot-starter-gson`;
*   springdoc-openapi - SenML schemas in API documents.

To avoid Jackson altogether, use `jsenml-spring-boot-autoconfigure` instead of the starter, next to the backends you
use.

`SenmlPack` and `SenmlRecord` then work in controllers like any other type:

```java
@RestController
@RequestMapping("/packs")
class PackController {

    @PostMapping(consumes = SenmlJsonCodec.MEDIA_TYPE)
    @ResponseStatus(HttpStatus.NO_CONTENT)
    void add(@RequestBody SenmlPack pack) {
        store.add(pack.resolve());
    }

    @GetMapping(produces = {SenmlJsonCodec.MEDIA_TYPE, SenmlCborCodec.MEDIA_TYPE})
    SenmlPack all() {
        return store.all();
    }
}
```

## Mappers

Each part is active only when its backend is on the classpath:

*   `SenmlJacksonAutoConfiguration` registers the Jackson modules in Boot's `JsonMapper` (`jsenml-json-jackson`)
    and `CBORMapper` (`jsenml-cbor-jackson`);
*   `SenmlGsonAutoConfiguration` registers `SenmlTypeAdapterFactory` in Boot's `Gson` (`jsenml-json-gson`).

Every registration is a customizer bean, a non-final class. Define a bean of the same type, e.g. of a subclass, to
replace it:

*   `SenmlJsonMapperBuilderCustomizer`, `SenmlCborMapperBuilderCustomizer`;
*   `SenmlGsonBuilderCustomizer`.

The Jackson customizers also register `SenmlViolationMixIn`, so a `SenmlViolation` is written and read as
`{"recordIndex":0,"reason":"..."}`. `SenmlViolationException.getViolations()` can be put in a response body as is, e.g.
in a `ProblemDetail` property. For another mapper, register it with
`addMixIn(SenmlViolation.class, SenmlViolationMixIn.class)`.

Boot's Jackson 2 support is deprecated for removal, so it is not autoconfigured. To use Jackson 2 with it, register
the SenML modules yourself in a `Jackson2ObjectMapperBuilderCustomizer`.

## Spring MVC and RestClient

HTTP message converters handle request and response bodies of Spring MVC, `RestClient` and `RestTemplate`:

*   `application/senml+json` works out of the box: Boot's JSON converter uses its mapper and accepts `+json` media types.
*   `application/senml+cbor` is handled by a converter using Boot's `CBORMapper`, added by
    `SenmlHttpMessageConvertersAutoConfiguration` when `jsenml-cbor-jackson` is on the classpath. It is added after all
    other converters, so they and the default media type of responses stay unchanged.

The CBOR converter is registered by two customizer beans, replaceable separately:

*   `SenmlCborServerHttpMessageConvertersCustomizer` - server converters (Spring MVC);
*   `SenmlCborClientHttpMessageConvertersCustomizer` - client converters (`RestClient`, `RestTemplate`).

Boot picks Jackson for JSON when it is on the classpath, and `spring-boot-starter-webmvc` brings it. To have Boot's
`Gson` handle JSON bodies instead, set `spring.http.converters.preferred-json-mapper=gson`.

## Spring WebFlux and WebClient

HTTP codecs handle request and response bodies of Spring WebFlux and `WebClient`:

*   `application/senml+json` works out of the box, as Boot's JSON codecs use its `JsonMapper`.
*   `application/senml+cbor` needs the application's own `CodecCustomizer`. Boot builds the CBOR codecs with a new mapper,
    without SenML support, and they accept `application/cbor` only.

Spring's Jackson CBOR encoder also rejects every `encode` call as unsupported stream encoding, including single
values such as response bodies, so the customizer uses an encoder that encodes those with `encodeValue`.
[`example-webflux`][example-webflux] shows both:

```kotlin
@Bean
fun senmlCodecCustomizer(cborMapper: CBORMapper) = CodecCustomizer {
    val defaults = it.defaultCodecs()
    val senmlCbor = MediaType.parseMediaType(SenmlCborCodec.MEDIA_TYPE)
    defaults.jacksonCborDecoder(JacksonCborDecoder(cborMapper, MediaType.APPLICATION_CBOR, senmlCbor))
    defaults.jacksonCborEncoder(SingleValueCborEncoder(cborMapper, MediaType.APPLICATION_CBOR, senmlCbor))
}
```

This replaces the default CBOR codecs of the whole application, which is why JSenML leaves it to you instead of
autoconfiguring it.

## springdoc-openapi

With Swagger Core on the classpath, as it is with springdoc-openapi, `SenmlSwaggerAutoConfiguration` registers a
`SenmlModelConverter` bean, which springdoc-openapi picks up. It describes `SenmlPack` and `SenmlRecord` in their
SenML representation (`bn` instead of `baseName`), as reusable `SenmlPack` and `SenmlRecord` components. Define a
`SenmlModelConverter` bean, e.g. of a subclass, to replace it.

`SenmlModelConverter` depends on Swagger Core only, so outside of Spring it can be registered with
`ModelConverters.getInstance().addConverter(new SenmlModelConverter())`.

## Test slices

The autoconfiguration is registered for Spring Boot's test slices too, so SenML works in them without extra setup:

*   `@JsonTest`, `@WebMvcTest`, `@WebFluxTest`, `@RestClientTest` and `@WebClientTest` - SenML in Boot's Jackson mappers
    and `Gson`;
*   `@WebMvcTest` and `@RestClientTest` - the `application/senml+cbor` HTTP message converter.

## Properties

*   `jsenml.enabled` - `false` disables all JSenML autoconfiguration; default `true`.
*   `jsenml.converter.cbor.enabled` - `false` disables the `application/senml+cbor` HTTP message converter; default
    `true`.

[example-webflux]: https://github.com/jsenml/jsenml-spring/tree/main/examples/example-webflux
