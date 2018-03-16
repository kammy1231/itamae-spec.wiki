## Resouce Type
[s3_file resource]()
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

## route53_record
### Actions
- create
- upsert
- delete
### Examples
```ruby
route53_record "record-name.exmaple.com do
  hosted_zone_id "HOSTEDZONEID"
  region "ap-northeast-1"
  ttl 60
  value "205.0.2.44"
  type "A"
endend
```
