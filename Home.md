# Deploying a web application on to a Cloud Infrastructure:

  As per the requirement, we had to deploy a web application (node.js) on to the cloud infrastructure, when deployed the root url should display "Hello world".
  
  The Project is completed keeping in mind the key principles of DevOps Engineering.

  The objective could have been achieved in multiple ways, but AWS ECS (Container Instances) method is opted to complete the project.  
  The complete infrastructure is built with Terraform (Infrastructure as Code). 
  
  AWS ECS offers two methodologies for running Docker containers on the cluster:
  * ECS Fargate
  * ECS (Container Instances).
  
  **Why ECS (Container Instances)?**
 
  Because, this just fits the requirement completely, with the given amount of resources (for a free tier AWS)
  
  The AWS free tier includes 750 hours of Linux t2. instances. With this, we just have to pay for the EC2 resources, whereas in 
  
 * Note: For a more reliable option for a bigger web application demanding high-availability, the right way to move ahead would be, EKS (0.20$/Hour).
 
  The current terraform version used is ```Terraform v0.12.24``` with AWS CLI version ```AWS CLI version 2```
  
  Terraform is being used to meet the Infrastructure as code, which is a step towards the Automating everything.
  
## Project workflow:
  
  ### Stage-1: Creation of ECR repo, Building docker image and pushing the image on to the Repo

  First, we will create an ECR repo, then we are going to build the Docker image for the node.js web application, using the dockerfile.
  Once the Docker image is available on the repository, we can use the image on ECR to be run on the ECS container instance.

  The terraform plan on the ECR repo will give you an output similar to the one below:

```
An execution plan has been generated and is shown below.
Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_ecr_repository.myapp will be created
  + resource "aws_ecr_repository" "myapp" {
      + arn                  = (known after apply)
      + id                   = (known after apply)
      + image_tag_mutability = "MUTABLE"
      + name                 = "myapp"
      + registry_id          = (known after apply)
      + repository_url       = (known after apply)
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```
  When we apply the above plan generated we get the ECR repo details as an output (as created in the ECR repo, output.tf)

```
Outputs:

myapp-repository-URL = 063962783825.dkr.ecr.ap-south-1.amazonaws.com/myapp
```

The repo is created and can be found on AWS ECS repositories section (Please, make sure you are on the right Region)
     
  Then we need to build the docker image for the docker file on the Docker folder, as shown in the below snippet:

```
docker build -t 063962783825.dkr.ecr.ap-south-1.amazonaws.com/myapp:1 .
Sending build context to Docker daemon  219.1kB
Step 1/6 : FROM node:12
12: Pulling from library/node
4f250268ed6a: Pull complete 
1b49aa113642: Pull complete 
c159512f4cc2: Pull complete 
8439168fd8dc: Pull complete 
55abbc6cc158: Pull complete 
e5c5821cd889: Pull complete 
fe68f8ffb64f: Pull complete 
310e01487093: Pull complete 
3d7627cf0abe: Pull complete 
Digest: sha256:8cfe7e8dc60095a4f9d25a3f0f208503559fa033a15e2ddd87dee85bec101a2e
Status: Downloaded newer image for node:12
 ---> 28faf336034d
Step 2/6 : WORKDIR /app
 ---> Running in c80521a3f059
Removing intermediate container c80521a3f059
 ---> 90a33763dc1e
Step 3/6 : ADD . /app
 ---> ae08189681d8
Step 4/6 : RUN npm install
 ---> Running in 64e7b62543b2
added 94 packages from 485 contributors and audited 95 packages in 2.981s
found 1 low severity vulnerability
  run `npm audit fix` to fix them, or `npm audit` for details
Removing intermediate container 64e7b62543b2
 ---> 95bedc390345
Step 5/6 : EXPOSE 3000
 ---> Running in 98205a02eccd
Removing intermediate container 98205a02eccd
 ---> ac01f15dc615
Step 6/6 : CMD npm start
 ---> Running in 4ed3a15bfd4c
Removing intermediate container 4ed3a15bfd4c
 ---> 3c8512271b1d
Successfully built 3c8512271b1d
Successfully tagged 063962783825.dkr.ecr.ap-south-1.amazonaws.com/myapp:1
```
  Then we need to push the code to the ECR, for that we need to login into the ECR, for that we need to use 
