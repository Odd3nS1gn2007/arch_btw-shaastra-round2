
# OSINT/Scan Mania — Shaastra

- **Category:** Forensics
- **Points:** 115
- **Challenge:** Analyze the provided disk image.
- **Flag:** `Shaastra{Th!s_1s_the_fl@g}`

## 1. Challenge Description

We found a disk while surfing through the internet. Analyze it.

The objective was to inspect the disk image, recover its files and identify hidden information that reveals the flag.

## 2. Disk Analysis

The disk image used an MBR partition table containing an ext filesystem.

The filesystem was extracted and analyzed using `pytsk3`.

A total of nine files were recovered. Most of the files were decoys, but two image files contained separate parts of the flag.

## 3. Extracting the First Half of the Flag

The first relevant file was:

`Pictures/window.png`

Although the file had a `.png` extension, it was actually an HEIC image.

Examining its EXIF metadata revealed that the `CameraOwnerName` field contained a multilayer Base64-encoded string.

Decoding the Base64 chain revealed several intermediate layers. One layer contained a corrupted character where a double quote appeared instead of the expected `a`.

After identifying and correcting the corrupted character, the decoded content revealed:

```text
Shaastra{Th!s_1s
```

## 4. Extracting the Second Half of the Flag

The second relevant file was:

`Pictures/flag`

This was also an HEIC image, identified as a photograph taken using a OnePlus 11R.

Opening and visually inspecting the image revealed handwritten text on a piece of paper:

```text
_the_fl@g}
```

This supplied the remaining portion of the flag.

## 5. Combining the Findings

Combining the text recovered from the EXIF metadata with the handwritten text in the second image produced the complete flag:

```text
Shaastra{Th!s_1s_the_fl@g}
```

## 6. Decoy Analysis

The remaining files were investigated to ensure that no additional hidden information was overlooked.

- **MP3:** Identified as an existing internet meme audio file. Its filename matched a Voicemod/audio.com upload, while the referenced YouTube video was deleted.
- **Audio spectrogram:** No additional hidden information was identified.
- **Text files:** Checked for zero-width characters and whitespace-based steganography; nothing relevant was found.
- **Executables:** No relevant hidden information was identified.
- **Filesystem free space:** No additional relevant data was recovered.
- **Window photograph:** Contrast enhancement did not reveal additional hidden writing.

These files served primarily as distractions.

## 7. Flag

```text
Shaastra{Th!s_1s_the_fl@g}
```

## 8. Key Takeaways

- Never trust file extensions; inspect actual file signatures.
- EXIF metadata can contain information that is not visible when viewing an image.
- Multilayer Base64 encoding can conceal information through multiple decoding stages.
- Steganography investigations should include both metadata analysis and visual inspection.
- Validate suspicious files and investigate potential decoys before concluding an analysis.
