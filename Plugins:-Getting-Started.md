# Plugins: Getting Started

## Overview

pywaggle provides an implementation of the Waggle plugin interface to make it easy to hook existing code into the Waggle data pipeline. This allows developers to publish and subscribe to various data streams throughout the pipeline.

## Examples

### Basic Publishing

We'll start with the basics of publishing. In this example, we make up a fake humidity value and publish it so it can be sent to beehive and other plugins.

```python
import waggle.plugin as plugin
import time

plugin.init()

while True:
    # ... make up fake value from sensor...
    value = 12.34
    # publish value as htu21d temperature
    plugin.publish('env.humidity.htu21d', value)
    time.sleep(1)
```

### Basic Subscribing

```python
import waggle.plugin as plugin
import time
from random import random

plugin.init()
plugin.subscribe('raw.#')

while True:
    msg = plugin.get()
    if msg.name == 'raw.htu21d':
        # ...insert real decode logic...
        plugin.publish('env.temperature.htu21d', 20.0 + random())
        plugin.publish('env.humidity.htu21d', 80.0 + random())
        print('decode htu21d')
    elif msg.name == 'raw.tmp112':
        # ...insert real decode logic...
        plugin.publish('env.temperature.tmp112', 21.0 + random())
        print('decode tmp112')
    elif msg.name == 'raw.tsys01':
        # ...insert real decode logic...
        plugin.publish('env.temperature.tsys01',21.0 + random())
        print('decode tsys01')
```

### Publishing Image Data

Plugins can also publish image. For now, only ndarray formats are support like you get from Numpy or OpenCV.

```python
import waggle.plugin as plugin
from waggle.data import open_data_source
import time

plugin.init()

with open_data_source('image_bottom') as cam:
    while True:
        ts, image = cam.get()
        plugin.publish('image.bottom_camera', plugin.Image(image), timestamp=ts)
        time.sleep(30)
```

### Debug Logging

The `waggle.plugin` module uses a standard Python logger. This can be enabled using:

```python
import waggle.plugin as plugin
import logging

logging.basicConfig(level=logging.DEBUG)

plugin.init()

# ...rest of code...
```

This will log output like:

```txt
DEBUG:waggle.plugin:starting plugin worker thread
DEBUG:waggle.plugin:connecting to rabbitmq broker at rabbitmq:5672 with username "plugin"
DEBUG:waggle.plugin:adding message to outgoing queue: Message(name='raw.htu21d', value=b'\x01\x02\x03\x04', timestamp=1602779735489527000, sender='')
DEBUG:waggle.plugin:adding message to outgoing queue: Message(name='raw.tsys01', value=b'\x01\x02\x03\x04', timestamp=1602779735490071000, sender='')
DEBUG:waggle.plugin:adding message to outgoing queue: Message(name='raw.tmp112', value=b'\x01\x02\x03\x04', timestamp=1602779735490235000, sender='')
DEBUG:waggle.plugin:adding message to outgoing queue: Message(name='env.temperature.htu21d', value=81.53616460171816, timestamp=1602779735490363000, sender='')
...
```

## Technical Notes

Plugins use worker thread and communicate through queues. This makes them safe and easy to use in a range of existing designs (multithreaded, callback based, asyncio based, etc) without interrupting the program flow.
