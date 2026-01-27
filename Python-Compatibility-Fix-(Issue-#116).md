
## Description
A Python dependency configuration issue prevented the RTDIP SDK from installing on Python 3.10 and 3.11, while Python 3.12 installed successfully.

## Issue Identified
- The dependency `prophet==1.2.1` was declared under the conda dependencies section.
- Prophet is not available on conda-forge and can only be installed via pip.
- This caused environment resolution failures for Python 3.10 and 3.11.
<img width="1126" height="763" alt="Screenshot 2026-01-27 at 6 36 59 PM" src="https://github.com/user-attachments/assets/0dc3d6ef-f942-4ed7-a785-4608f679adfd" />

## Fix Applied
- Moved `prophet==1.2.1` from the conda section to the pip section in `environment.yml`.

## Verification
- Created clean environments and reinstalled dependencies for:
  - Python 3.10
  - Python 3.11
  - Python 3.12
- All dependencies install successfully across all tested Python versions.
- Prophet installs correctly via pip.
- No installation or runtime errors observed.

## Alternatives Considered
- **Poetry**
- **pip-tools**
- **conda-lock**

These options could be a replacement for both pip and conda. However they weren't evaluated due to lack of processing power.