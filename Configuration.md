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
