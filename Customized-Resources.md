# Customized Resources
## s3_file
### Actions
- :create
- :nothing
### Examples
```ruby
s3_file "/file/to/path/sample_file.txt" do
  action :create                          # default=>:create
  object_key "object/key/sample_file.txt" # required
  bucket "my-s3-bucket"                   # required
  region "ap-northeast-1"                 # required
  profile "aws-credentials-profile"       # default=>"default"
  mode "644"
  owner "root"
  group "root"
end
```


- aws_route53_rrset
- require: `region, hosted_zone_id, type, value`
- option: `ttl, failover, health_check_id, traffic_policy_instance_id`
```ruby
aws_route53_rrset "route53 rrset sample" do
  action :create
  region "ap-northeast-1"
  hosted_zone_id "Z333TG13XXXXX"
  name    "node01.kammy.com."
  type    "A"
  ttl     300
  value   "10.0.0.1" # String or Array
end
```
