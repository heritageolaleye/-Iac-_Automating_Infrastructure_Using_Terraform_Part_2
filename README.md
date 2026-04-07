
# Table of Contents

1. [Introduction](#introduction)
2. [Project Objectives](#project-objectives)
3. [Required Tools](#required-tools)
4. [Understanding Networking Fundamentals](#understanding-networking-fundamentals)
5. [Network Configuration](#-networking-configuration)\
6. [Security & Access](#identity-and-access-management-iam)

# Introduction

Welcome to Part 2 of our Infrastructure as Code (IaC) journey with Terraform! In this guide, we'll expand on our previous infrastructure automation by implementing additional AWS services and best practices.

📘 Prerequisites: Please complete [Part 1](https://github.com/heritageolaleye/terraform_demo) before starting this guide.

# Project Objectives

By the end of this guide, you will:

- Understand advanced networking concepts
- Create a complete multi-tier GCP infrastructure
- Implement security best practices
- Master Terraform resource management

#  Required Tools

- GCP Account with administrative access
- Terraform (latest version)
- Git (latest version)
- Code editor (VS Code recommended)

# Understanding Networking Fundamentals

Before diving deeper into infrastructure automation, let us strengthen our networking knowledge.

# Recommended Learning Resources

- [Introduction to Networking](https://www.youtube.com/watch?v=rL8RSFQG8do) by Eli the Computer Guy
- [TCP/IP and Subnet Masking](https://www.youtube.com/watch?v=EkNq4TrHP_U) by Eli the Computer Guy
- [Complete Networking Playlist](https://www.youtube.com/playlist?list=PLF360ED1082F6F2A5)

# Infrastructure Overview
![GCP](/images/architecture.png)

# Security Groups Structure

Here's what we're going to build:

# 🌐 Networking Configuration

⚠️ NOTE: All the files we will be creating should be in thesame directory.

Create a new file provider.tf and populate it with the following:

```bash
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 7.0"
    }
  }
}
```

Create a new file vpc.tf, populate it with this content:

```bash
# Get available zones in the region
data "google_compute_zones" "available" {
  region = var.region
}

# VPC Network
resource "google_compute_network" "main" {
  name                    = var.network_name
  auto_create_subnetworks = false
}
```

# Private Subnets & Tagging Best Practices

Creating Private Subnets

ate a new file subnets.tf. This a sample of my terraform code for creating 4 private subnet and 2 public subnets:

```bash 
# Dynamically Create Private Subnets
resource "google_compute_subnetwork" "private" {
  count = var.preferred_number_of_private_subnets

  name          = "private-subnet-${count.index + 1}"
  ip_cidr_range = var.private_subnet_cidrs[count.index]
  region        = var.region
  network       = google_compute_network.main.id

  private_ip_google_access = true

}

# Dynamically Create Public Subnets
resource "google_compute_subnetwork" "public" {
  count = var.preferred_number_of_public_subnets

  name          = "public-subnet-${count.index + 1}"
  ip_cidr_range = var.public_subnet_cidrs[count.index]
  region        = var.region
  network       = google_compute_network.main.id

  private_ip_google_access = false
}
```
And make sure to create a variables.tf file and let it have the content:

```bash
variable "project_id" {
  description = "GCP Project ID"
  type        = string
}

variable "region" {
  description = "GCP Region"
  type        = string
}

variable "zone" {
  description = "GCP Zone"
  type        = string
}

variable "network_name" {
  description = "VPC network name"
  type        = string
}

variable "preferred_number_of_public_subnets" {
  description = "Number of public subnets"
  type        = number
}

variable "vm_name" {
  description = "Virtual machine name"
  type        = string
}

variable "machine_type" {
  description = "VM machine type"
  type        = string
}

variable "environment" {
  description = "Environment name"
  type        = string
}

variable "public_subnet_cidrs" {
  description = "List of public subnet CIDR ranges"
  type        = list(string)
}

variable "preferred_number_of_private_subnets" {
  description = "Number of private subnets"
  type        = number
  default     = 4
}

variable "private_subnet_cidrs" {
  description = "List of private subnet CIDR ranges"
  type        = list(string)
  default     = [
    "10.0.0.0/24",
    "10.0.1.0/24",
    "10.0.2.0/24",
    "10.0.3.0/24"
  ]
}

variable "labels" {
  description = "Labels applied to resources"
  type        = map(string)

  default = {
    environment = "production"
    owner       = "ennoiaconcept@gmail.com"
    managed_by  = "terraform"
  }
}

variable "image" {
  description = "VM image for instance template"
  type        = string
  default     = "ubuntu-2204-lts"
}

variable "master_username" {
  default = "admin"
}

variable "master_password" {
  sensitive = true
}
```

Then go ahead to create a terraform.tfvars file with contents akin to this:

```bash
project_id = "project-aeeb97f2-604e-4484-aa7"

# Region and Zone
region = "us-central1"
zone   = "us-central1-a"

# Network
network_name = "main-network"

# Number of subnets
preferred_number_of_public_subnets  = 2
preferred_number_of_private_subnets = 4

# Public Subnet CIDRs
public_subnet_cidrs = [
  "10.0.1.0/24",
  "10.0.2.0/24"
]

# Private Subnet CIDRs
private_subnet_cidrs = [
  "10.0.10.0/24",
  "10.0.11.0/24",
  "10.0.12.0/24",
  "10.0.13.0/24"
]

# VM configuration
vm_name      = "todo"
machine_type = "e2-micro"

# Environment tags
environment = "production"

labels = {
  Environment = "production"
  Owner-Email = "ennoiaconcept@gmail.com"
  Managed-By  = "Terraform"
  Project     = "PBL"
}

image = "ubuntu-2204-lts"
```

# Internet Gateway Configuration

## Creating the Internet Gateway

Create a new file internet access.tf:

```bash
resource "google_compute_route" "internet_access" {
  name             = "internet-route"
  network          = google_compute_network.main.id
  dest_range       = "0.0.0.0/0"
  next_hop_gateway = "default-internet-gateway"
  priority         = 1000
}
```

# NAT Gateway Configuration

## Creating Elastic IP and NAT Gateway
Create a new file nat.tf:

```bash
resource "google_compute_router" "nat_router" {
  name    = "nat-router"
  network = google_compute_network.main.id
  region  = var.region
}

resource "google_compute_router_nat" "nat" {
  name                       = "nat-gateway"
  router                     = google_compute_router.nat_router.name
  region                     = var.region
  nat_ip_allocate_option      = "AUTO_ONLY" 
  source_subnetwork_ip_ranges_to_nat = "ALL_SUBNETWORKS_ALL_IP_RANGES"

  log_config {
    enable = true
    filter = "ALL"
  }
}
```

# Identity and Access Management (IAM)

Create a new file roles-and-policy.tf:

```bash
resource "google_service_account" "sa" {
  account_id   = "prod-service-account"
  display_name = "prod Service Account"
  }

  resource "google_project_iam_member" "vm_sa_compute" {
  project = var.project_id
  role    = "roles/compute.admin"
  member  = "serviceAccount:${google_service_account.sa.email}"
}

resource "google_project_iam_member" "vm_sa_compute_viewer" {
  project = var.project_id
  role    = "roles/compute.viewer"
  member  = "serviceAccount:${google_service_account.sa.email}"
}

resource "google_project_iam_member" "vm_sa_custom_role" {
  project = var.project_id
  role    = "roles/compute.viewer"
  member  = "serviceAccount:${google_service_account.sa.email}"
}
```

## Security Groups Configuration

Create a new file security.tf:

```bash
resource "google_kms_key_ring" "project_keyring" {
  name     = "project-keyring"
  location = var.region
  project  = var.project_id
}

resource "google_kms_crypto_key" "project_kms" {
  name     = "project-kms"
  key_ring = google_kms_key_ring.project_keyring.id

  lifecycle {
    prevent_destroy = true
  }
}

# -------------------------------
# External Load Balancer Firewall
# -------------------------------
resource "google_compute_firewall" "ext_lb_fw" {
  name    = "ext-lb-fw"
  network = google_compute_network.main.name

  allow {
    protocol = "tcp"
    ports    = ["80", "443"]
  }

  source_ranges = ["0.0.0.0/0"]
  target_tags   = ["nginx"]   

  description = "Allow HTTP and HTTPS from anywhere to NGINX (external LB)"
}

# -------------------------------
# Bastion Host Firewall
# -------------------------------
resource "google_compute_firewall" "bastion_ssh" {
  name    = "bastion-ssh-fw"
  network = google_compute_network.main.name

  allow {
    protocol = "tcp"
    ports    = ["22"]
  }

  source_ranges = ["0.0.0.0/0"]
  target_tags   = ["bastion"]

  description = "Allow SSH access to bastion host"
}

# -------------------------------
# NGINX Reverse Proxy Firewall
# -------------------------------
# HTTPS from external LB
resource "google_compute_firewall" "nginx_https" {
  name    = "nginx-https-fw"
  network = google_compute_network.main.name

  allow {
    protocol = "tcp"
    ports    = ["443"]
  }

  source_tags = ["load-balancer"]
  target_tags = ["nginx"]

  description = "Allow HTTPS from external LB to NGINX"
}

# SSH from bastion
resource "google_compute_firewall" "nginx_ssh" {
  name    = "nginx-ssh-fw"
  network = google_compute_network.main.name

  allow {
    protocol = "tcp"
    ports    = ["22"]
  }

  source_tags = ["bastion"]
  target_tags = ["nginx"]

  description = "Allow SSH from bastion host to NGINX"
}

# -------------------------------
# Internal Load Balancer Firewall
# -------------------------------
resource "google_compute_firewall" "int_alb_https" {
  name    = "int-alb-https-fw"
  network = google_compute_network.main.name

  allow {
    protocol = "tcp"
    ports    = ["443"]
  }

  source_tags = ["nginx"]
  target_tags = ["internal-alb"]

  description = "Allow HTTPS traffic from NGINX to internal ALB"
}

# -------------------------------
# Webserver Firewall
# -------------------------------
# HTTPS from internal ALB
resource "google_compute_firewall" "webserver_https" {
  name    = "webserver-https-fw"
  network = google_compute_network.main.name

  allow {
    protocol = "tcp"
    ports    = ["443"]
  }

  source_tags = ["internal-alb"]
  target_tags = ["webserver"]

  description = "Allow HTTPS from internal ALB to webservers"
}

# SSH from bastion
resource "google_compute_firewall" "webserver_ssh" {
  name    = "webserver-ssh-fw"
  network = google_compute_network.main.name

  allow {
    protocol = "tcp"
    ports    = ["22"]
  }

  source_tags = ["bastion"]
  target_tags = ["webserver"]

  description = "Allow SSH from bastion host to webservers"
}

# -------------------------------
# Datalayer Firewall
# -------------------------------
# NFS from webservers
resource "google_compute_firewall" "datalayer_nfs" {
  name    = "datalayer-nfs-fw"
  network = google_compute_network.main.name

  allow {
    protocol = "tcp"
    ports    = ["2049"]
  }

  source_tags = ["webserver"]
  target_tags = ["datalayer"]

  description = "Allow NFS from webservers to datalayer"
}

# MySQL from bastion
resource "google_compute_firewall" "datalayer_mysql_bastion" {
  name    = "datalayer-mysql-bastion-fw"
  network = google_compute_network.main.name

  allow {
    protocol = "tcp"
    ports    = ["3306"]
  }

  source_tags = ["bastion"]
  target_tags = ["datalayer"]

  description = "Allow MySQL from bastion to datalayer"
}

# MySQL from webservers
resource "google_compute_firewall" "datalayer_mysql_webserver" {
  name    = "datalayer-mysql-webserver-fw"
  network = google_compute_network.main.name

  allow {
    protocol = "tcp"
    ports    = ["3306"]
  }

  source_tags = ["webserver"]
  target_tags = ["datalayer"]

  description = "Allow MySQL from webservers to datalayer"
}
```
# SSL/TLS Certificate
Before creating load balancers, we will set up an SSL certificate using Google ssl certificate, then create a public hosted zone and the necessary records.

Create a new file cert.tf:

```bash
resource "google_compute_ssl_certificate" "self_signed" {
  name        = "self-signed-cert"
  private_key = file("private-key.pem")
  certificate = file("certificate.pem")
}
```
# ⚖️Load Balancer Configuration

Now let us create both external and internal load balancers. Create loadbalancers.tf:

```bash
resource "google_compute_global_address" "ext_alb_ip" {
  name = "ext-alb-ip"
}

resource "google_compute_backend_service" "ext_alb_backend" {
  name                  = "ext-alb-backend"
  protocol              = "HTTP"
  load_balancing_scheme = "EXTERNAL"

  backend {
    group = google_compute_instance_group.webserver_group.self_link
  }

  health_checks = [google_compute_health_check.ext_alb_hc.id]
}

resource "google_compute_health_check" "ext_alb_hc" {
  name               = "ext-alb-hc"
  check_interval_sec = 10
  timeout_sec        = 5
  healthy_threshold  = 2
  unhealthy_threshold = 2

  http_health_check {
    request_path = "/"
    port         = 80
  }
}

resource "google_compute_url_map" "ext_alb_map" {
  name            = "ext-alb-url-map"
  default_service = google_compute_backend_service.ext_alb_backend.self_link
}

resource "google_compute_target_http_proxy" "ext_alb_proxy" {
  name    = "ext-alb-proxy"
  url_map = google_compute_url_map.ext_alb_map.self_link
}

resource "google_compute_global_forwarding_rule" "ext_alb_fw" {
  name       = "ext-alb-fw"
  ip_address = google_compute_global_address.ext_alb_ip.address
  port_range = "80"
  target     = google_compute_target_http_proxy.ext_alb_proxy.self_link
}
```
# Launch Templates Configuration
Create a new file asg-wordpress-tooling.tf:

```bash
resource "google_compute_instance_template" "wordpress_template" {
  name         = "wordpress-template"
  machine_type = "e2-micro"

  disk {
    boot         = true
    auto_delete  = true
    source_image = data.google_compute_image.ubuntu.self_link
  }

  network_interface {
    network    = google_compute_network.main.id
    subnetwork = google_compute_subnetwork.private[0].id
  }

  metadata_startup_script = file("${path.module}/wordpress.sh")

  tags = ["webserver"]

  service_account {
    email  = google_service_account.sa.email
    scopes = ["cloud-platform"]
  }
}

resource "google_compute_region_instance_group_manager" "wordpress_mig" {
  name               = "wordpress-mig"
  region             = var.region
  base_instance_name = "wordpress"

  version {
    instance_template = google_compute_instance_template.wordpress_template.id
  }

  target_size = 1
}

resource "google_compute_autoscaler" "wordpress_autoscaler" {
  name   = "wordpress-autoscaler"
  target = google_compute_region_instance_group_manager.wordpress_mig.id

  autoscaling_policy {
    min_replicas = 1
    max_replicas = 2

    cpu_utilization {
      target = 0.6
    }
  }
}

resource "google_compute_instance_template" "tooling_template" {
  name         = "tooling-template"
  machine_type = "e2-micro"

  disk {
    boot         = true
    auto_delete  = true
    source_image = data.google_compute_image.ubuntu.self_link
  }

  network_interface {
    network    = google_compute_network.main.id
    subnetwork = google_compute_subnetwork.private[0].id
  }

  metadata_startup_script = file("${path.module}/tooling.sh")

  tags = ["webserver"]

  service_account {
    email  = google_service_account.sa.email
    scopes = ["cloud-platform"]
  }
}

resource "google_compute_region_instance_group_manager" "tooling_mig" {
  name               = "tooling-mig"
  region             = var.region
  base_instance_name = "tooling"

  version {
    instance_template = google_compute_instance_template.tooling_template.id
  }

  target_size = 1
}

resource "google_compute_autoscaler" "tooling_autoscaler" {
  name   = "tooling-autoscaler"
  target = google_compute_region_instance_group_manager.tooling_mig.id

  autoscaling_policy {
    min_replicas = 1
    max_replicas = 2

    cpu_utilization {
      target = 0.6
    }
  }
}
```
create a file asg-bastion-nginx.tf

```bash
resource "google_compute_instance_template" "nginx_template" {
  name         = "nginx-template"
  machine_type = "e2-micro"

  disk {
    boot         = true
    auto_delete  = true
    source_image = var.image
  }

  network_interface {
    network    = google_compute_network.main.id
    subnetwork = google_compute_subnetwork.public[0].id
    access_config {} 
  }

  metadata_startup_script = file("${path.module}/nginx.sh")

  tags = ["nginx"]

  service_account {
    email  = google_service_account.sa.email
    scopes = ["cloud-platform"]
  }
}

resource "google_compute_region_instance_group_manager" "nginx_mig" {
  name               = "nginx-mig"
  region             = var.region
  base_instance_name = "nginx"

  version {
    instance_template = google_compute_instance_template.nginx_template.id
  }

  target_size = 1
}

resource "google_compute_autoscaler" "nginx_autoscaler" {
  name   = "nginx-autoscaler"
  target = google_compute_region_instance_group_manager.nginx_mig.id

  autoscaling_policy {
    max_replicas = 2
    min_replicas = 1

    cpu_utilization {
      target = 0.6
    }
  }
}

data "google_compute_image" "ubuntu" {
  family  = "ubuntu-2204-lts"
  project = "ubuntu-os-cloud"
}
```
# Storage Configuration - EFS and RDS

# Elastic File System (EFS)

First, let's set up EFS for shared storage between our WordPress and Tooling instances.

Create a new file efs.tf:

```bash
resource "google_kms_key_ring" "acs_keyring" {
  name     = "acs-keyring"
  location = var.region
  project  = var.project_id
}

resource "google_kms_crypto_key" "acs_kms" {
  name     = "acs-kms-key"
  key_ring = google_kms_key_ring.acs_keyring.id

  lifecycle {
    prevent_destroy = true
  }
}

resource "google_kms_crypto_key_iam_member" "kms_admin" {
  crypto_key_id = google_kms_crypto_key.acs_kms.id
  role          = "roles/cloudkms.admin"

  member = "user:ennoiaconcept@gmail.com" 
}
```
# RDS Configuration

Now, let's set up the RDS instance for our database needs. Create rds.tf:

```bash
resource "google_compute_global_address" "private_ip_alloc" {
  name          = "private-ip-range"
  purpose       = "VPC_PEERING"
  address_type  = "INTERNAL"
  prefix_length = 16
  network       = google_compute_network.main.id
}

resource "google_service_networking_connection" "private_vpc_connection" {
  network                 = google_compute_network.main.id
  service                 = "servicenetworking.googleapis.com"
  reserved_peering_ranges = [google_compute_global_address.private_ip_alloc.name]
}

resource "google_sql_database_instance" "acs_sql" {
  name             = "acs-mysql"
  database_version = "MYSQL_5_7"
  region           = var.region

  settings {
    tier = "db-f1-micro"   # closest to t2.micro

    availability_type = "REGIONAL"  # Multi-AZ equivalent

    ip_configuration {
      ipv4_enabled    = false
      private_network = google_compute_network.main.id
    }

    backup_configuration {
      enabled = true
    }
  }

  deletion_protection = false

  depends_on = [google_service_networking_connection.private_vpc_connection]
}

resource "google_sql_database" "acs_db" {
  name     = "daviddb"
  instance = google_sql_database_instance.acs_sql.name
}

resource "google_sql_user" "acs_user" {
  name     = var.master_username
  instance = google_sql_database_instance.acs_sql.name
  password = var.master_password
}
```
# Conclusion

## Project Summary

We have successfully created a robust, scalable AWS infrastructure using Terraform, implementing:

Networking	VPC, Subnets, Gateways	✅
Security	IAM, Security Groups, SSL	✅
Compute	EC2, Auto Scaling	✅
Storage	EFS, RDS	✅
Load Balancing	External/Internal ALB	✅