# Spring Boot

Spring Boot integration: SenML support in Boot's mappers, SenML media types in HTTP request and response bodies, and
SenML schemas in springdoc-openapi documents.

## Starter

`jsenml-spring-boot-starter` brings the autoconfiguration and the Jackson JSON backend (`jsenml-json-jackson`). It does
not bring Spring Boot, so the version of Boot is the one of your application. Add `spring-boot-starter-jackson`
yourself, or a starter that includes it, e.g. `spring-boot-starter-webmvc`. Everything else is optional: the
autoconfiguration picks it up at runtime when it is on the classpath.

```kotlin
dependencies {
    implementation("io.github.jsenml:jsenml-spring-boot-starter:<version>")
    implementation("org.springframework.boot:spring-boot-starter-jackson")
    // optional, picked up at runtime
    implementation("io.github.jsenml:jsenml-cbor-jackson:<version>")
}
```

*   `jsenml-cbor-jackson` - SenML CBOR in Boot's `CBORMapper`;
*   `jsenml-json-gson` - SenML JSON in Boot's `Gson`, next to `spring-boot-starter-gson`;
*   springdoc-openapi - SenML schemas in API documents.

To avoid Jackson altogether, use `jsenml-spring-boot-autoconfigure` instead of the starter, next to the backends you
use.

## BOM

`jsenml-spring-boot-bom` manages the versions of the JSenML modules this release is built and tested with: the
autoconfiguration, the starter, the model and the backends. With it the modules are added without versions:

```kotlin
dependencies {
    implementation(platform("io.github.jsenml:jsenml-spring-boot-bom:<version>"))
    implementation("io.github.jsenml:jsenml-spring-boot-starter")
    implementation("io.github.jsenml:jsenml-cbor-jackson")
}
```

It does not manage Spring Boot, whose versions stay the ones of your application.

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

*   `application/senml+json` and `application/senml+cbor` are handled by converters of `SenmlPack` and `SenmlRecord` using
    Boot's `JsonMapper` and `CBORMapper`, added by `SenmlHttpMessageConvertersAutoConfiguration` when
    `jsenml-json-jackson` and `jsenml-cbor-jackson` are on the classpath. They are registered before the default
    converters and handle only these two types, so `application/senml+json` is their default media type and
    `application/senml+cbor` is used when requested with `Accept`. Other types and `application/json` are not affected.

The converters are registered by customizer beans, replaceable separately:

*   `SenmlJsonServerHttpMessageConvertersCustomizer`, `SenmlCborServerHttpMessageConvertersCustomizer` - server
    converters (Spring MVC);
*   `SenmlJsonClientHttpMessageConvertersCustomizer`, `SenmlCborClientHttpMessageConvertersCustomizer` - client converters
    (`RestClient`, `RestTemplate`).

Without the JSON converter (disabled, or Gson preferred) `application/senml+cbor` becomes the default media type of
`SenmlPack` and `SenmlRecord`, as it is the first converter that handles them.

Boot picks Jackson for JSON when it is on the classpath, and `spring-boot-starter-webmvc` brings it. To have Boot's
`Gson` handle JSON bodies instead, set `spring.http.converters.preferred-json-mapper=gson`.

## Spring WebFlux and WebClient

HTTP codecs handle request and response bodies of Spring WebFlux and `WebClient`. `application/senml+json` and
`application/senml+cbor` are handled by codecs of `SenmlPack` and `SenmlRecord` using Boot's `JsonMapper` and
`CBORMapper`, added by `SenmlCodecsAutoConfiguration` when `jsenml-json-jackson` and `jsenml-cbor-jackson` are on the
classpath. They are registered before the default codecs and handle only these two types, so `application/senml+json` is
their default media type and `application/senml+cbor` is used when requested with `Accept`. Other types and
`application/json` and `application/cbor` are not affected.

The codecs are registered by customizer beans, replaceable separately: `SenmlJsonCodecCustomizer` and
`SenmlCborCodecCustomizer`. Without the JSON codec (disabled, or Gson preferred with
`spring.http.codecs.preferred-json-mapper=gson`) `application/senml+cbor` becomes the default media type of `SenmlPack`
and `SenmlRecord`.

Spring's Jackson CBOR encoder rejects every `encode` call as unsupported stream encoding, including single values such
as response bodies. `SenmlCborEncoder` encodes those with `encodeValue`, so a `Mono<SenmlPack>` works, while a `Flux` of
records is not supported in `application/senml+cbor`. [`example-webflux`][example-webflux] shows a reactive application.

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
*   `jsenml.converter.json.enabled` - `false` disables the `application/senml+json` HTTP message converter and codec;
    default `true`.
*   `jsenml.converter.cbor.enabled` - `false` disables the `application/senml+cbor` HTTP message converter and codec;
    default `true`.

[example-webflux]: https://github.com/jsenml/jsenml-spring/tree/main/examples/example-webflux
