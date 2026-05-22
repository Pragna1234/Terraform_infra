terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }

  required_version = ">= 1.2.0"
}

provider "aws" {
  region  = "us-east-1"
}

resource "aws_instance" "app_server" {
  ami           = "ami-091138d0f0d41ff90"
  instance_type = "t3.micro"
  count = 3
  tags = {
    Name = "Terraform_Demo"
  }
}

