## Customized Resources
- s3file
```ruby
s3file "/file/to/path/sample_file.txt" do
  action :create                          # :create, :delete, :edit, default=>:create
  object_key "prefix/sub/sample_file.txt" # required
  bucket "my-s3-bucket"                   # required
  region "ap-northeast-1"                 # required
  profile "aws-credentials-profile"       # default=>"default"
  mode "644"
  owner "root"
  group "root"
end

```
