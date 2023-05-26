
## Login Process

![LOGIN SEQUENCE](https://docs.google.com/drawings/d/e/2PACX-1vRK-F2xB9UEtA4wzSmxNn3y6KT8FptNWgR9T4Nd8nF6apW0uAOYnCg3TdnsNE4dSSKWt6-ZvqV6I6FF/pub?w=1164&h=522)

#### Creating the game server -- Login Endpoint

Now that we have a client, we need to add a login endpoint to register
players so they can look for games to join. This will be the last
non-streaming endpoint we will be adding to the server.

In http4s servers, it is typical to separate groups of routes with
similar purposes into different service objects, then compose them
into a full server with `combineK` (symbolic operator `<+>`). You
already have a service in `HealthCheck` that you can use to check if
your server is listening for web traffic. According to convention you
now need to create a set of routes under a `WebServer` object.

##### Exercise 8

This is also the first time you will be building an endpoint that
accepts data from the client and sends data back to the client. As
this data not part of the game domain that you just built and is used
only in http requests used to initialize game models, a new group of
domain models has been added to the `common` subproject.

When a user logs into the game server, they send a `Nickname` to
identify themselves as a `PATCH` request to `/login`. The `Nickname`
is modeled as an opaque string in `ids.scala`, similar to how `GameId`
and `PlayerId` were modeled as opaque types before. However, since it
is sent through http as a `String`, you need a way to encode and decode
the `String` nickname into the opaque `Nickname` type at runtime.

You will handle this with json encoding. http4s integrates well with
the [circe](https://circe.github.io/circe/) scala json library.

Circe json codecs are made of `Encoder[A]` and `Decoder[A]`
traits. The `Encoder` encodes objects of type `A` into json, and the
`Decoder` attempts to decode json into an `Either[DecodingFailure,
A]`.

Circe comes with several built-in `Encoders` and `Decoders`. These
exist in `io.Circe.Encoder` and `io.Circe.Decoder`, respectively.

The decoder for `String`s is `decodeString`. However, that will only
decode strings. To make decoders of type `A` into a decoder of any
other type `B` while preserving `DecodingFailure`s, circe `Decoder`s
have a method, `emap` that takes a function `A => Either[String,
B]`. Errors in the function can be reported by returning a `Left` in
the function containing an error message.

The encoder for `String`s is `encodeString`.

Recall that opaque types can freely convert between the type they are
modeling within the same file they are declared within.

Open
`modules/common/shared/src/main/scala/scaladays/models/ids.scala`. Using
the provided `CirceEncoder` and `CirceDecoder` import aliases,
complete the encoder and decoder for `Nickname` and save the file.

Scala 3 also added the ability to derive instances of typeclasses like
`Encoder` and `Decoder`. This ability is provided in
`io.circe.generic.semiauto`. As long as encoders and decoders exist in
implicit scope for all the types of a datatype, they can be derived
using `deriveEncoder` and `deriveDecoder`, respectively.

Now, open `modules/common/shared/src/main/scala/scaladays/models/http.scala`.

In the `Login` object, derive the encoder and decoder for `Login`, and
save the file.

Finally, note that we have also added a `LoginResponse` model
containing a `PlayerId`, and that its encoders and decoders are
already completed.

Finally, you are ready to complete the login endpoint in
`modules/server/src/main/scala/scaladays/server/WebServer.scala`.

Http requests are modeled as pattern match extractors in http4s. The
match for `/login` is bound to the `req` value as a `Request[F]`. The
`as[A]` method will create an http entity decoder from the data in the
http request body, which in this case is json, from the json decoder
for the type (using the given/implicits provided in the
`org.http4s.circe.*` import) in the effect type `F[_]`. This decoded
type then needs to return a new `LoginResponse`. To do that, you will
need to use the `PlayerId.apply[F[_]: Sync](): F[PlayerId]` method
that was added in `ids` via the last commit. `PlayerId()` will create
a new random uuid in `F[_]`. Then you will need to pass the id to a
LoginResponse object in an `Ok` response, like you did for the `/ping`
healthcheck endpoint.

Because all of these things occur within `F[_]` and `F[_]` is an
`Async`, which extends `Monad`, you will need to use `flatMap` to
chain the incompleted transformations described above together.
Complete the transformations and save the file.

You can verify that you have completed the task correctly by running:

```scala
dockerComposeUp
```

in the sbt console, opening your browser, opening the developer
console in the browser, and entering:

```javascript
fetch('http://localhost:28082/login', {
  method: 'PATCH',
  body: JSON.stringify("testName"),
  headers: {
    'Content-type': 'application/json; charset=UTF-8'
  }
})
.then(res => res.json())
.then(console.log)
```

You should get a succesful json object with a uuid formatted string
`id` field in the developer console logs.

Congratulations! You have just completed your first fully encoded
http4s endpoint.

##### Exercise 9

A key element in every event-driven architecture is the message broker
or message system. In this workshop, we are going to use Kafka.
In the initial exercises, we saw how to add the needed services to our
docker-compose config and run them.

Kafka functionality works around the concept of Topics and Partitions.
A topic can be seen as a stream of records where each record is a key-value pair.
Keys help in data partitioning and ordering, and Values hold the actual data.

The topics are split into multiple partitions for parallel processing and
scalability and the partitions are further replicated across multiple Kafka
brokers for fault tolerance and high availability. One unique characteristic
of Kafka topics is that they maintain the order of records within a partition,
ensuring strong ordering guarantees for the messages produced and consumed.

There are multiple ways of creating topics as part of our architecture.
The most typical ones are:

* At the infrastructure level, fulfilled as part of Kafka cluster provisioning
* Automatically by Kafka
* As part of our application deployment

In this exercise, we're going to go with the latest one. When the application
starts, it will check if the needed topic exists, and if not, we create them.

Open the file `modules/server/src/main/scala/scaladays/config/KafkaSetup.scala`
and complete the content of the `createTopicUnless` method. Then in the `bootTopics`,
using the `kafkaAdminClientResource`, get the list of topics and call the implemented
method passing the `inputTopic` (it's a field inside of the `KafkaConfiguration`).

Opening the file `modules/server/src/main/scala/scaladays/Server.scala` to verify
that `bootTopics` is called when the server starts.

##### Exercise 10

As you have seen, we create topics without specifying the data types.
Events are *serialized* when they are written to a topic and *deserialized*
when they are read. These operations turn binary data into the forms our
application understand, and vice versa. Importantly, these operations are
done solely by the Kafka clients.

Kafka brokers, on the other hand, are agnostic to the serialization format or
"type" of a stored event. All they see is a pair of raw bytes for event key and
event value (`<byte[], byte[]>` in Java notation) coming in when being written,
and going out when being read. Brokers thus have no idea what’s in the data
they serve—it’s a black box to them. Being this “dumb” is actually pretty smart,
because this design decision allows brokers to scale much better than traditional
messaging systems.

In this exercises, we're going to implement the *serializers*  and *deserializers*
for the messages written in the topic created in the previous exercise. There is
no single "storage format" in Kafka. Common serialization formats used by Kafka
clients include Apache Avro™ (with the Confluent Schema Registry), Protobuf, and JSON.

For this workshop we are going to use Apache Avro™, with the Confluent Schema Registry
we prepared in the docker section.

The input topic will receive messages of type `EventId` for the key and `TTTEvent` for the
value. In order to develop the codecs, we're going to use [Vulcan](https://fd4s.github.io/vulcan/).
Vulcan is a library for writing Avro codecs built on top of cats-effect.

> Vulcan provides Avro schemas, encoders, and decoders between Scala types and types used
> by the official Apache Avro library. The aims are reduced boilerplate code and improved
> type safety, compared to when directly using the Apache Avro library.
> In particular, the following features are supported.
>
> * Schemas, encoders, and decoders for many standard library types.
> * Ability to easily create schemas, encoders, and decoders for custom types.
> * Derivation of schemas, encoders, and decoders for case classes and sealed traits.

The first thing to do is to add the Vulcan dependency. Open the `project/Dependencies.scala`
and add the library to the server dependencies:

```scala
    "com.github.fd4s" %% "vulcan"         % Versions.vulcan,
    "com.github.fd4s" %% "vulcan-generic" % Versions.vulcan
```

**`EventId`**

The key for the input topic is `EventId`. As we saw in previous exercises, is an `opaque type`
for the type `io.chrisdavenport.fuuid.FUUID`. To implement the Vulcan code, we're going to use
`String` as the base type.
Open the file `modules/server/src/main/scala/scaladays/kafka/codecs/Codecs.scala`, and implement
the `given VulcanCodec[EventId]` using `vulcan.Codec.string`.

**`TTTEvent`**

The value for the input topic is `TTTEvent`. This is a complex type, defined in the file
`modules/server/src/main/scala/scaladays/kafka/messages/Events.scala`. Open the definition and
take a look.

As you can see, it's a case class with two fields, an `Instant` for storing when the event was
created and a `Event`, a `sealed trait` representing all the different actions.

* Login
* Register player
* Waiting for match
* Start game
* End game
* Turn game
* Reject event

The codec is defined in the file `modules/server/src/main/scala/scaladays/kafka/codecs/Codecs.scala`.
Open it, and, using the `StartGame` as the base, implement the rest of the `Event` subtype codecs.

Once finised, take a look to the `Event` type itself, defined as a semigroup combination of the other
subtypes. For that, we have used the `|+|` operator.

##### Create a producer to submit msg to the input topic

Now that you have serialization/deserialization (serde) completed, and
the topics created, you can start communicating with the Kafka
brokers.

To do that, we're going to use the
[kafka-streams-scala](https://github.com/lightbend/kafka-streams-scala)
library, and the [fs2-kafka](https://github.com/fd4s/fs2-kafka)
library.

Open `modules/server/src/main/scala/scaladays/kafka/Producer.scala`.

To send events to Kakfa, you will use the `Producer`
created in this file. A kafka producer encodes events using an avro
serializable `key` and an avro serializable `value` to send the event
key-value pair to the kafka cluster identified by the bootstrap
servers in `brokerAddress` on the Kafka `topic`, identifying itself
using a `clientId`.

The mapped `KafkaProducer` resource produces an anonymous function
from `K` to `V`, which is assigend as the `sendMessage` implementation
of the `Producer` trait.

The `Producer` implementation is passed to `EventStorage.impl` when it is created.

##### Exercies 11

Your task is to use `Producer#sendMessage` in `EventStorage.impl#sendEvent` to send events to Kafka. Open `modules/server/src/main/scala/scaladays/kafka/EventStorage.scala`.

You should see an algebra interface with a `login(Nickname):
F[EventId]` method. If you look at the implementation `impl`, you will
notice that all the public methods delegate to an unimplemented private `sendEvent` method.

Recall that before an event can be sent to Kafka using `Producer`, the
event must have both a key and a value. There is a private method
`toEvent` that can convert the event models into an `EventId` and
`TTTEvent` key-value pair in an effect `F[_]`. Use `toEvent` to
produce the `EventId` and `TTTEvent` values and send them to Kafka,
using `producer.sendMessage`, and return the `EventId` value in the
effect `F[_]`.

Once you have your solution, save your work and move to the next step with:

```
git reset --hard commit-15
```

in a terminal.

#### Connect the response of the endpoint to the producing event

##### Exercise 12

Open `modules/server/src/main/scala/scaladays/server/TTTServer.scala`
and find the `login` method in the implementation. Use the `login`
method from `EventStorage` in the for comprehension to send the
`Nickname` to Kafka.

You can verify that you have completed the task correctly by running:

```scala
dockerComposeUp
```

in the sbt console, opening your browser, opening the developer
console in the browser, and entering:

```javascript
fetch('http://localhost:28082/login', {
  method: 'PATCH',
  body: JSON.stringify("testName"),
  headers: {
    'Content-type': 'application/json; charset=UTF-8'
  }
})
.then(res => res.json())
.then(console.log)
```

You should get a successful JSON object with a uuid-formatted string
`id` field in the developer console logs.

Once you are finished, save your work and move to the next step with

```
git reset --hard commit-16
```

in a terminal.


#### Monitoring in the magic ui

You can also See the event in kafka-magic:

### Monitoring Kafka

To monitor kafka, kafka-magic has been added to the docker-compose. You can use it to view topics and messages on the kafka brokers.  After starting the app, to run it:

1. Open [Kafka Magic](http://localhost:29080/cluster).
1. Click Register New.
1. Enter `Scaladays Workshop` in the `Cluster Name` input.
1. Enter `kakfa-1:9092,kafka-2:9092,kafka-1:9092` in the `Bootstrap Servers` input.
1. Click `Schema Registry`.
1. Enter `http://schema-registry:8081` in the `Schema Registry URL` input.
1. Toggle `Auto-register schemas` to true.
1. Click `Verify`. An alert will show success. Close it.
1. Click Register Connection. Your cluster is registered.

To view topics after registering:

1. Open [Kafka Magic](http://localhost:29080/cluster).
1. Click on `Scaladays Workshop`.
1. Under the `Cluster Explorer`, click  `> Scaladays Workshop`.
1. Click `> Topics`.
1. Click the topic you want (`ttt.game.topic|ttt.input.topic|ttt.player.topic`)
1. Click `Run Search`. The messages will appear as json under `Results`. Click the arrow to expand them.

