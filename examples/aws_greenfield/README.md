### Usage Example AWS Greenfield

In this example, a simple AWS transit group is deployed with two gateways using the instances map in a new VPC.

```hcl
module "transit_aws" {
  source  = "terraform-aviatrix-modules/mc-transit-group/aviatrix"
  version = "10.2.0"

  cloud    = "AWS"
  name     = "transit-aws"
  cidr     = "10.1.0.0/23"
  region   = "eu-west-3"
  account  = "AWS"
  instances = {
    "transit-aws"   = {}
    "transit-aws-2" = {}
  }
}
```
