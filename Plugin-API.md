# Core Plugin API

## class waggle.plugin.Plugin

This class implements a few key groups of functionality:

* Publish measurements to Beehive.
* Processing messages sent to a node.

Each of the functions are documented below.

### add_measurement(measurement)

Adds a measurement to the current batch to be published.

A measurement is either be a dictionary with fields:

* `sensor_id` **required** Sensor ID.
* `parameter_id` **required** Parameter ID.
* `value` **required** Measurement value.
* `timestamp` **optional** Seconds since epoch. Default is current time.
* `sensor_instance` **optional** Sensor instance. Default is 0.
* `type` **optional** Value type. Derived from value's Python type if not specified.

Or, prepacked sensorgram bytes. See the [protocol docs](https://github.com/waggle-sensor/pywaggle/tree/develop/waggle/protocol) for more information about sensorgrams and other data types.

### publish_measurements()

Publish and empty the current batch of measurements.

### clear_measurements()

Empty the current batch of measurements without publishing.

### get_waiting_messages()

Enumerates messages send to the plugin.

### publish_heartbeat()

Publish a heartbeat message. _May_ be used by node to provide software watchdog.

## class waggle.plugin.PrintPlugin

This class provides the same interface as waggle.plugin.Plugin, but will print
results to the console instead of interacting with the message pipeline.

It is intended for local development and testing without requiring a full node
environment.
