# Flask Python Web Server

## Install

We'll need PIP

```bash
sudo apt-get install python-pip
```

Then just install Flask:

```bash
pip install flask
```

## Serve!

See [`flask_server.py` script](https://github.com/olliebennett/raspberry-pi-scripts/blob/master/flask_server.py) for an example server.

Importantly, your flask server should use `run(host='0.0.0.0')` (and optionally `port=80`) so it's accessible beyond the Pi!

```bash
sudo python flask_server.py
```

The server is accessed at [raspberrypi.local](http://raspberrypi.local/) or using the Pi's IP directly.