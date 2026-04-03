# Maps

Below is a map, this has key value pair
Key is ALWAYS string, values can be anything
but all items must have the same value.

In below example, all values for the keys are STRING

```
variable "tags" {
  type    = map(string)
  default = {
    Environment = "prod"
    Department  = "finance"
  }
}
```

# Objects
Objects will have string as keys but mixed values 

```
variable "user_config" {
  type = object({
    name    = string
    age     = number
    isAdmin = bool
  })
  default = {
    name    = "Alice"
    age     = 30
    isAdmin = true
  }
}
```

Can also have optional fields in object value, if not specified it is either the default value or NULL
```
variable "server" {
  type = object({
    hostname = string
    type     = string
    backup   = optional(bool, false) # Defaults to false if omitted
  })
}

```

# Maps of Objects 
Mostly used in professional setups [The golden pattern]
This ensures that the outer level is map, 
so the eys are always strings, but the values of each key are always consistent
Unless we specify an optional value

```
variable "subnets" {
  type = map(object({
    cidr_block = string
    az         = string
    public     = optional(bool, false)
  }))

  default = {
    "web-a" = { 
      cidr_block = "10.0.1.0/24"
      az         = "us-east-1a"
      public     = true 
    }
    "db-b" = { 
      cidr_block = "10.0.2.0/24"
      az         = "us-east-1b"
      # 'public' is omitted, so it defaults to false
    }
  }
}
```

This can be used to create resources using simple code but increasing large number of resources.

We use for_each from the variables. 
Generally you will define a map of object variable and then define the values in 
locals and then use 

for_each = local.subnets 

```
# How you use it in a resource
resource "aws_subnet" "main" {
  for_each = var.subnets

  cidr_block = each.value.cidr_block
  availability_zone = each.value.az
  # ...
}
```

More examples of using for_each 

```
variable "buckets" {
  type = map(object({
    region     = string
    versioning = bool
  }))

  default = {
    "marketing-photos" = { region = "us-east-1", versioning = true }
    "temp-logs"        = { region = "us-west-2", versioning = false }
  }
}

resource "aws_s3_bucket" "my_buckets" {
  for_each = var.buckets # Tells Terraform to loop 2 times

  bucket = each.key    # 1st loop: "marketing-photos", 2nd loop: "temp-logs"
  region = each.value.region
  
  # A nested block using the object value
  versioning {
    enabled = each.value.versioning
  }
}
```


Generally we will use terraform.tfvars instead of variables in for_each.
We will define the variable type with a default value in variables.tf and then 
list the actual object in terraform.tfvars and then use locals.objectname in the for_each

variables.tf
```
variable "team" {
  type = map(object({
    department = string
    level      = number
  }))
}
```

terraform.tfvars

```
team = {
  "sarah" = { department = "engineering", level = 3 }
  "mike"  = { department = "sales",       level = 1 }
  "john" = { department = "sales",       level = 4 }
}

```

FOR_EACH usage 
```
resource "aws_iam_user" "staff" {
  # Direct link to the variable
  for_each = var.team

  # 'each.key' is the name (sarah, mike)
  name = each.key 

  tags = {
    # 'each.value' is the object ({department = "...", level = ...})
    Dept  = each.value.department
    Level = each.value.level
  }
}
```

# Challenge with the above approach

One of the challenges of the above approach is that we have an ALL or NOTHING way

Like in the above example, we will create aws_iam_user for all the members 
listed in team object.

This MAY not always be desired.
Say we wanted to create the resource only when employee is active
then we use for loops 

# FOR Expression
A for expression acts like a filter or a transformer. It takes your "Big List" (the variable) and creates a "Specific List" (a local) that the resource actually uses.

Say the object is 

```
variable "team" {
  type = map(object({
    department = string
    level = number
    is_active  = bool
  }))
}
```

```
team = {
  "sarah" = { department = "engineering", level = 3, is_active = true }
  "mike"  = { department = "sales",       level = 1, is_active = false }
  "john" = { department = "sales",       level = 4 , is_active = true }
}
```

Instead of sending var.team (or terraform.tfvars) straight to the resource, we create a "refined" version in locals.tf.

```
locals {
  # Syntax: { for key, value in source : new_key => new_value if condition }
  active_members = {
    for name, user in var.team : name => user
    if user.is_active == true
  }
}

```

Resource creation now 

```
resource "aws_iam_user" "staff" {
  # We use the filtered local, NOT the raw variable #NOTE WE USE NOW LOCAL.ACTIVE_MEMBERS SINCE WE ARE MODIFYING THE PREVIOUS VAR.TEAM
  for_each = local.active_members 

  name = each.key
}
```

One can also change values like below 

```
locals {
  prefixed_users = {
    # We change 'name' to '"prod-${name}"' during the loop
    for name, user in var.team : "prod-${name}" => user
  }
}

```

New map looks like 


{
  "prod-sarah" = { dept = "engineering", active = true  }
  "prod-mike"  = { dept = "sales",       active = false }
  "prod-anna"  = { dept = "engineering", active = false }
}

Resource creation is like 
```
resource "aws_iam_user" "staff" {
  # We use our transformed local map
  for_each = local.prefixed_users

  # 'each.key' is now "prod-sarah", "prod-mike", etc.
  name = each.key 

  tags = {
    # 'each.value' is still the same object: { dept = "...", active = ... }
    Department = each.value.dept
  }
}
```