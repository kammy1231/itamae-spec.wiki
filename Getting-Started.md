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

## Create a new project
```
$ itamae-spec init [your-project-name]
```

## Create a new cookbook
```
$ itamae-spec generate cookbook [cookbook]
```
or:
```
$ itamae-spec g cookbook [cookbook]
```

## Setting ready for use AWS Resources
- Using awscli
```
$ aws configure
```
- Profiles can also be specified for recipes.
```
$ aws configure [profile]
```


## How to use Tasks
Attributes of the application order, `recipes <-> recipes -> environments -> nodes`   
Attributes is most priority of that is nodes.

_Create environment attributes in JSON format_
- `environments/env.json`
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

_Create node attributes in JSON format_
- `nodes/wiki/sample.json`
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

_Create recipe attributes in JSON format_
- `cookbooks/sample/attributes/default.json`
```
{
  "sample": {
    "attributes": "from recipes",
    "sample_recipe": "hello"
  }
}
```

_Craete a role file in JSON format_
- `roles/sample.json`
```
{
  "run_list": [
    "recipe[sample]"
  ]
}
```

_Create a recipe file_
- `cookbooks/sample/recipes/default.rb`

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
 INFO : bundle exec itamae-spec ssh -h sample -u ec2-user -p 22 -i keys/sample.pem -j tmp-nodes/sample.json --shell=bash cookbooks/sample/recipes/default.rb
 INFO : Starting Itamae...
 INFO : Loading node data from /Users/kammy/sample_project/tmp-nodes/sample.json...
...
 INFO : itamae_task is completed.
```

_Each attribute is a merged in tmp-node file_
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

_Run Serverspec_
```
$ rake spec:sample
 INFO : Start serverspec_task to sample
 INFO : Output attributes log file to: tmp-nodes/sample.json
 INFO : Run List is [role[sample]]
 INFO : Run List expands to [sample]
 INFO : bundle exec rspec cookbooks/sample/spec/default_spec.rb
...
 INFO : serverspec_task is completed.
```