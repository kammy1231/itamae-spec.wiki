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