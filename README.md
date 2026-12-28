[点我查看中文版](README.zh.md)

TarsFramework is the basic service for the whole Tars Project and is also the basic operational framework for all the languages in TARS Project.


Directory |Features
----------------------|----------------
protocol              |Define communication interface files for each underlying service definition
RegistryServer        |Name service routing
NodeServer            |Management service
AdminRegistryServer   |Access management service that interacts with the foreground
PatchServer           |Publishing service
ConfigServer          |Configuration service
LogServer             |Log service
StatServer            |Modular data statistics service
PropertyServer        |Attribute statistics service
NotifyServer          |Abnormal reporting service
deploy                |Template configuration and tool scripts for core infrastructure services
tarscpp               |The source implementation of the Tars RPC framework C++ language

### Install the IDL compiler

The build or generator installs the locked host compiler on demand. Set `TARSC_AUTO_INSTALL=0` to require an existing copy. To install manually, run `sh tarscpp/scripts/install-tarsc.sh` or `.\tarscpp\scripts\install-tarsc.ps1` in Windows PowerShell. The installer verifies the host tool against `tarsc.lock` and shares it through `~/.tars/versions` or `TARSC_CACHE_DIR`. For offline use, pass `--assets DIRECTORY` (PowerShell `-Assets DIRECTORY`) with the matching ZIP.

Set `TARSC_ASSETS_DIR` to the absolute directory containing the host ZIP. Both the CNB and lockfile names work. If the ZIP is missing, the installer can download it unless `TARSC_OFFLINE=1`. A checksum failure stops installation.
