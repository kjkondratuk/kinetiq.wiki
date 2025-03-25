# Running the Application

There are several possible workflows for doing plugin development depending upon your comfort with
various tools and this project.  Hopefully one of the below solutions meets your needs!  Please note that debugging the
web assembly module itself is not possible at this time due to a
[lack of debugger support](https://github.com/golang/go/wiki/WebAssembly/82e6ac475a6d498dc0c2cb8de98d75a255133375#debugging)
in golang webassembly compliation.

## Native

<table>
  <tr>
    <th>Pros</th>
    <td>Simple, eases server debugging</td>
  </tr>
  <tr>
    <th>Cons</th>
    <td>More setup and configuration involved</td>
  </tr>
  <tr>
    <th>Requirements</th>
    <td><ul><li>A modern (>=1.24.1) go toolchain</li><li>a local or remote Kafka cluster to connect to</li></td>
  </tr>
</table>

There are two different ways you can accomplish this:
- go install
- git clone

### go install
The go install method involves doing the following:
1. `go install github.com/kjkondratuk/kinetiq`
2. Ensure `$GOBIN` is on your `$PATH`
3. Run `kinetiq` eg:
    ```shell
    PLUGIN_REF=<path_to_your_module> KAFKA_SOURCE_TOPIC=<source_topic_name> KAFKA_DEST_TOPIC=<dest_topic_name> KAFKA_SOURCE_BROKERS=<source_brokers> KAFKA_DEST_BROKERS=<dest_brokers> kinetiq
    ```
    Where the above configuration corresponds to your environment.  If you are connecting to AWS IAM or SASL secured
brokers, or have other custom configuration requirements, please see
[Consumer Auth Configuration](Configuration.md#consumer-sasliam-configuration) or
[Producer Auth Configuration](Configuration.md#producer-sasliam-configuration) relevant to your desired authentication
method.

### git clone
The git clone method makes it easiest to debug the server in your IDE, since you'll have the code locally as well.  To
run it simply:
1. `git clone git@github.com:kjkondratuk/kinetiq.git`
2. `cd kinetiq`
3. `go build`
4. `chmod +x kinetiq`
5. Run:
    ```shell
   PLUGIN_REF=<path_to_your_module> KAFKA_SOURCE_TOPIC=<source_topic_name> KAFKA_DEST_TOPIC=<dest_topic_name> KAFKA_SOURCE_BROKERS=<source_brokers> KAFKA_DEST_BROKERS=<dest_brokers> ./kinetiq
    ```
    Where the above configuration corresponds to your environment.  If you are connecting to AWS IAM or SASL secured
brokers, or have other custom configuration requirements, please see
[Consumer Auth Configuration](Configuration.md#consumer-sasliam-configuration) or
[Producer Auth Configuration](Configuration.md#producer-sasliam-configuration) relevant to your desired authentication
method.

## Docker

<table>
  <tr>
    <th>Pros</th>
    <td>Easy, minimal configuration</td>
  </tr>
  <tr>
    <th>Cons</th>
    <td>Requires remote debug configuration for server debugging</td>
  </tr>
  <tr>
    <th>Requirements</th>
    <td><ul><li>A modern (>=1.24.1) go toolchain</li><li>a local or remote Kafka cluster to connect to</li></td>
  </tr>
</table>

Similarly to running natively, there are two relatively easy ways to run the application with Docker:
- git clone + docker compose
- docker pull + docker compose

### git clone + docker compose

1. `git clone git@github.com:kjkondratuk/kinetiq.git`
2. 

### docker pull + docker compose


# Development

If you would like to run the application locally for development purposes, it's highly recommended to use the
[docker instructions](#Docker) above.

# Production

While this application is still a work in progress and is not widely utilized in production, it is possible to do so and
there are some special considerations for its deployment for production purposes.

## Use A Kafka Security Mechanism

Generally, a secured channel (not none/plain) should be used for communication with your Kafka brokers over a network. 
Please see the relevant configuration docs to set it up for your use-case:
- [Consumer Auth Configuration](Configuration.md#consumer-sasliam-configuration)
- [Producer Auth Configuration](Configuration.md#producer-sasliam-configuration)

## S3 Change Detection Configuration

In order to configure the application to automatically sync updates from AWS S3, a few pieces of infrastructure and
IAM policy are necessary:
1. An S3 bucket to host the module
2. An SQS queue to publish events to
3. An Event Notification policy on the bucket to enable notifications including `s3:ObjectCreated:*` events, with
applicable filters, sent to the SQS queue 
4. A policy on the SQS queue to allow S3 events to be published:
   ```json
   {
     "Version": "2012-10-17",
     "Id": "allow-s3-updates",
     "Statement": [
       {
         "Sid": "AllowS3BucketEvents",
         "Effect": "Allow",
         "Principal": {
           "Service": "s3.amazonaws.com"
         },
         "Action": "sqs:SendMessage",
         "Resource": "arn:aws:sqs:<region>:<account>:<bucket>"
       }
     ]
   }
   ```
5. A policy on the role used by the application to allow fetching objects from the bucket
   ```json
   {
      "Version": "2012-10-17",
      "Statement": [
         {
            "Effect": "Allow",
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::<bucket>/*"
         }
      ]
   }
   ```
6. [Necessary configuration](Configuration.md#s3) when running kinetiq to leverge the created infrastructure:
   - PLUGIN_REF - should be the object name
   - S3_INTEGRATION_ENABLED - true
   - S3_INTEGRATION_BUCKET - the above bucket name
   - S3_INTEGRATION_CHANGE_QUEUE - the SQS URL to fetch change events from
   - S3_INTEGRATION_POLL_INTERVAL (optional) - the interval at which to poll for events