``` aws ecr get-login ```

  We can copy the output of the ECR login, and run it login or do a ``` `aws ecr get-login` ```

We must an output similar to the one below:

```
WARNING! Using --password via the CLI is insecure. Use --password-stdin.
Login Succeeded
```

  We can then push the docker image on to the repository created above

```
docker push 063962783825.dkr.ecr.ap-south-1.amazonaws.com/myapp:1
The push refers to repository [063962783825.dkr.ecr.ap-south-1.amazonaws.com/myapp]
f8cae58b2a72: Pushed 
835bd606fe27: Pushed 
9f42de8b066f: Pushed 
fee9b925cc06: Pushed 
a447e65f1e5f: Pushed 
378725267e28: Pushed 
174e334f3f46: Pushed 
cbe6bbd0c86f: Pushed 
ef5de533cb53: Pushed 
a4c504f73441: Pushed 
e8847c2734e1: Pushed 
b323b70996e4: Pushed 
1: digest: sha256:22209b69d7029c51f8a53294b312bd24a83f07e837385f007907b5abea0da62a size: 2842
```
### Stage 2: Building the ECS (container instance)

Once we run the terraform plan on ECS, we will get the below kind of output:

```
terraform plan
Refreshing Terraform state in-memory prior to plan...
The refreshed state will be used to calculate this plan, but will not be
persisted to local or remote state storage.

aws_ecr_repository.myapp: Refreshing state... [id=myapp]
data.template_file.myapp-task-definition-template: Refreshing state...

------------------------------------------------------------------------

An execution plan has been generated and is shown below.
Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # aws_autoscaling_group.ecs-example-autoscaling will be created
  + resource "aws_autoscaling_group" "ecs-example-autoscaling" {
      + arn                       = (known after apply)
      + availability_zones        = (known after apply)
      + default_cooldown          = (known after apply)
      + desired_capacity          = (known after apply)
      + force_delete              = false
      + health_check_grace_period = 300
      + health_check_type         = (known after apply)
      + id                        = (known after apply)
      + launch_configuration      = "{aws_launch_configuration.ecs-nodejs-launchconfig.name}"
      + max_size                  = 1
      + metrics_granularity       = "1Minute"
      + min_size                  = 1
      + name                      = "ecs-example-autoscaling"
      + protect_from_scale_in     = false
      + service_linked_role_arn   = (known after apply)
      + vpc_zone_identifier       = (known after apply)
      + wait_for_capacity_timeout = "10m"

      + tag {
          + key                 = "Name"
          + propagate_at_launch = true
          + value               = "ecs-ec2-container"
        }
    }

  # aws_ecs_cluster.example-cluster will be created
  + resource "aws_ecs_cluster" "example-cluster" {
      + arn  = (known after apply)
      + id   = (known after apply)
      + name = "example-cluster"

      + setting {
          + name  = (known after apply)
          + value = (known after apply)
        }
    }

  # aws_ecs_service.myapp-service will be created
  + resource "aws_ecs_service" "myapp-service" {
      + cluster                            = (known after apply)
      + deployment_maximum_percent         = 200
      + deployment_minimum_healthy_percent = 100
      + desired_count                      = 1
      + enable_ecs_managed_tags            = false
      + iam_role                           = (known after apply)
      + id                                 = (known after apply)
      + launch_type                        = (known after apply)
      + name                               = "myapp"
      + platform_version                   = (known after apply)
      + scheduling_strategy                = "REPLICA"
      + task_definition                    = (known after apply)

      + load_balancer {
          + container_name = "myapp"
          + container_port = 3000
          + elb_name       = "myapp-elb"
        }
    }

  # aws_ecs_task_definition.myapp-task-definition will be created
  + resource "aws_ecs_task_definition" "myapp-task-definition" {
      + arn                   = (known after apply)
      + container_definitions = jsonencode(
            [
              + {
                  + command          = [
                      + "npm",
                      + "start",
                    ]
                  + cpu              = 256
                  + essential        = true
                  + image            = "063962783825.dkr.ecr.ap-south-1.amazonaws.com/myapp:1"
                  + memory           = 256
                  + name             = "myapp"
                  + portMappings     = [
                      + {
                          + containerPort = 3000
                          + hostPort      = 3000
                        },
                    ]
                  + workingDirectory = "/app"
                },
            ]
        )
      + family                = "myapp"
      + id                    = (known after apply)
      + network_mode          = (known after apply)
      + revision              = (known after apply)
    }

  # aws_elb.myapp-elb will be created
  + resource "aws_elb" "myapp-elb" {
      + arn                         = (known after apply)
      + availability_zones          = (known after apply)
      + connection_draining         = true
      + connection_draining_timeout = 400
      + cross_zone_load_balancing   = true
      + dns_name                    = (known after apply)
      + id                          = (known after apply)
      + idle_timeout                = 400
      + instances                   = (known after apply)
      + internal                    = (known after apply)
      + name                        = "myapp-elb"
      + security_groups             = (known after apply)
      + source_security_group       = (known after apply)
      + source_security_group_id    = (known after apply)
      + subnets                     = (known after apply)
      + tags                        = {
          + "Name" = "myapp-elb"
        }
      + zone_id                     = (known after apply)

      + health_check {
          + healthy_threshold   = 3
          + interval            = 60
          + target              = "HTTP:3000/"
          + timeout             = 30
          + unhealthy_threshold = 3
        }

      + listener {
          + instance_port     = 3000
          + instance_protocol = "http"
          + lb_port           = 80
          + lb_protocol       = "http"
        }
    }

  # aws_iam_instance_profile.ecs-ec2-role will be created
  + resource "aws_iam_instance_profile" "ecs-ec2-role" {
      + arn         = (known after apply)
      + create_date = (known after apply)
      + id          = (known after apply)
      + name        = "ecs-ec2-role"
      + path        = "/"
      + role        = "ecs-ec2-role"
      + unique_id   = (known after apply)
    }

  # aws_iam_policy_attachment.ecs-service-attach1 will be created
  + resource "aws_iam_policy_attachment" "ecs-service-attach1" {
      + id         = (known after apply)
      + name       = "ecs-service-attach1"
      + policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonEC2ContainerServiceRole"
      + roles      = [
          + "ecs-service-role",
        ]
    }

  # aws_iam_role.ecs-consul-server-role will be created
  + resource "aws_iam_role" "ecs-consul-server-role" {
      + arn                   = (known after apply)
      + assume_role_policy    = jsonencode(
            {
              + Statement = [
                  + {
                      + Action    = "sts:AssumeRole"
                      + Effect    = "Allow"
                      + Principal = {
                          + Service = "ec2.amazonaws.com"
                        }
                      + Sid       = ""
                    },
                ]
              + Version   = "2012-10-17"
            }
        )
      + create_date           = (known after apply)
      + force_detach_policies = false
      + id                    = (known after apply)
      + max_session_duration  = 3600
      + name                  = "ecs-consul-server-role"
      + path                  = "/"
      + unique_id             = (known after apply)
    }

  # aws_iam_role.ecs-ec2-role will be created
  + resource "aws_iam_role" "ecs-ec2-role" {
      + arn                   = (known after apply)
      + assume_role_policy    = jsonencode(
            {
              + Statement = [
                  + {
                      + Action    = "sts:AssumeRole"
                      + Effect    = "Allow"
                      + Principal = {
                          + Service = "ec2.amazonaws.com"
                        }
                      + Sid       = ""
                    },
                ]
              + Version   = "2012-10-17"
            }
        )
      + create_date           = (known after apply)
      + force_detach_policies = false
      + id                    = (known after apply)
      + max_session_duration  = 3600
      + name                  = "ecs-ec2-role"
      + path                  = "/"
      + unique_id             = (known after apply)
    }

  # aws_iam_role.ecs-service-role will be created
  + resource "aws_iam_role" "ecs-service-role" {
      + arn                   = (known after apply)
      + assume_role_policy    = jsonencode(
            {
              + Statement = [
                  + {
                      + Action    = "sts:AssumeRole"
                      + Effect    = "Allow"
                      + Principal = {
                          + Service = "ecs.amazonaws.com"
                        }
                      + Sid       = ""
                    },
                ]
              + Version   = "2012-10-17"
            }
        )
      + create_date           = (known after apply)
      + force_detach_policies = false
      + id                    = (known after apply)
      + max_session_duration  = 3600
      + name                  = "ecs-service-role"
      + path                  = "/"
      + unique_id             = (known after apply)
    }

  # aws_iam_role_policy.ecs-ec2-role-policy will be created
  + resource "aws_iam_role_policy" "ecs-ec2-role-policy" {
      + id     = (known after apply)
      + name   = "ecs-ec2-role-policy"
      + policy = jsonencode(
            {
              + Statement = [
                  + {
                      + Action   = [
                          + "ecs:CreateCluster",
                          + "ecs:DeregisterContainerInstance",
                          + "ecs:DiscoverPollEndpoint",
                          + "ecs:Poll",
                          + "ecs:RegisterContainerInstance",
                          + "ecs:StartTelemetrySession",
                          + "ecs:Submit*",
                          + "ecs:StartTask",
                          + "ecr:GetAuthorizationToken",
                          + "ecr:BatchCheckLayerAvailability",
                          + "ecr:GetDownloadUrlForLayer",
                          + "ecr:BatchGetImage",
                          + "logs:CreateLogStream",
                          + "logs:PutLogEvents",
                        ]
                      + Effect   = "Allow"
                      + Resource = "*"
                    },
                  + {
                      + Action   = [
                          + "logs:CreateLogGroup",
                          + "logs:CreateLogStream",
                          + "logs:PutLogEvents",
                          + "logs:DescribeLogStreams",
                        ]
                      + Effect   = "Allow"
                      + Resource = [
                          + "arn:aws:logs:*:*:*",
                        ]
                    },
                ]
              + Version   = "2012-10-17"
            }
        )
      + role   = (known after apply)
    }

  # aws_internet_gateway.main-gw will be created
  + resource "aws_internet_gateway" "main-gw" {
      + arn      = (known after apply)
      + id       = (known after apply)
      + owner_id = (known after apply)
      + tags     = {
          + "Name" = "main"
        }
      + vpc_id   = (known after apply)
    }

  # aws_key_pair.mykeypair will be created
  + resource "aws_key_pair" "mykeypair" {
      + arn         = (known after apply)
      + fingerprint = (known after apply)
      + id          = (known after apply)
      + key_name    = "mykeypair"
      + key_pair_id = (known after apply)
      + public_key  = "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDaZdmIJPetz6vqI+ZM/OJUVMviP6ZWH2Z/XC02rCi/77oy8etgZEF8lMoC84fD367zctsGwT4mTe0K9JXQGnxmwQL80YTikD2n3d62Ll5t6rG0KzdeGx9tYbptjWKOlGs61H374ITiTaIuze++kvDNmhTzUhn6dq4SMSoRMBTGZyoFlxlX04CqgKtCr36bx6ARMFugWF5v5i/uC19x8SDjlWx/q76TEO7dEn3MNDDSclRpTdDooSJlb1V3lhSGLPpIZ5+/80s/6ouaLjqBotikdq5mN434Mp0Pb91mYOwq69ZhHIUPC8sa3qGoRaG/xKOiBBXicZ/bVV3dUUcLd/FiG6ZalZrT5xnz4x6maife0wlSxbO7NJwmCi5F+ZrWVmtditT8szoqgR9KDb3iB12bTHUu2DXjntAB/9cNAOVBxoLejfN+kx2PaAX5bssmj7bwk7tTdcMwO/PROdRz/uVgixApxTuzukLyCmsujL4clYx254TK1309kkz7NWfACuE= goutampattnaik@Goutams-MacBook-Pro.local"
    }

  # aws_launch_configuration.ecs-nodejs-launchconfig will be created
  + resource "aws_launch_configuration" "ecs-nodejs-launchconfig" {
      + arn                         = (known after apply)
      + associate_public_ip_address = false
      + ebs_optimized               = (known after apply)
      + enable_monitoring           = true
      + iam_instance_profile        = (known after apply)
      + id                          = (known after apply)
      + image_id                    = "ami-078902ae8103daac8"
      + instance_type               = "t2.micro"
      + key_name                    = "mykeypair"
      + name                        = (known after apply)
      + name_prefix                 = "ecs-launchconfig"
      + security_groups             = [
          + "{aws_security_group.ecs-securitygroup.id}",
        ]
      + user_data                   = "143081d9b39515bca9d2426d9170ae17ca8b72e7"

      + ebs_block_device {
          + delete_on_termination = (known after apply)
          + device_name           = (known after apply)
          + encrypted             = (known after apply)
          + iops                  = (known after apply)
          + no_device             = (known after apply)
          + snapshot_id           = (known after apply)
          + volume_size           = (known after apply)
          + volume_type           = (known after apply)
        }

      + root_block_device {
          + delete_on_termination = (known after apply)
          + encrypted             = (known after apply)
          + iops                  = (known after apply)
          + volume_size           = (known after apply)
          + volume_type           = (known after apply)
        }
    }

  # aws_route_table.main-public will be created
  + resource "aws_route_table" "main-public" {
      + id               = (known after apply)
      + owner_id         = (known after apply)
      + propagating_vgws = (known after apply)
      + route            = [
          + {
              + cidr_block                = "0.0.0.0/0"
              + egress_only_gateway_id    = ""
              + gateway_id                = (known after apply)
              + instance_id               = ""
              + ipv6_cidr_block           = ""
              + local_gateway_id          = ""
              + nat_gateway_id            = ""
              + network_interface_id      = ""
              + transit_gateway_id        = ""
              + vpc_peering_connection_id = ""
            },
        ]
      + tags             = {
          + "Name" = "main-public-1"
        }
      + vpc_id           = (known after apply)
    }

  # aws_route_table_association.main-public-1-a will be created
  + resource "aws_route_table_association" "main-public-1-a" {
      + id             = (known after apply)
      + route_table_id = (known after apply)
      + subnet_id      = (known after apply)
    }

  # aws_route_table_association.main-public-2-a will be created
  + resource "aws_route_table_association" "main-public-2-a" {
      + id             = (known after apply)
      + route_table_id = (known after apply)
      + subnet_id      = (known after apply)
    }

  # aws_route_table_association.main-public-3-a will be created
  + resource "aws_route_table_association" "main-public-3-a" {
      + id             = (known after apply)
      + route_table_id = (known after apply)
      + subnet_id      = (known after apply)
    }

  # aws_security_group.ecs-securitygroup will be created
  + resource "aws_security_group" "ecs-securitygroup" {
      + arn                    = (known after apply)
      + description            = "security group for ecs"
      + egress                 = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = ""
              + from_port        = 0
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "-1"
              + security_groups  = []
              + self             = false
              + to_port          = 0
            },
        ]
      + id                     = (known after apply)
      + ingress                = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = ""
              + from_port        = 22
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = false
              + to_port          = 22
            },
          + {
              + cidr_blocks      = []
              + description      = ""
              + from_port        = 3000
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = (known after apply)
              + self             = false
              + to_port          = 3000
            },
        ]
      + name                   = "ecs"
      + owner_id               = (known after apply)
      + revoke_rules_on_delete = false
      + tags                   = {
          + "Name" = "ecs"
        }
      + vpc_id                 = (known after apply)
    }

  # aws_security_group.myapp-elb-securitygroup will be created
  + resource "aws_security_group" "myapp-elb-securitygroup" {
      + arn                    = (known after apply)
      + description            = "security group for ecs"
      + egress                 = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = ""
              + from_port        = 0
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "-1"
              + security_groups  = []
              + self             = false
              + to_port          = 0
            },
        ]
      + id                     = (known after apply)
      + ingress                = [
          + {
              + cidr_blocks      = [
                  + "0.0.0.0/0",
                ]
              + description      = ""
              + from_port        = 80
              + ipv6_cidr_blocks = []
              + prefix_list_ids  = []
              + protocol         = "tcp"
              + security_groups  = []
              + self             = false
              + to_port          = 80
            },
        ]
      + name                   = "myapp-elb"
      + owner_id               = (known after apply)
      + revoke_rules_on_delete = false
      + tags                   = {
          + "Name" = "myapp-elb"
        }
      + vpc_id                 = (known after apply)
    }

  # aws_subnet.main-private-1 will be created
  + resource "aws_subnet" "main-private-1" {
      + arn                             = (known after apply)
      + assign_ipv6_address_on_creation = false
      + availability_zone               = "ap-south-1a"
      + availability_zone_id            = (known after apply)
      + cidr_block                      = "10.0.4.0/24"
      + id                              = (known after apply)
      + ipv6_cidr_block_association_id  = (known after apply)
      + map_public_ip_on_launch         = false
      + owner_id                        = (known after apply)
      + tags                            = {
          + "Name" = "main-private-1"
        }
      + vpc_id                          = (known after apply)
    }

  # aws_subnet.main-private-2 will be created
  + resource "aws_subnet" "main-private-2" {
      + arn                             = (known after apply)
      + assign_ipv6_address_on_creation = false
      + availability_zone               = "ap-south-1b"
      + availability_zone_id            = (known after apply)
      + cidr_block                      = "10.0.5.0/24"
      + id                              = (known after apply)
      + ipv6_cidr_block_association_id  = (known after apply)
      + map_public_ip_on_launch         = false
      + owner_id                        = (known after apply)
      + tags                            = {
          + "Name" = "main-private-2"
        }
      + vpc_id                          = (known after apply)
    }

  # aws_subnet.main-private-3 will be created
  + resource "aws_subnet" "main-private-3" {
      + arn                             = (known after apply)
      + assign_ipv6_address_on_creation = false
      + availability_zone               = "ap-south-1c"
      + availability_zone_id            = (known after apply)
      + cidr_block                      = "10.0.6.0/24"
      + id                              = (known after apply)
      + ipv6_cidr_block_association_id  = (known after apply)
      + map_public_ip_on_launch         = false
      + owner_id                        = (known after apply)
      + tags                            = {
          + "Name" = "main-private-3"
        }
      + vpc_id                          = (known after apply)
    }

  # aws_subnet.main-public-1 will be created
  + resource "aws_subnet" "main-public-1" {
      + arn                             = (known after apply)
      + assign_ipv6_address_on_creation = false
      + availability_zone               = "ap-south-1a"
      + availability_zone_id            = (known after apply)
      + cidr_block                      = "10.0.1.0/24"
      + id                              = (known after apply)
      + ipv6_cidr_block_association_id  = (known after apply)
      + map_public_ip_on_launch         = true
      + owner_id                        = (known after apply)
      + tags                            = {
          + "Name" = "main-public-1"
        }
      + vpc_id                          = (known after apply)
    }

  # aws_subnet.main-public-2 will be created
  + resource "aws_subnet" "main-public-2" {
      + arn                             = (known after apply)
      + assign_ipv6_address_on_creation = false
      + availability_zone               = "ap-south-1b"
      + availability_zone_id            = (known after apply)
      + cidr_block                      = "10.0.2.0/24"
      + id                              = (known after apply)
      + ipv6_cidr_block_association_id  = (known after apply)
      + map_public_ip_on_launch         = true
      + owner_id                        = (known after apply)
      + tags                            = {
          + "Name" = "main-public-2"
        }
      + vpc_id                          = (known after apply)
    }

  # aws_subnet.main-public-3 will be created
  + resource "aws_subnet" "main-public-3" {
      + arn                             = (known after apply)
      + assign_ipv6_address_on_creation = false
      + availability_zone               = "ap-south-1c"
      + availability_zone_id            = (known after apply)
      + cidr_block                      = "10.0.3.0/24"
      + id                              = (known after apply)
      + ipv6_cidr_block_association_id  = (known after apply)
      + map_public_ip_on_launch         = true
      + owner_id                        = (known after apply)
      + tags                            = {
          + "Name" = "main-public-3"
        }
      + vpc_id                          = (known after apply)
    }

  # aws_vpc.main will be created
  + resource "aws_vpc" "main" {
      + arn                              = (known after apply)
      + assign_generated_ipv6_cidr_block = false
      + cidr_block                       = "10.0.0.0/16"
      + default_network_acl_id           = (known after apply)
      + default_route_table_id           = (known after apply)
      + default_security_group_id        = (known after apply)
      + dhcp_options_id                  = (known after apply)
      + enable_classiclink               = false
      + enable_classiclink_dns_support   = (known after apply)
      + enable_dns_hostnames             = true
      + enable_dns_support               = true
      + id                               = (known after apply)
      + instance_tenancy                 = "default"
      + ipv6_association_id              = (known after apply)
      + ipv6_cidr_block                  = (known after apply)
      + main_route_table_id              = (known after apply)
      + owner_id                         = (known after apply)
      + tags                             = {
          + "Name" = "main"
        }
    }

Plan: 27 to add, 0 to change, 0 to destroy.
```

