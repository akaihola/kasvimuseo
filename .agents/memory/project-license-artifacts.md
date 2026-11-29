# Check project license artifacts

This note helps contributors keep the project license in application releases.

Read [LICENSE](../../LICENSE) for the project terms and copyright notice.
Read [docs/third-party-notices.rst](../../docs/third-party-notices.rst), "The inventory", for vendored component licenses.

The artifact tests in [kasvimuseo/tests/test_release_artifacts.py](../../kasvimuseo/tests/test_release_artifacts.py) check the project license text and metadata.
[setup.py](../../setup.py) declares the license file.
[Dockerfile](../../Dockerfile) copies it before installation and checks the installed file.

Read task 6 (retired task 6), "Review correction, 2026-10-11", for wheel layout coverage.

Retired task sources (6): `git show db1f5701c7f8d7f16ba40dd5d670ee78b91664b0:TASKS.md`.
