# traffic_generator_wizard

Asks for a destination, a port and a number, and opens that many connections to it with `nc` (netcat), over TCP, UDP or both.

| Script | State |
|---|---|
| `traffic_generator_wizard.py` | the one to use |
| `traffic_generator_wizard2.py` | can also run for a number of seconds, or until you stop it |
| `traffic_generator_wizard3py`, `traffic_generator_wizard5.py` | unfinished: they ask the questions but send nothing |

## Use

Needs Python 3 and netcat (`sudo apt install netcat-openbsd`).

```bash
curl -sLo /tmp/traffic_generator_wizard.py https://raw.githubusercontent.com/edino/traffic_generator_wizard/main/traffic_generator_wizard.py
python3 /tmp/traffic_generator_wizard.py
```

Use it only on systems you are allowed to test.

## Known limits

- The packet size and the interval are asked for, but not used.
- No data is given to `nc`. That is enough to open TCP connections; over UDP, nothing may be sent.
- With "both", half of the number is TCP and half is UDP.
- The screen shows a log file path, but no log file is written.

## License

GPL-3.0, see [LICENSE](LICENSE).
