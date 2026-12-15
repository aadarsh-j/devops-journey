
# Learning log

## Week 0: Setup

### What I set up

### What went wrong
What I set up	Lima, a Ubuntu 24.04 VM called lab, and this repo
What went wrong	First a certificate error, then launch failed: timed out waiting for response
How I investigated	The log showed the VM started but never got an IP address. Turning the VPN off and dropping to 1 CPU didn't fix it
What fixed it	Switching from Multipass to Lima, which uses Apple's own virtualization instead of QEMU
What I still don't know	Why Multipass failed on this Mac
What I learned	Your choice. For example: read the service's log first, change one thing at a time, check the prompt