# terraform-aviatrix-mc-transit-group release notes

## 10.2.0
### Add support for the Smart Gateway route resolver
A new variable `enable_route_resolver` has been added to enable the Smart Gateway route resolver on the transit group. The default is `null`, which keeps the current setting on the group, so existing deployments are unaffected. The value is passed through to the provider, which validates it together with the controller. The Smart Gateway feature and underlay mesh are fabric-wide settings and are not managed by this module; use `aviatrix_config_feature` and `aviatrix_smart_gateway_fabric` for that.

### Add support for EBS volume encryption with customer managed keys
New variables `enable_encrypt_volume` and `customer_managed_keys` enable EBS volume encryption (AWS) on the gateway instances. They can be set at module level and overridden per instance in the `instances` map. Defaults are `false` and `null`, so existing deployments are unaffected. Encryption cannot be disabled once enabled. This follows the `aviatrix_transit_instance` support added in provider 10.2.0.

### Align with controller and provider 10.2
This module requires Aviatrix Controller and Terraform provider version 10.2.0 or higher.

## 9.0.0
### Initial release
Initial release of the mc-transit-group module, built on the `aviatrix_transit_group` and `aviatrix_transit_instance` resources introduced in controller 9.0.

This module replaces the primary+HA gateway pair model used by `mc-transit` with a group model that allows horizontal scaling by adding instances to the group independently of the group-level policy.

### Features
- Multi-cloud support (AWS, Azure, GCP, OCI, Alibaba)
- Flexible instance map — deploy one or many gateway instances per group
- Per-instance overrides for size, subnet, zone, tags, HPE, BGP over LAN, and more
- Module-level defaults for common settings (tags, insane_mode, tunnel_detection_time, etc.)
- FireNet and Transit FireNet support (including GCP LAN VPC)
- Connected transit, hybrid connection, segmentation
- Private network deployment (AWS, Azure) — gateways without public IPs
- BGP, BGP over LAN, BGP ECMP, learned CIDRs approval
- Active-standby mode
- Multi-tier transit, Gateway Load Balancer
- Edge transit support (EDGETRANSIT gateway type)
- mc-firenet integration output for composing with the mc-firenet module
