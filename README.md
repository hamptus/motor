# motor

Python package for driving a stepper motor controller over a serial port. It sends short text commands to a microcontroller on a USB serial connection and exposes one small `Controller` class.

## Requirements

- Python 3 with setuptools
- `pyserial==3.5` (`requirements.txt`)
- A USB serial device running firmware that understands `<motor><steps>` commands

## Setup

```sh
pip install -r requirements.txt
pip install .
```

## Usage

```python
from motor import Controller

controller = Controller()        # first serial port whose description contains "USB Serial"
controller.rotate(200)           # motor "a"
controller.rotate(-200, motor="b")
```

## API

- `find_com_port()`: returns the device path of the first serial port whose description contains `USB Serial`, or `None`.
- `Controller(port=None)`: opens the port at 115200 baud with a 0.1 second timeout. When `port` is `None` it uses `find_com_port()`.
- `Controller.rotate(steps, motor="a")`: writes `<motor><steps>\n` (for example `a200\n`) to the serial port.

## License

GNU General Public License v3.0, see `LICENSE`.
