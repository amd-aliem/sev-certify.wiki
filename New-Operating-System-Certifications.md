The snpcert repository contains self-service tools to generate certifications for operating systems. The following instructions will utilize the user's AMD EPYC server to run a series of SEV acceptance tests on the operating system and create a Github Issue containing the test results and certificate.

## Hardware requirements
- **[Test Server]** An AMD EPYC server enabled for SEV 3.0
- **[Dispatch Server]** A separate computing instance with an IP reachable from the AMD EPYC server for HTTP boot and capability to install:
  - rust
  - avahi-daemon

## Set up Dispatch Server

On your Dispatch Server, build and run the [dispatch](https://github.com/AMDEPYC/dispatch) tool. See its README for detailed information about how it works.

1. Install dependencies
If not previously installed, install rust and avahi-daemon:
- Rust https://www.rust-lang.org/tools/install
- avahi-daemon https://snapcraft.io/install/avahi/ubuntu

Example for Ubuntu
```
# Install Rust
curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh

# Install Avahi Daemon
sudo snap install avahi
```

2. Clone `AMDEPYC/dispatch`
```
git clone https://github.com/AMDEPYC/dispatch.git
```

3. Build the project
```
cd dispatch
cargo build --release
```

4. Run dispatch to start serving images

If you would like to use the images available in AMD's snpcert repository & post the results in an issue there:
```
./target/release/dispatch --owner AMDEPYC --repo snpcert --tag development-host
```
You can optionally add a filter at the end if you do not want to run tests for every image availble:
```
./target/release/dispatch --owner AMDEPYC --repo snpcert --tag development-host ubuntu
```

You can also fork the repository to build alternate images and have certification results posted in the issues there - see [Link] for more information.

You should see the following screen:  
<img width="749" height="307" alt="image" src="https://github.com/user-attachments/assets/e3de00a0-b04d-4bea-9800-1238fb39c703" />

## Set up EPYC Test Server for HTTP boot


## Troubleshooting

