# Test URCLAIM package

This repository contains a sample `.yourclaim` package for testing the URCLAIM Launcher import and export flow.

The sample is a ZIP archive with a `manifest.json` and `README.txt`. It is a package-container test only; it does not contain executable mod code and cannot run in a mod runtime.

## Test
1. Download `sample-test.yourclaim` from this repository.
2. In URCLAIM Launcher, open the import option and select the downloaded file.
3. Check that the package is recognized and appears in the app's mod/package list.
4. Use the Export tab to save a copy and compare the exported file.

If import fails, check that the file was downloaded completely and still has the `.yourclaim` extension.
