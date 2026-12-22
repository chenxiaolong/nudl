# nudl

nudl (**N**avigation **U**pdate **D**own**l**oader) is an unofficial tool for downloading firmware images for HMG infotainment systems.

NOTE: This tool only supports downloading the same publicly available firmware as what's obtainable with the official Navigation Updater software without logging in.

Features:
* Runs on Linux, Windows, macOS, and most other desktop OS's
* Downloads firmware chunks in parallel for faster downloads
* Interrupted downloads can be resumed

## Usage

First, download nudl from the [releases page](https://github.com/chenxiaolong/nudl/releases) or [build it from source](#building-from-source).

Then, to list the available vehicle models and firmware versions, run:

```bash
nudl list -b <brand>
```

where `<brand>` is `hyundai`, `kia`, or `genesis`.


To download the latest firmware for a vehicle, run:

```bash
nudl download -b <brand> -m <model> -o <output directory>
```

`<output directory>` should be the root directory of the USB drive (without any additional subdirectories). Note that the USB drive must be **formatted as exFAT**. Downloading to the local disk first and then copying the downloaded files to the USB drive later also works.

If a model has multiple variants that share the same model ID (for example, HEV vs PHEV), `nudl download` will error and list the available firmware versions. Disambiguate by specifying the model name or exact firmware version shown by `nudl list`:

```bash
nudl download -b <brand> -m <model> -n <model name>
# Or
nudl download -b <brand> -m <model> -v <firmware version>
```

To download firmware for a specific region, pass in `-r <region>`. The default region is determined server-side, likely via GeoIP. The list of known regions are:

* `AU` - Australia
* `BR` - Brazil
* `CA` - Canada
* `EU` - Europe
* `ID` - Indonesia
* `IN` - India
* `JP` - Japan
* `KR` - South Korea
* `ME` - Middle East
* `NZ` - New Zealand
* `RU` - Russia & CIS
* `SG` - Singapore
* `TR` - Turkey
* `US` - United States

Firmware files are downloaded with 4 parallel connections by default. This can be changed with the `-c`/`--concurrency` argument. To interrupt a download, simply use Ctrl-C as usual. Rerunning the same command will resume the download.

nudl validates all checksums during the download. If the command doesn't fail with an error, then all of the downloaded files are valid.

For more information about other command-line arguments, see `--help`.

## Verifying existing firmware

To verify an existing firmware directory against the checksums contained inside the `<model>.ver` file, run:

```bash
nudl verify -d <directory>
```

Verification normally happens as part of the download process, but this command can be useful for verifying the integrity of the files after the firmware has been copied elsewhere (e.g. to a USB drive). The car itself also checks file integrity before installation.

Verifying existing firmware does not require network access.

## Tab completion

Tab completion configs can be generated from nudl itself.

#### bash

Add to `~/.bashrc`:

```bash
eval "$(nudl completion -s bash)"
```

#### zsh

Add to `~/.zshrc`:

```bash
eval "$(nudl completion -s zsh)"
```

#### fish

Add to `~/.config/fish/config.fish`:

```bash
nudl completion -s fish | source
```

#### PowerShell

Add to PowerShell's `profile.ps1` startup script:

```powershell
Invoke-Expression (& nudl completion -s powershell)
```

## Building from source

To build from source, first make sure that the Rust toolchain is installed. It can be installed from https://rustup.rs/ or the OS's package manager.

Build nudl using the following command:

```bash
cargo build --release
```

The resulting executable will be in `target/release/nudl` or `target\release\nudl.exe`.

## Verifying digital signatures

To verify the digital signatures of the downloads, follow [the steps here](https://github.com/chenxiaolong/chenxiaolong/blob/master/VERIFY_SSH_SIGNATURES.md).

## Contributing

([AI policy](https://github.com/chenxiaolong/chenxiaolong/blob/master/AI_POLICY.md))

Bug fix pull requests are welcome and much appreciated!

If you are interested in implementing a new feature and would like to see it included in nudl, please open an issue to discuss it first.

## License

nudl is licensed under GPL-3.0-only. Please see [`LICENSE`](./LICENSE) for the full license text.
