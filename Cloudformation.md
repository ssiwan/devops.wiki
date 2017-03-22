AWS CloudFormation simplifies provisioning and management on AWS. You can create templates for the service or application architectures you want and have AWS CloudFormation use those templates for quick and reliable provisioning of the services or applications (called “stacks”). You can also easily update or replicate the stacks as needed.

## Notes
AWSTemplateFormatVersion, Metadata, Mapping, Conditions, Resources, Outputs (Are all template defined)

By default: All resources have type and properties.

fn::findInMap: ["VpcConfig", "VPC", "CIDR"] (This function will go to mapping and to VpcConfig and select the CIDR)
"ref" meaning get value eg: "VPC ID": {"Ref": "VPC"} (to extract from the resources)

- Preferred to use change set for the current stack as this will show the changes done.
- Only one internet gateway can be attached to 1 VPC

**Steps - Infrastructure:**
* Create VPC
* Create Subnets (Public, Private)
* Create IGW (because we attach route table to IGW)
* Attach the IGW to VPC
* Create Route table (Public and Private: One is attached to the IGW the other is to the NAT gateway)
  Note: After creating route tables, we go to routes and add internet gateway 0.0.0.0 ip and then we click on the subnet  associations tab to select the subnet that is associated.
* Create routes eg: IGWroute, DestionationCidrBlock: 0.0.0.0/0, GatewayID:{Ref:IGW}

* Route Association - To add the public subnet to the route. 
  EG: "SubnetID": {"Ref: "PublicSubnet2a"},
      "RouteTableID": {"Ref":route-pub}
* Create NAT Gateway (Use public subnet ID to create, it is in between the internet and your private instances)
  "NATGateway": {"DependsOn":"ref:AttachGateway"} we have to mention depends on clause to avoid confusion in execution.
  eg: "Properties": {
           "SubnetId": {"Ref": "PublicSubnet2a"),
           "AllocationId": {"Fn::GetAtt": ["EIP","AllocationId"}  Here the function will get the EIP Allocation ID eg: eipalloc-8451255e3
* Create EIP  Note: Domain is the "VPC" from resources.
 eg: "EIP"
* Create Route Table eg: RoutePvt
* Create routes eg: NATRoute
* Route Association eg: "SubnetId": {"Ref": "PrivateSubnet2c"},
                        "RoutetableId": {"Ref": "RoutePvt"}


Instance Stack
Mappings: VpcId, subnetid, ImageId,Keypair
In Resources: you can specify or allocate mappings. eg:{"Fn::FindInmap":["InstanceConfig", "Keypair", "Value"]}


  
  