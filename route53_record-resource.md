## route53_record
### Actions
- :create
- :upsert
- :delete
- :nothing
### Examples
- Create a `A` record
```ruby
route53_record "record-name.exmaple.com" do
  action :create                    # default=>:create
  hosted_zone_id "HOSTEDZONEID"     # required
  region "ap-northeast-1"           # required
  profile "aws-credentials-profile" # default=>"default"
  ttl 60                            # =>Integer, required
  value "205.0.2.44"                # =>String or Array of String, required
  type "A"                          # required
end
```