# Rock-Expansion Rom — manufacturer handoff
Rev. 0.06 payload, manufacturer template issue 1.
This package is for engineering evaluation. It is not production-ready boot firmware or a fabrication drawing. The RK3066 remains unchanged. The ROM is a data payload, not a raw flash image. Do not overwrite the factory loader.

1. Fill in templates/board.json and mechanical/dimensions.csv from the selected PCB and component drawings.
2. Obtain board-approved bootloader, DDR initialization, kernel, DTB, Lima/GLES and display drivers.
3. Build and test native CPU/GPU integration; the reference software does not implement all 21 arrays or native Mali execution.
4. Install payload as a regular file under /opt/rock-expansion; verify SHA256 and CRC. Test on recoverable media first.
5. Complete electrical and thermal qualification, then sign release checklist.
6. Export board-specific CAD and CAM only after physical dimensions and tooling are approved. No G-code is supplied because the PCB, enclosure, material and tooling are unspecified.

The four target product classes share payload format but require distinct board integration. Phone radio, battery, charging and regulatory requirements are outside this ROM.

Original 86 chip RTL arrays are not supplied; software representations are proposed. Prior 2x/3x performance projections are aspirational, not acceptance evidence.

License: CC BY-NC-ND 4.0. Commercial manufacture and distribution of modified material require separate permission from the rights holder where applicable. Third-party software retains its own licensing.
