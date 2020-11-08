## Checking existing Issues and Pull Requests

Check to see if there are any existing Issues and/or Pull Requests.

## Documentation

The documentation source lives in the [docs](https://github.com/pi-top/pi-top-Python-API/tree/master/docs) folder. Contributions to the documentation are welcome but should be easy to read and understand.
Please submit documentation changes by opening an [issue](https://github.com/pi-top/pi-top-Python-API/issues).

## Commit Messages and Pull Requests

Commit messages should be concise but descriptive, and in the form of a patch
description, i.e. instructional not past tense ("Add LED example" not "Added
LED example").

Commits which close (or intend to close) an issue should include the phrase "fix #123" or "close #123" where `#123` is the issue number, as well as
include a short description, for example: "Add LED example (close #123)", and
pull requests should aim to match or closely match the corresponding issue
title.

## Backwards Compatibility

Every effort should be made to ensure that backwards compatibility is maintained. If this is not possible, then it may be queued up for a future breaking-change release. It is our intention to maintain backwards-compatibility after this SDK reaches v1.

## Python Version Support

The library is specifically developed for use with Python 3. In particular, it is aimed at the version of Python 3 that ships with the latest stable version of Raspberry Pi OS/Debian.

Python 2 has now reached [end-of-life](http://legacy.python.org/dev/peps/pep-0373/), and so is not supported.
