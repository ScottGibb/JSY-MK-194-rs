# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.4](https://github.com/ScottGibb/JSY-MK-194-rs/compare/v0.1.3...v0.1.4) - 2026-12-23

### Fixed

- propagate serial failures with ? and expose transport details in defmt
- *(ci)* check semver separately for each supported runtime
- *(deps)* bump cortex-m-rtic from 1.1.4 to 1.2.0 in /examples/rp2040
- *(deps)* bump embassy-time from 0.5.1 to 0.5.2 in /examples/esp32c3
- *(deps)* bump cortex-m from 0.7.9 to 0.7.10 in /examples/stm32f103
- *(deps)* bump cortex-m from 0.7.9 to 0.7.10 in /examples/rp2040
- *(deps)* bump defmt from 1.1.1 to 1.2.0 in /examples/esp32c3
- *(deps)* bump defmt-rtt from 1.3.0 to 1.3.1 in /examples/stm32f103
- *(deps)* bump defmt from 1.1.1 to 1.2.0 in /examples/stm32f103
- *(deps)* bump defmt from 1.1.1 to 1.2.0 in /examples/rp2040
- *(deps)* bump defmt-rtt from 1.3.0 to 1.3.1 in /examples/rp2040
- *(deps)* bump cortex-m-rt from 0.7.6 to 0.7.7 in /examples/stm32f103
- *(deps)* bump cortex-m-rt from 0.7.6 to 0.7.7 in /examples/rp2040
- *(deps)* bump cortex-m from 0.7.8 to 0.7.9 in /examples/stm32f103
- *(deps)* bump cortex-m from 0.7.8 to 0.7.9 in /examples/rp2040

### Other

- scope duplicate heading checks to changelog sections
- *(deps)* bump marocchino/sticky-pull-request-comment from 3 to 4

## [0.1.3](https://github.com/ScottGibb/JSY-MK-194-rs/compare/v0.1.2...v0.1.3) - 2026-08-11

### Added

- add initial serde support
- removed delay not needed anymore
- working buffer comms for RP2040
- add working RP2040 Example
- rp2040 example
- expand defmt error
- add rp-hal example
- add Clone to public types
- *(examples)* add vscode debugger to stm32
- esp32c3 embassy async now has timeout functionality
- stm32 example code size optimisation
- make request/response delay configurable

### Fixed

- *(deps)* bump cortex-m from 0.7.7 to 0.7.8 in /examples/stm32f103
- *(deps)* bump cortex-m from 0.7.7 to 0.7.8 in /examples/rp2040
- *(deps)* bump esp-hal from 1.1.1 to 1.1.2 in /examples/esp32c3
- *(deps)* bump cortex-m-rt from 0.7.5 to 0.7.6 in /examples/stm32f103
- *(deps)* bump cortex-m-rt from 0.7.5 to 0.7.6 in /examples/rp2040
- *(deps)* bump defmt-rtt from 1.2.0 to 1.3.0 in /examples/stm32f103
- *(deps)* bump defmt from 1.1.0 to 1.1.1 in /examples/stm32f103
- *(deps)* bump defmt from 1.1.0 to 1.1.1 in /examples/rp2040
- *(deps)* bump defmt-rtt from 1.2.0 to 1.3.0 in /examples/rp2040
- *(deps)* bump defmt from 1.1.0 to 1.1.1 in /examples/esp32c3
- add missing serde cfg attr to Baudrate
- serde alias for baudrate
- expose kilowatt unit
- megalinter jsonlint
- megalinter issues
- doc tests
- clippy and fmt lints
- better printing
- add delay startup
- update stm32 example patch
- clippy warnings
- hal from compilation error
- Now embedded-io error traits are fully intigrated
- use absolute traits instead of partial read/writes
- *(deps)* bump defmt-rtt from 1.1.0 to 1.2.0 in /examples/stm32f103
- lint issue
- add missing str conversion for power direction
- *(ci)* re enable auto merge
- esp32c3 example now works however
- panic handler in esp32c3 example
- *(examples)* baudrate was wrong
- power direction register
- *(deps)* esp32c3 example
- *(deps)* bump esp-hal from 1.0.0 to 1.1.1 in /examples/esp32c3
- *(deps)* bump esp-bootloader-esp-idf in /examples/esp32c3
- *(deps)* bump defmt from 1.0.1 to 1.1.0 in /examples/esp32c3
- *(deps)* bump defmt from 1.0.1 to 1.1.0 in /examples/stm32f103
- codeownerss
- clippy warnings

### Other

- *(deps)* bump oxsecurity/megalinter from 9 to 10
- *(deps)* bump actions/checkout from 6 to 7
- *(deps)* bump actions/cache from 5 to 6
- example now compiles but does not work
- still working example
- improve defmt error handling
- found something out
- example to make it easier to see failures
- add RP2040 example to notes
- add missing comment for Delay type
- :art: Applied MegaLinter Changes
- make define_register and define_scaled_register macros private
- reduce unwanted actions
- removing expect from examples
- add a bit more detail around the device struct
- elaborate on timing issues
- add documentation around delay

## [0.1.2](https://github.com/ScottGibb/JSY-MK-194-rs/compare/v0.1.1...v0.1.2) - 2026-05-10

### Added

- remove utils package
- add tokio support!
- add patch release instead of fork
- add sync embedded-hal example for stm32

### Fixed

