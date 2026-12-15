### Usage Example AWS Transit FireNet

In this example, a transit group is deployed with Transit FireNet and segmentation enabled on AWS.

```hcl
module "transit_firenet_aws" {
  source  = "terraform-aviatrix-modules/mc-transit-group/aviatrix"
  version = "10.2.0"

  cloud                  = "AWS"
  name                   = "transit-firenet-aws"
  cidr                   = "10.1.0.0/23"
  region                 = "eu-west-1"
  account                = "AWS"
  enable_transit_firenet = true
  enable_segmentation    = true
  instances = {
    "transit-firenet-aws"   = {}
    "transit-firenet-aws-2" = {}
  }
}
```
