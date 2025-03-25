Kinetiq is a highly configurable container.  The following is documentation on all aspects of its configuration.

## Environment Variables

### General

#### PLUGIN_REF

The path (local) or object name (S3) to the WASM module to execute.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>true</td>
  </tr>
</table>

### S3

#### S3_INTEGRATION_ENABLED

Enables the AWS S3 integration for polling WASM module updates via SQS.  When not enabled, the application uses a
filesystem watcher (fsnotify) instead.

<table>
  <tr>
    <th>Type</th>
    <td>bool</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>false</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### S3_INTEGRATION_BUCKET

The bucket to listen for file changes on when reloading the WASM module.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>When <code>S3_INTEGRATION_ENABLED</code> is <code>true</code></td>
  </tr>
</table>

#### S3_INTEGRATION_CHANGE_QUEUE

The URL of the SQS queue S3 change events will be published to for the change listener.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>When <code>S3_INTEGRATION_ENABLED</code> is <code>true</code></td>
  </tr>
</table>

#### S3_INTEGRATION_POLL_INTERVAL

The interval (in seconds) at which to poll the SQS queue for S3 change events.

<table>
  <tr>
    <th>Type</th>
    <td>number</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>10</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

### Source Configuration

#### KAFKA_SOURCE_BROKERS

A comma-delimited list of brokers to connect to as a source for data being processed by this processor.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>localhost:49092</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>true</td>
  </tr>
</table>

#### KAFKA_SOURCE_TOPIC

The name of the topic to use as a source (input) for this processor.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>true</td>
  </tr>
</table>

#### KAFKA_CONSUMER_GROUP

The name of the consumer group to use when consuming source topics.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_CONSUMER_OFFSET

The consumer offset to process from.  The value can be one of:
* `start`
* `end`
* a numerical offset

If an invalid, non-nil value is specified, the application will default to `end`.

<table>
  <tr>
    <th>Type</th>
    <td>string or number</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_CONSUMER_TLS_ENABLED

Enables TLS for secure connections to source brokers.

<table>
  <tr>
    <th>Type</th>
    <td>bool</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>false</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_CONSUMER_DIAL_TIMEOUT_MS

A configurable timeout for connections to the source brokers (in milliseconds).

<table>
  <tr>
    <th>Type</th>
    <td>number</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>10000</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

### Consumer SASL/IAM Configuration

#### KAFKA_CONSUMER_SASL_MECHANISM

The SASL mechanism (if any) to use when connecting to source brokers.  Valid values are:
* `plain` - experimental
* `sasl-scram-256`
* `sasl-scram-512`
* `oauth` - experimental
* `aws-iam`

<table>
  <tr>
    <th>Type</th>
    <td>number</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_CONSUMER_OAUTH_EXTENSIONS

The map of string values to use as OAuth extensions when authenticating with source brokers.  The format will be like:

```text
extension1=value1,extension2=value2,extension3=value3
```

<table>
  <tr>
    <th>Type</th>
    <td>map</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_CONSUMER_SASL_USER

The username to use when authenticating via `plain`, `sasl-scram-256`, and `sasl-scram-512` with source brokers.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>true, for <code>plain</code>, <code>sasl-scram-256</code>, and <code>sasl-scram-512</code></td>
  </tr>
</table>

#### KAFKA_CONSUMER_SASL_PASSWORD

The password to use when authenticating via `plain`, `sasl-scram-256`, and `sasl-scram-512` with source brokers.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>true, for <code>plain</code>, <code>sasl-scram-256</code>, and <code>sasl-scram-512</code></td>
  </tr>
</table>

#### KAFKA_CONSUMER_SASL_ZID

The zid to use when authenticating via `plain`, `sasl-scram-256`, and `sasl-scram-512` with source brokers.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_CONSUMER_SASL_TOKEN

The OAuth token to use when authenticating via `oauth` with source brokers.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>true, for <code>oauth</code></td>
  </tr>
</table>

#### KAFKA_CONSUMER_SASL_TOKEN_AUTH

A flag to indicate whether to use `tokenauth` when authenticating with `sasl-scram-256` or `sasl-scram-512` with source
brokers.

<table>
  <tr>
    <th>Type</th>
    <td>bool</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>false</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

### Destination Configuration

#### KAFKA_DEST_BROKERS

A comma-delimited list of brokers to connect to as a destination for data being processed by this processor.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td><code>KAFKA_SOURCE_BROKERS</code></td>
  </tr>
  <tr>
    <th>Required</th>
    <td>true</td>
  </tr>
</table>

#### KAFKA_DEST_TOPIC

The name of the topic to use as a destination (output) for this processor.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>true</td>
  </tr>
</table>

#### KAFKA_DEST_TOPIC