- *(examples)* registers.rs missing import
- *(examples)* feature gating
- *(ci)* linux gating
- *(ci)* Add specific tool chain for stm32 example
- *(examples)* tokio missing dep
- *(examples)* remove toolchain
- *(ci)* add missing build argument
- *(ci)* actually build the MCU examples
- tokio missing feature
- clippy imports
- docs test
- tokio dep
- reduce tokio feature set
- reduce scope of device id
- public modules set to private
- remove adapter from stm32 example

### Other

- remove windows support
- add stm32 build workflow
- :art: Applied MegaLinter Changes
- *(community)* fix wording in contributing and GitHub templates
- *(examples)* correct grammar and improve readability
- *(readme)* fix grammar and clarity in usage sections
- add more readmes for examples
- add keywords
- add descriptions to cargo.toml
- defmt
- add tokio-async feature
- add missing sections
- add missing types
- add function code and Error Code
- add delay description
- change visibility of types
- remove unwanted unit description
- add types description
- add Error descriptions
- add struct docs
- add missing units examples
- :art: Applied MegaLinter Changes
- Add docs test workflow
- add docs.rs metadata to build with std-sync feature
- *(api)* document constructors and setter methods
- *(getters)* add rustdoc examples for getter APIs
- add crate-level feature flag documentation

## [0.1.1](https://github.com/ScottGibb/JSY-MK-194-rs/compare/v0.1.0...v0.1.1) - 2026-05-07

### Other

- :art: Applied MegaLinter Changes

## [0.1.0](https://github.com/ScottGibb/JSY-MK-194-rs/compare/v0.0.1...v0.1.0) - 2026-05-07

### Added

- add defmt support and esp32c3 example

### Fixed

- *(docs)* changelog
- defmt feature flag
- update examples lock

### Other

- add esp32c3
- release v0.1
- add lint checks to example and library
- add esp32 example

## [0.0.1](https://github.com/ScottGibb/JSY-MK-194-rs/compare/v0.0.0...v0.0.1) - 2026-05-07

### Added

- add simple power loop example
- add feature gating for advanced mode
- add setter example
- remove hard dep
- add register size check to response
- add check to new_default
- *(ai)* add copilot instructions
- better gating around std and sync
- *(ci)* add std build
- add gettters example
- add get all channels
- *(tests)* add missing config attribute
- *(tests)* add generic test to find and set id baudrate
- remove magic numbers
- add working Channel Read function
- *(tests)* passing energuy register tests!
- swap to using requests and response types
- *(errors)* add modbus error handling to the responses
- add requests structure for WriteRequest
- add extra structures for the modbus protocol
- add try_from for the register enum
- add size check to macro for register
- *(tests)* add more test output
- add message check
- make function code public
- add non exhaustive to error
- add device response error
- add exception response check
- *(tests)* swap tp kilowatt_hour
- *(tests)* add remaining setter tests
- add single channel read
- add initial version for full read
- add extra error type
- *(tests)* add more getter tests
- add defauly for SystemParamaters
- *(tests)* add id and baudrate
- add get_id function
- add tests
- add register tests
- add watt hour to units
- expanded error enum to contain more data
- expose response delay
- add Read and Write to Energy Registers
- add Passing Tests
- add Function codes for errors
- *(ci)* add more tests regarding the misc
- Add missing register implementation for PowerDirectionRegister
- add try_from for configuration types
- add default values to system configuration
- add delay struct to driver
- add register tests
- add baudrate conversion
- add display and debug macros to types
- add msrv
- add std support
- add remaining setters
- add first setter method
- add ID Type
- add some getters
- add Modbus Error Message
- update deps to use minor versions rather than patches
- add getter templates
- adding initial implementation of registers
- add generic read and write for all registers
- add initial register definitions

### Fixed

- power register le vs be from bytes
- copilot review warnings
- changed default feature
- async build issues
- getter example compile warning
- increase response delays
- change set_baudrate to consume the driver
- clippy issues
- clippy warnings
- naming of parameter
- channel extraction
- feature gates
- add feature gates for std sync
- remove illegal comment
- dead imports
- wrong register used for the power registers
- async mode and converion error type
- incorrect scalar for power
- remove print statements from codebase
- write response error
- remove dead offsets
- better error message
- make it compile, will be removed in future
- modbus error code
- formatting
- error message
- error code position
- add todo
- clippy fixes and formatting
- fix id setter
- *(tests)* add a bit more timeout
- remove redudant tests
- add missing buff elements
- remove default implementation from macro
- clippy warnings
- scalars
- better error handling
- missing scalar
- clippy errors
- remove old example
- clippy issues

### Other

- remove build docs
- :art: Applied MegaLinter Changes
- :art: Applied MegaLinter Changes
- :art: Applied MegaLinter Changes
- const names
- add setter comment
- add better formatting
- add cargo.toml example
- add datasheet
- add badges
- clippy fixes
- fix typos
- better error handling
- improve error type for unexpected length
- improve error handling
- remove panics and bubble errors
- bytes and offsets for protocol
- :art: Applied MegaLinter Changes
- add todos
- Read Tests now work ish
- noting failing test
- communications
- wip
- *(tests)* increase timings and standardise
- *(tests)* naming and doc string
- add address offsets
- getters layout
- *(tests)* Introduce common package
- adding more type safety to communications
- add derive instead of impl block
- add enum comments
- add test documentation
- type restrictions
- add more test cases for the registers
- id typing enforcement
- rename of tests
- add missing doc strings for the error type
- remove unecessary comment
- handle read and write errors
- protocol and read write methods
- might abandon this way of doing the reading and writing, it doesnt make sense considering everything is either 16 bit or 32 bit values were usiing bitbybit but like only two registers are like that
- *(deps)* Bump marocchino/sticky-pull-request-comment from 2 to 3
