# Device compatibility and verification status

This table documents device profiles in the published V9.3.13 series; V9.3.15 public distribution is being prepared and is not yet independently documented with a new physical-device test matrix. **A profile is not a certification that every feature works on every firmware or variant.**

| Profile | Scope | Cautions |
| --- | --- | --- |
| NW-A608 | Classic A600-family OMGAUDIO profile | Deletion, maintenance timestamps and Simple Mode behavior need device-specific care. |
| NW-S638F | Later S-series OMGAUDIO profile | Historical related-device experiments do not establish validation for every variant. |
| NW-S706F | S700-family OMGAUDIO profile | Individual functions and firmware combinations require verification. |
| NW-HD5 | Early hard-disk Walkman profile | MP3 import is described as supported; ATRAC import is not presently claimed as supported. |

### NW-HD5: boundary-model support

NW-HD5 is a deliberate **technical support boundary** for OmgManager. Its MP3 path uses device-ID-dependent special encryption/protection handling, unlike a generic unprotected MP3 copy. The project's attempt to reconstruct the relevant Sony Shared ATRAC encryption behavior was unsuccessful and was discontinued; **HD5 ATRAC import is not claimed as supported**. Database compatibility, MP3 handling and ATRAC handling must be assessed separately. See [HD5 and early-device scope research](research/legacy-device-scope.md).

### NW-HD5 dynamic database files

The NW-HD5 firmware can create or regenerate additional TREE/GINF data files after initialization. The initial 16-file snapshot is not a fixed permanent inventory. Database operations must preserve the relationship between these firmware-owned files and `00GTRLST.DAT`. Read the [HD5 dynamic file-set study](research/hd5-dynamic-file-set.md).

## Validation levels

- **Profile available:** device-specific settings and initial data exist.
- **Sample analyzed:** database sample has been parsed or compared.
- **Operation tested:** named operation succeeded on a named real device, with a documented build and firmware.
- **Regression verified:** the current release passed the same procedure again.

The public project does not yet provide a complete model-by-model regression matrix for V9.3.15. Please report exact model, firmware, file formats, operation sequence and observed outcome when filing an issue.

## Safety

Always back up the entire OMGAUDIO directory before importing, deleting, renaming playlists, repairing or rewriting databases. Preserve the original backup outside the device. Do not test on the only copy of a music collection. Encrypted or DRM-protected content may have additional restrictions.

[Return to homepage](../README.md)
