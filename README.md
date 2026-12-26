# lzstring-blood: a port of the Python library lzstring in Blood

lzstring-blood is an independent port of part of the Python library [lzstring](https://github.com/gkovacs/lz-string-python) 1.0.4 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: compression of text into text, such as for links and browser storage. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/encoding.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

All functions of the class `LZString`

**Limits:** `decompressFromUTF16` always fails, as it does in lzstring 1.0.4, because of a mistake there.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/lzstring-blood.git
cd lzstring-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("lzstring")
```

## Tests

3 tests in Blood, and 1112 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Compress 8 KB of JSON to Base64 | 3.61 | 0.128 | 28 times faster |
| Read it back | 11.8 | 0.0781 | 151 times faster |
| Compress 11 characters | 0.0196 | 0.00456 | 4.3 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can lzstring-blood replace the Python library lzstring?

Only for the part it covers: All functions of the class `LZString`. `decompressFromUTF16` always fails, as it does in lzstring 1.0.4, because of a mistake there. For input it does not cover it stops with an error. You build it yourself, and importing lzstring still loads the original.

### Is lzstring-blood faster than lzstring?

In the main task (Compress 8 KB of JSON to Base64) this project measured 3.61 ms for the original and 0.128 ms for the Blood version, which is 28 times faster. No measured task was slower.

### Does lzstring-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
