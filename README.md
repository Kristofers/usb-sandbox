# USB Sandbox

Securely inspect untrusted USB drives using disposable Ubuntu Server ARM VMs on Apple Silicon Macs. Features scripted cloud-init provisioning, read-only USB mounting, dual AV scanning (Bitdefender + ClamAV), and UTM integration - all as Infrastructure-as-Code.

## Features

- **Disposable VMs**: Spin up fresh Ubuntu Server ARM instances for each inspection
- **Read-only USB Mounting**: Automatically mount USB drives in read-only mode to prevent tampering
- **Dual Antivirus Scanning**: Comprehensive malware detection with both Bitdefender and ClamAV
- **Automated Provisioning**: Cloud-init scripts handle complete VM setup
- **UTM Integration**: Seamless integration with UTM virtualization on Apple Silicon
- **Infrastructure-as-Code**: Reproducible, version-controlled security tooling

## Prerequisites

- Apple Silicon Mac (M1, M2, M3, or newer)
- UTM virtualization software

## Installation

1. Install UTM:

```bash
brew install --cask utm
```

1. Clone this repository:

```bash
git clone https://github.com/kristofers/usb-sandbox.git
cd usb-sandbox
```

## Usage

### Starting a Sandbox

To launch a new disposable VM:

```bash
./start-sandbox.sh
```

### Inspecting a USB Drive

1. Insert the USB drive into your Mac.
2. Passthrough the USB device to the running VM via the UTM interface.
3. The drive will be mounted automatically in read-only mode.
4. Run the analysis tools:

    ```bash
    analyze-usb
    ```

## Security Considerations

This tool is designed for inspecting untrusted USB drives in an isolated environment. Always:

- Use disposable VMs for each inspection session
- Verify USB drives are mounted read-only
- Review scan results carefully before accessing files on your main system
- Dispose of the VM after inspection

## Architecture

This solution uses **UTM** as the virtualization provider to run ARM64 Ubuntu Server VMs. **Cloud-init** scripts are injected during boot to install security tools (ClamAV, Bitdefender) and configure mount points. The host system (macOS) remains isolated from the USB device, which is passed through directly to the VM.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
