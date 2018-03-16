## s3_file
### Actions
- :create
- :nothing
### Examples
```ruby
s3_file "/file/to/path/sample_file.txt" do
  action :create                          # default=>:create
  # path                                  # default=>(name of resource)
  object_key "object/key/sample_file.txt" # required
  bucket "my-s3-bucket"                   # required
  region "ap-northeast-1"                 # required
  profile "aws-credentials-profile"       # default=>"default"
  mode "644"
  owner "root"
  group "root"
end
```