# Changes in vscpl2drv-ikea-dirigera

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- Docs: link to the documentation at the top of the README
- vscp library b77097bc: VSCP event dates read from JSON and XML were one month late, and the legacy JSON key `vscpObId` is read
- Docs: install with apt from the VSCP apt repository, https://apt.vscp.org
- Builds on Windows: Winsock headers instead of arpa/inet.h and netdb.h, _access instead of access, ws2_32 linked
- Build against the latest vscp master (d75d4f5c6)
- Man page vscpl2drv-ikea-dirigera(1) describes the driver and its configuration file. It is converted from man/vscpl2drv-ikea-dirigera.1.md with pandoc when the driver is built and installed in share/man/man1; old man page scripts and generated files are removed
- Fix the CI checksum step: readable SHA256SUMS files, bash 3.2 on macOS, and jobs that run in a subfolder
- Add scripts/download-artifacts.sh to download and verify the newest CI build artifacts
- CI writes a SHA256SUMS-<artifact> checksum file into every uploaded build artifact
- chore: bump version after push (e2d8198)
- Updated docs (1b55654)
- chore: bump version after push (a68ab03)
- chore: bump version after push (40753de)
- Fix Windows build directory quoting and generator selection (ffdfd20)
- Initial plan (8a20dd2)
- chore: bump version after push (fbe05fe)
- Autoupdated of version added (ad28049)
- Rearranged docs (c88ca09)
- Added examples (10ebba5)
- Initial test code (c1b0e79)
- Add VSCP Level II driver scaffold (f352acb)
- Initial plan (35b1038)
- Initial commit (100ceec)

No release has been tagged yet.
