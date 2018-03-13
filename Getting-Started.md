## Installation

Add this line to your Gemfile:

```ruby
gem 'itamae-spec'
```

And then execute:

```
$ bundle
```

Or install it yourself as:

```
$ gem install itamae-spec
```

## New project
```
$ itamae init [your-project-name]
```

## New cookbook
```
$ itamae generate cookbook [cookbook]
```
or
```
$ itamae g cookbook [cookbook]
```

## Use AWS resouces
- Using awscli
```
$ aws configure
```
- Profiles can also be specified for recipes.
```
$ aws configure [profile]
```


## Node Attributes
Attributes of the application order, `recipes <-> recipes -> environments -> nodes`   
Attributes is most priority of that is nodes.

- Create environment attributes in JSON format
- environments/env.json
```
{
  "environments": {
    "ssh_port": "22",
    "ssh_user": "ec2-user",
    "ssh_key":  "sample.pem"
  },
  "sample": {
    "attributes": "from environments"
  }
}
```

- Create node attributes in JSON format
- nodes/wiki/sample.json
```
{
  "run_list": [
    "role[sample]"
  ],
  "environments": {
    "set": "sample",
    "hostname": "sample"
  },
  "sample": {
    "attributes": "from nodes"
  }
}
```

- Create recipe attributes in JSON format
- cookbooks/sample/attributes/default.json
```
{
  "sample": {
    "attributes": "from recipes",
    "sample_recipe": "hello"
  }
}
```
_Craete a role_
- roles/sample.json
```
{
  "run_list": [
    "recipe[sample]"
  ]
}
```

_How to Change Target_
- You can select a directory under the `nodes` as a target
```
$ ls nodes/wiki
sample.json
$ rake -T wiki
 INFO : Changed target mode 'wiki'
```

_Show Task list_
```
$ rake -T
rake itamae:all     # Itamae to all nodes
rake itamae:sample  # Itamae to sample
rake spec:all       # Serverspec to all nodes
rake spec:sample    # Serverspec to sample
```

_Run itamae task_
```
$ rake itamae:sample
 INFO : Start itamae_task to sample
 INFO : Output attributes log file to: tmp-nodes/sample.json
 INFO : Run List is [role[sample]]
 INFO : Run List expands to [sample]
 INFO : bundle exec itamae ssh -h sample -u ec2-user -p 22 -i keys/sample.pem -j tmp-nodes/sample.json --shell=bash cookbooks/sample/recipes/default.rb
 INFO : Starting Itamae...
 INFO : Loading node data from /Users/kammy/sample_project/tmp-nodes/sample.json...
...
 INFO : itamae_task is completed.
```

_Results example of attribute has been applied_
```
$ cat tmp-nodes/sample.json
{
  "sample": {
    "attributes": "from nodes",
    "sample_recipe": "hello"
  },
  "environments": {
    "ssh_port": "22",
    "ssh_user": "ec2-user",
    "ssh_key": "sample.pem",
    "set": "sample",
    "hostname": "sample"
  },
  "run_list": [
    "role[sample]"
  ]
}
```

## Serverspec
- Node you run the itamae will Serverspec is executable
- specfile: site-cookbooks/a_layer/docker/spec/default_spec.rb
```
$ rake spec:node
 INFO : Start serverspec_task to sample
 INFO : Output attributes log file to: tmp-nodes/sample.json
 INFO : Run List is [role[sample]]
 INFO : Run List expands to [sample]
 INFO : bundle exec rspec cookbooks/sample/spec/default_spec.rb
...
 INFO : serverspec_task is completed.
```