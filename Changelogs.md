# [v0.17.3](https://github.com/BTCGPU/BTCGPU/releases/tag/v0.17.3)

[Full release notes](https://github.com/BTCGPU/BTCGPU/wiki/Release-Notes-v0.17.3)

# [v0.17.2](https://github.com/BTCGPU/BTCGPU/releases/tag/v0.17.2)

[Full release notes](https://github.com/BTCGPU/BTCGPU/wiki/Release-Notes-v0.17.2)

# [v0.17.1](https://github.com/BTCGPU/BTCGPU/releases/tag/v0.17.1)

[Full release notes](https://github.com/BTCGPU/BTCGPU/wiki/Release-Notes-v0.17.1)

# [v0.15.0.2](https://github.com/BTCGPU/BTCGPU/releases/tag/v0.15.0.2)

- Built with Gitian deterministic build system for release security
  - Added support for ARM64 servers
  - Added support for macOS
  - Added support for Raspberry-Pi
- Renamed config file from `bitcoin.conf` to `bitcoingold.conf` (if there is no `bitcoingold.conf`, legacy `bitcoin.conf` will be renamed to `bitcoingold.conf`)
- UI improvements
- Replaced Bitcoin icon on all platforms
- Better build script & code cleanup
- Removed harmful `-bootstrap` flag to improve the stability of p2p network (replaced with bootstrap.dat file)