This will create the elastic load balancer as shown below:

```
elb = myapp-elb-1398135754.ap-south-1.elb.amazonaws.com
```
Then we can ssh into the created ec2 instance
```
ssh -i mykey 65.0.55.157 -l ec2-user
Enter passphrase for key 'mykey': 

   __|  __|  __|
   _|  (   \__ \   Amazon Linux 2 (ECS Optimized)
 ____|\___|____/

For documentation, visit http://aws.amazon.com/documentation/ecs
1 package(s) needed for security, out of 11 available
Run "sudo yum update" to apply all updates.
-bash: warning: setlocale: LC_CTYPE: cannot change locale (UTF-8): No such file or directory
```

We can check the ecs.config

```
[ec2-user@ip-10-0-1-97 ~]$ sudo -s
[root@ip-10-0-1-97 ec2-user]# cat /etc/ecs/ecs.config
ECS_CLUSTER=nodejs-cluster
[root@ip-10-0-1-97 ec2-user]# ps aux |grep agent
root      3971  0.0  1.9 644800 19412 ?        Ssl  20:32   0:00 /usr/bin/amazon-ssm-agent
root      7426  0.0  0.0 119392   916 pts/0    S+   20:37   0:00 grep --color=auto agent
```
To check of the state of the Docker containers, we are using ```docker ps -a```, which will list all the containers (exited and running, both)

```
[root@ip-10-0-1-97 ecs]# docker ps -a
CONTAINER ID        IMAGE                                                   COMMAND                CREATED             STATUS                PORTS                    NAMES
a57aba5bb56f        063962783825.dkr.ecr.ap-south-1.amazonaws.com/myapp:1   "npm start"            Up About a minute   Up About a minute     0.0.0.0:3000->3000/tcp   ecs-myapp-4-myapp-b2dee78d9vcafb6b25d00                 ecs-agent
d75b772908e1        amazon/amazon-ecs-agent:latest                          "/agent"               5 minutes ago       Up 5 minutes                                   ecs-agent
```
Now if we do a curl on the localhost with port number 3000, we should get Hello World!

```
[root@ip-10-0-1-97 ecs]# curl localhost:3000
 Hello World![root@ip-10-0-1-97 ecs]# 

```
  