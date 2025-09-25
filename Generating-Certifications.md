The snpcert repository contains self-service tools to generate certifications for operating systems. The following instructions will utilize the user's AMD EPYC server to run a series of SEV acceptance tests on the operating system and create a Github Issue containing the test results and certificate.

## Requirements
- **[Test Server]** An AMD EPYC server enabled for SEV 3.0
- **[Dispatch Server]** A separate computing instance with an IP reachable from the AMD EPYC server for HTTP boot and capability to install:
  - rust
  - avahi-daemon

## Dispatch Server Setup

On your Dispatch Server, build and run the [dispatch](https://github.com/AMDEPYC/dispatch) tool. See its README for detailed information about how it works.

### 1. Install dependencies  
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

### 2. Clone and Build `AMDEPYC/dispatch`
```
git clone https://github.com/AMDEPYC/dispatch.git
cd dispatch
cargo build --release
```

### 3. Run dispatch to start serving images

Log into github:
```
git auth login
```

If you would like to use the images available in AMD's snpcert repository & post the results in an issue there:
```
./target/release/dispatch --owner AMDEPYC --repo snpcert --tag development-host
```
You can optionally add a filter at the end if you do not want to run tests for every image availble:
```
./target/release/dispatch --owner AMDEPYC --repo snpcert --tag development-host ubuntu
```

You can also fork the `AMDEPYC/snpcert` repository to build alternate images and have certification results posted in the issues there - see [Forking snpcert](https://github.com/amd-aliem/snpcert/wiki/Generating-Certifications#forking-amdepycsnpcert-for-certification-testing) for more information.
```
./target/release/dispatch --owner <your org/username> --repo snpcert --tag development-host ubuntu
```


You should see the following screen:  
<img width="749" height="307" alt="image" src="https://github.com/user-attachments/assets/e3de00a0-b04d-4bea-9800-1238fb39c703" />

While this screen is up, the images specified are available for testing. Each image has an icon status to the left of its name. See [Workflow-Stats](https://github.com/AMDEPYC/dispatch?tab=readme-ov-file#workflow-states) for a table of the icon meanings. Pressing q will kill the dispatch process.

## Test Server Setup
### 1. Ensure SEV features are enabled on your hardware & firmware
Instructions may differ based on the server offering. This may involve updating your firmware and enabling AMD SEV features in the BIOS/UEFI.

### 2. Enable HTTP boot
Set the HTTP boot path using the URL & port of your dispatch server. By default `dispatch` will expose port 8080 on your server, so the URL will look like:
```
http://<server.ip.address>:8080/dispatch
```
> [!NOTE]
> Some server boot menus check that the path contains the .efi or .iso extension. Add a query parameter as a workaround:
> ```
> http://<server.ip.address>:8080/dispatch?foo.efi
> ```
> In the future dispatch will support adding the extension.

Update the boot order so that HTTP boot is first.

### 3. Boot the machine using HTTP boot
If configured correctly, in the Test Server's console you'll see it downloading the host image. You can switch back to your dispatch server and watch for the status of the test via the icons to the left of the images. See [Workflow-Stats](https://github.com/AMDEPYC/dispatch?tab=readme-ov-file#workflow-states) for a table of the icon meanings. When it reaches 🏁 , you should see a new Github Issue in the repository that you specified when invoking `dispatch`.

## Forking `AMDEPYC/snpcert` for certification testing
If you wish to build alternate images and/or send test results to an alternate repository, fork `AMDEPYC/snpcert` into your organization or personal account.

### 1. Fork the repository
Fork this repository into your account or organization: [AMDEPYC/snpcert](https://github.com/AMDEPYC/snpcert)
See [Forking a Repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo#forking-a-repository)

### 2. Build Images
Trigger the github actions (either manually or through pushing a commit) to create a release with images.

Manually:  
<img width="1122" height="516" alt="image" src="https://github.com/user-attachments/assets/4acbd45a-1a0e-4b85-960d-e33b9e567737" />

In either case, after this is complete you should see releases `development-host` and `development-guest`.

### 3. Enable Issues
If they are not already enabled, check the box to enable issues, so that `dispatch` can send certification results in the form of a new issue.  
<img width="803" height="400" alt="image" src="https://github.com/user-attachments/assets/70597867-5261-453a-bfa9-0043ade6247d" />

### 4. Run dispatch
You can now run dispatch while specifying the new repository:
```
./target/release/dispatch --owner <your-org/user> --repo snpcert --tag development-host
```
