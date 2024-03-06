Container platform security refers to protect the infrastructure, applications, and data hosted on container platforms, such as Kubernetes, Docker, and others.

"Microsoft Defender for Containers is a cloud-native solution to improve, monitor, and maintain the security of your containerized assets (Kubernetes clusters, Kubernetes nodes, Kubernetes workloads, container registries, container images and more), and their applications, across multicloud and on-premises environments."

Security assessment:
- images: scanning images are built from trusted sources check images are up to date, examine images digital fingerprint
- images registry - monitor tracking, access control to registry
- container runtime - access controls, isolation, network security, app security
- orchestration: access controls, least privilege, lifecycle, monitoring
- host os: access control, regularly monitor os
- Patch management: updating container images, runtime and host os
- logging and monitoring