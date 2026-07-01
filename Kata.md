## About
* Kata Containers is an open-source container runtime that provides secure isolation by running containers inside lightweight virtual machines (microVMs).

## Details

* **VM-Level Security with Container Speed:** Combines the strict security and hardware isolation of a virtual machine with the deployment speed and low overhead of traditional standard containers.
* **MicroVM Architecture:** Utilizes highly optimized, stripped-down hypervisors (such as Cloud Hypervisor, QEMU, or Firecracker) to boot a dedicated, minimalist Linux kernel for each pod or container.
* **Untrusted Code Isolation:** Ideal for multi-tenant cloud environments and agentic AI sandboxes, ensuring that malicious code, prompt injections, or system exploits are entirely confined within the microVM boundary.
* **Dedicated Kernel Resources:** Unlike standard containers that share the host OS kernel, Kata ensures each instance has its own exclusive network stack, memory management, and file system boundaries.
* **OCI and CRI Compliant:** Fully implements Open Container Initiative (OCI) and Kubernetes Container Runtime Interface (CRI) standards, allowing it to drop seamlessly into existing orchestrators like Kubernetes without modifying container images.
* **Hardware-Enforced Boundaries:** Uses CPU virtualization extensions (like Intel VT-x or AMD-V) to enforce isolation at the hardware level, minimizing the shared attack surface between tenants.
* **Near-Native Performance:** Eliminates legacy BIOS and device drivers to achieve millisecond boot times and a minimal memory footprint, matching the operational agility of traditional runtimes like `runc`.

## Kata Containers

- Open-source container runtime focused on stronger workload isolation.
- Runs each container or pod inside a lightweight virtual machine.
- Combines VM-level isolation with container-like speed and workflow.
- Compatible with OCI, Kubernetes, containerd, and CRI-O.
- Useful for multi-tenant, untrusted, or security-sensitive workloads.
- Uses hardware virtualization through KVM or similar hypervisors.
- Provides better kernel isolation than traditional Linux containers.
- Higher overhead than `runc`, but much lower than full VM management.
- Commonly used in confidential computing and cloud-native security scenarios.
- Project home: https://katacontainers.io/

## See also
* 