The name of the topic to use as a destination (output) for this processor.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>true</td>
  </tr>
</table>

#### KAFKA_PRODUCER_TLS_ENABLED

Enables TLS for secure connections to destination brokers.

<table>
  <tr>
    <th>Type</th>
    <td>bool</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>false</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_PRODUCER_DIAL_TIMEOUT_MS

A configurable timeout for connections to the destination brokers (in milliseconds).

<table>
  <tr>
    <th>Type</th>
    <td>number</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>10000</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_PRODUCER_BATCH_MAX_BYTES

The max number of bytes to send to the destination brokers in a single batch.

<table>
  <tr>
    <th>Type</th>
    <td>number</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>1000012</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_PRODUCER_MAX_BUFFERED_RECORDS

The max number of records to buffer in memory when producing to the destination brokers.

<table>
  <tr>
    <th>Type</th>
    <td>number</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>10000</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_PRODUCER_MAX_BUFFERED_BYTES

The max number of bytes to buffer in memory when producing to the destination brokers.

<table>
  <tr>
    <th>Type</th>
    <td>number</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>Unlimited</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_PRODUCER_RECORD_RETRIES

The number of times a produce to the destination brokers will be reattempted if a retryable failure is encountered.

<table>
  <tr>
    <th>Type</th>
    <td>number</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>Unlimited</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_PRODUCER_TIMEOUT_MS

The number of milliseconds before a call to produce to the destination brokers will timeout.

<table>
  <tr>
    <th>Type</th>
    <td>number</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>10000</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_PRODUCER_LINGER_MS

Commonly used in low-throughput scenarios to help latency.  The number of milliseconds to wait for additional records
before submitting a batch.

<table>
  <tr>
    <th>Type</th>
    <td>number</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_PRODUCER_REQUIRED_ACKS

Acknowledgements required for successful publishing to destination brokers.  Valid values are:
* none - no acknowledgements (high performance, data loss possible)
* leader - acknowledgement only from the partition leader
* all - acknowledgement from the leader and all replicas (ISRs)

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td><code>all</code></td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_PRODUCER_COMPRESSION

The compression type to use when producing to the destination brokers.  Valid values are:
* snappy
* gzip
* zstd
* lz4

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td><code>snappy</code></td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_PRODUCER_PARTITIONER

The partitioner type to use when producing to the destination brokers.  Valid values are:
* round-robin
* manual - message flagging not yet supported in plugin API
* sticky
* sticky-key
* least-backup

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td><code>sticky-key</code></td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

### Producer SASL/IAM Configuration

#### KAFKA_PRODUCER_SASL_MECHANISM

The SASL mechanism (if any) to use when connecting to destination brokers.  Valid values are:
* `plain` - experimental
* `sasl-scram-256`
* `sasl-scram-512`
* `oauth` - experimental
* `aws-iam`

<table>
  <tr>
    <th>Type</th>
    <td>number</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_PRODUCER_OAUTH_EXTENSIONS

The map of string values to use as OAuth extensions when authenticating with destination brokers.  The format will be like:

```text
extension1=value1,extension2=value2,extension3=value3
```

<table>
  <tr>
    <th>Type</th>
    <td>map</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_PRODUCER_SASL_USER

The username to use when authenticating via `plain`, `sasl-scram-256`, and `sasl-scram-512` with destination brokers.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>true, for <code>plain</code>, <code>sasl-scram-256</code>, and <code>sasl-scram-512</code></td>
  </tr>
</table>

#### KAFKA_PRODUCER_SASL_PASSWORD

The password to use when authenticating via `plain`, `sasl-scram-256`, and `sasl-scram-512` with destination brokers.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>true, for <code>plain</code>, <code>sasl-scram-256</code>, and <code>sasl-scram-512</code></td>
  </tr>
</table>

#### KAFKA_PRODUCER_SASL_ZID

The zid to use when authenticating via `plain`, `sasl-scram-256`, and `sasl-scram-512` with destination brokers.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>

#### KAFKA_PRODUCER_SASL_TOKEN

The OAuth token to use when authenticating via `oauth` with destination brokers.

<table>
  <tr>
    <th>Type</th>
    <td>string</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>none</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>true, for <code>oauth</code></td>
  </tr>
</table>

#### KAFKA_PRODUCER_SASL_TOKEN_AUTH

A flag to indicate whether to use `tokenauth` when authenticating with `sasl-scram-256` or `sasl-scram-512` with
destination brokers.

<table>
  <tr>
    <th>Type</th>
    <td>bool</td>
  </tr>
  <tr>
    <th>Default</th>
    <td>false</td>
  </tr>
  <tr>
    <th>Required</th>
    <td>false</td>
  </tr>
</table>
