# windows_exporter_certstore_enabled

This repository hosts prebuilt Windows Exporter binaries only (no source code), intended for internal testing and validation.

Refer to web-config.yaml for example configuraiton.

# Overview

The binary published here are custom builds with:
- Based on the master branch of:
    - https://github.com/prometheus-community/windows_exporter
    - https://github.com/prometheus/exporter-toolkit
    - https://github.com/grafana/alloy
- Integrated **Windows Certificate Store** support into exporter-toolkit
- Primary goal: validate TLS interoperability when certificate/private key are managed by Windows Certificate Store (instead of filesystem based PEM keys)

# What this build enables (for testing only)

- Loading server certificates from Windows Certificate Store
- Optional mTLS using client certificate verification
- TLS 1.2/1.3 testing coverage

