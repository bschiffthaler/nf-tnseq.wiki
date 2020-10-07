**Note You will need to work on one of the OSs**

* Windows 10
* Linux

If you do not have any of these on your computer (e.g. you're on Mac OS X), I recommend you [download a hypervisor and install Ubuntu on hit](https://brb.nci.nih.gov/seqtools/installUbuntu.html).

## Windows 10

1) [Install the Windows subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10) - select Ubuntu as the OS
2) Open a terminal and follow the [Singularity installation steps](https://sylabs.io/guides/3.6/user-guide/quick_start.html#quick-installation-steps)
3) Install Nextflow

```bash
curl -s https://get.nextflow.io | bash
sudo cp nextflow /usr/local/bin
```

## Linux / Mac OS

1) Open a terminal and follow the [Singularity installation steps](https://sylabs.io/guides/3.6/user-guide/quick_start.html#quick-installation-steps)
2) Install Nextflow

```bash
curl -s https://get.nextflow.io | bash
sudo cp nextflow /usr/local/bin
```