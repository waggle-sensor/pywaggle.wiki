# Basic Publish Example

In our first example, we prepare three synthetic measurements and publish them
to the console to make sure that our code is working.

```python
import waggle.plugin
import time

# Initialize our test plugin.
plugin = waggle.plugin.PrintPlugin()

while True:
  # Add our three measurements to the batch.
  plugin.add_measurement({'sensor_id': 1, 'parameter_id': 0, 'value': 100})
  plugin.add_measurement({'sensor_id': 1, 'parameter_id': 1, 'value': 32.1})
  plugin.add_measurement({'sensor_id': 2, 'parameter_id': 0, 'value': b'blob of data'})

  # Publish the batch.
  plugin.publish_measurements()

  # Wait five seconds before repeating.
  time.sleep(5)
```

Running this should produce:

```sh
$ python3 plugin
publish measurements:
{'sensor_id': 1, 'sensor_instance': 0, 'parameter_id': 0, 'timestamp': 1532965991, 'type': 20, 'value': 100}
{'sensor_id': 1, 'sensor_instance': 0, 'parameter_id': 1, 'timestamp': 1532965991, 'type': 30, 'value': 32.099998474121094}
{'sensor_id': 2, 'sensor_instance': 0, 'parameter_id': 0, 'timestamp': 1532965991, 'type': 0, 'value': b'blob of data'}
publish measurements:
{'sensor_id': 1, 'sensor_instance': 0, 'parameter_id': 0, 'timestamp': 1532965996, 'type': 20, 'value': 100}
{'sensor_id': 1, 'sensor_instance': 0, 'parameter_id': 1, 'timestamp': 1532965996, 'type': 30, 'value': 32.099998474121094}
{'sensor_id': 2, 'sensor_instance': 0, 'parameter_id': 0, 'timestamp': 1532965996, 'type': 0, 'value': b'blob of data'}
...
```
