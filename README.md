# NetSetMan

Download latest version from Releases:       
https://github.com/netsynx/NetSetMan/releases/tag/v5.4.0

## Introduction

NetSetMan is a network configuration management utility designed for environments where devices frequently switch between different network contexts. It allows administrators and advanced users to define multiple network profiles and apply them instantly without manual reconfiguration. Each profile encapsulates a set of parameters such as IP address, subnet mask, default gateway, DNS servers, Wi-Fi settings, and additional system-level configurations.

The primary use case involves mobile workstations, laptops, or shared systems that operate across corporate networks, home environments, and isolated lab setups. Instead of repeatedly modifying network adapter properties, users can predefine profiles such as “Office LAN,” “Home Wi-Fi,” or “Test Environment,” and switch between them with a single action.

NetSetMan supports both automatic (DHCP-based) and static configurations. It also extends beyond basic networking by allowing configuration of proxy settings, mapped network drives, default printers, and even execution of custom scripts during profile activation. This makes it suitable not only for connectivity changes but also for environment-specific system adjustments.

From an operational perspective, the tool reduces configuration errors, saves time, and standardizes network setup procedures. It is particularly useful in IT support scenarios, where consistent and repeatable configurations are required across multiple machines. By centralizing network settings into reusable profiles, NetSetMan provides a controlled and efficient approach to managing dynamic networking requirements.

## Profile Configuration and Management

Profiles are the core component of NetSetMan, acting as containers for predefined network and system settings. Each profile can be configured independently, allowing precise control over how a system behaves in a specific environment. Administrators can define parameters for one or multiple network adapters, including IPv4 and IPv6 settings, DNS configuration, and wireless network selection.

A typical configuration scenario involves setting a static IP address for an internal corporate network while using DHCP for external or home networks. For example, a profile named “Office LAN” may include a fixed IP, internal DNS servers, and a specific gateway, while a “Remote Access” profile may rely entirely on DHCP and public DNS services.

Profiles can also include non-network settings such as proxy configurations, which are critical in enterprise environments. Additionally, users can assign default printers or map network drives that are only relevant within certain contexts. This ensures that when a profile is activated, the system is fully adapted to the target environment.

NetSetMan provides validation mechanisms to prevent incorrect configurations, such as conflicting IP addresses or incomplete fields. Profiles can be duplicated and modified, which simplifies scaling configurations across similar environments. This structured approach minimizes manual intervention and ensures consistency across deployments.

## Automation and Advanced Features

NetSetMan includes automation capabilities that enhance its usefulness in complex IT workflows. One key feature is automatic profile activation based on network conditions. The application can detect available Wi-Fi networks or network adapters and switch to the appropriate profile without user intervention. This is particularly valuable for mobile users who transition between known environments.

Script execution is another advanced feature. Administrators can define pre- and post-activation scripts to perform tasks such as restarting services, clearing caches, or initiating VPN connections. For instance, activating a “Secure Network” profile could trigger a script that establishes a VPN tunnel and applies firewall rules.

The tool also supports command-line integration, enabling remote or automated control through scripts and management systems. This allows NetSetMan to be incorporated into larger IT automation frameworks or deployment pipelines.

From a security standpoint, profiles can be protected to prevent unauthorized modification. This is useful in controlled environments where only predefined configurations should be applied. Logging and status feedback provide visibility into applied changes, which aids in troubleshooting.

These advanced features elevate NetSetMan beyond simple profile switching, making it a flexible tool for automating complex and policy-based network configuration tasks.
