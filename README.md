# One-Time Password Generator

![Java](https://img.shields.io/badge/language-Java-orange)
![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)

One-Time Password Generator is a Java desktop application that generates two-factor authentication codes. It implements both the time-based algorithm, TOTP ([RFC 6238](https://datatracker.ietf.org/doc/html/rfc6238)), and the counter-based algorithm, HOTP ([RFC 4226](https://datatracker.ietf.org/doc/html/rfc4226)), from scratch on top of the standard Java cryptography API.

<p align="center">
  <img src="img/preview.png" width="500" alt="Main window listing three accounts with their current TOTP and HOTP codes and a countdown to the next refresh">
</p>

## Features

- **TOTP and HOTP**: each account can use time-based or counter-based codes.
- **Several hash functions**: HMAC-SHA1, HMAC-SHA256 and HMAC-SHA512.
- **Configurable code length**: from 1 to 9 digits (6 by default).
- **Base32 secret keys**, the usual format for two-factor authentication secrets. Lower-case letters are accepted and characters outside the Base32 alphabet, such as padding, are ignored.
- **Several accounts at once**, each on its own row with a **Delete** button.
- **Automatic refresh**: time-based codes are regenerated every 30 seconds. A countdown shows the time left and turns red during the last 5 seconds.
- **Manual sync for HOTP**: the **Sync** button generates the next counter-based code.

Accounts are kept in memory only: they are not saved when the application closes.

## How it works

Both algorithms share the same core, implemented in [`HOTP.java`](src/otp/HOTP.java) and [`TOTP.java`](src/otp/TOTP.java):

1. The secret key is decoded from Base32 ([`Base32.java`](src/utils/Base32.java)).
2. A moving factor is encoded as an 8-byte big-endian value:
   - **HOTP**: an event counter. It starts at 1 for the first code and increases by one at each **Sync**.
   - **TOTP**: the number of 30-second steps since the Unix epoch.
3. An HMAC of that value is computed with the chosen hash function through `javax.crypto.Mac` ([`Crypto.java`](src/utils/Crypto.java)).
4. Dynamic truncation: the low 4 bits of the last byte of the HMAC give an offset, and the 31-bit integer read at that offset is reduced modulo 10<sup>digits</sup>.
5. The result is left-padded with zeros to the requested number of digits.

## Requirements

- **JDK 8** with `javac` and `jar` (the project was built with OpenJDK 8)
- **GNU Make**
- **A graphical desktop**: the interface uses Swing. On Linux this means an X server, for example:
  ```bash
  sudo apt-get install xorg
  ```

There are no third-party dependencies.

## Build

```bash
make
```

This compiles the sources and packages them into `Requireris.jar` (Requireris is the project's original name, also used as the window title). Other targets:

| Target        | Action                                         |
| ------------- | ---------------------------------------------- |
| `make all`    | Same as `make`                                 |
| `make clean`  | Remove the compiled `.class` files             |
| `make fclean` | Remove the `.class` files and `Requireris.jar` |
| `make re`     | Rebuild from scratch                           |

## Usage

Start the application:

```bash
make run
```

which runs `java -jar Requireris.jar`.

To add an account, click **Add** and fill in the form:

| Field          | Values                                   |
| -------------- | ---------------------------------------- |
| Account name   | Any label, for example the service name  |
| Key            | The Base32 secret given by the service   |
| OTP type       | `Time-based` (TOTP) or `Counter-based` (HOTP) |
| Crypto type    | `HmacSHA1`, `HmacSHA256` or `HmacSHA512` |
| Digits number  | `1` to `9`                               |

Then click **Add**. Both the account name and the key are required.

<p align="center">
  <img src="img/add_preview.png" width="300" alt="Add dialog with fields for account name, key, OTP type, crypto type and number of digits">
</p>

The new account appears in the main window with its current code. Time-based codes refresh on their own; for counter-based accounts, click **Sync** to get the next code. **Exit** closes the application.

## Project structure

```
.
├── src/
│   ├── main/    Entry point
│   ├── gui/     Swing windows: main view and "Add" dialog
│   ├── model/   An account: its settings, current code and row of widgets
│   ├── otp/     HOTP and TOTP algorithms
│   └── utils/   Base32 decoding and HMAC computation
├── img/         Screenshots
├── Makefile
└── MANIFEST.MF
```

## License

Distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0). See [`LICENSE`](LICENSE) for more information.
