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

## Basic Subscribing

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

## Technical Notes

The plugin interface performs its work in a background thread and communicates through thread-safe queues. This allows it to be used safely and easily in a range of existing designs (multithreaded, callback based, asyncio based, etc) without interrupting the program flow.
