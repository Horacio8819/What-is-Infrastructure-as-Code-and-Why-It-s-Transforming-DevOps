# What-is-Infrastructure-as-Code-and-Why-It-s-Transforming-DevOps
Software development and successful testing is not sufficient since the it has to be avaible for costomer to use it.
Software delivery for costomer will therefore include of all of the work you need to do to make the code available to a customer,
such as running that code on production servers, making the code resilient to outages and traffic spikes, and protecting the code from attackers.
In this post, I’ll break down what IaC is, why it matters, and why I’ve decided to focus on learning Terraform as part of my 30-day challenge.

---

## What is Infrastructure as Code?

Infrastructure as Code (IaC) is the practice of managing and provisioning infrastructure—servers, networks, databases, and more—using code instead of manual processes.

Traditionally  much of the work had to do with physically hooking up hardware (e.g., racking servers, hooking
up network cables) and further infrastructure setup such as:

* Clicking through cloud dashboards
* Manually configuring servers
* Writing ad hoc scripts

This approach is slow, error-prone, unpredictable release, frequent Outages and downtime and difficult to reproduce.

IaC solves this by allowing you to:

* Define infrastructure in configuration files
* Version control your infrastructure like application code
* Automate provisioning and updates, self-healing systems and monitoring and alerting mechanism

Furthernore the main purpose of infrastructure as code (IaC) is that you write and execute code to define, deploy, update, and destroy your infrastructure.
In short, IaC turns infrastructure into something predictable, repeatable, and scalable.

### The Problem IaC Solves

Before IaC, teams often struggled with:

* **Configuration drift**: Environments becoming inconsistent over time
* **Manual errors**: Small mistakes causing outages or misconfigurations
* **Lack of reproducibility**: Difficulty recreating environments
* **Slow deployments**: Manual setup taking hours or days

IaC addresses all of these by introducing automation, consistency, and transparency.

---

## Declarative vs Imperative Approaches

One of the most important concepts in IaC is understanding the difference between *declarative* and *imperative* approaches.
to illustrate our example we will deploy 5 servers (EC2 instances on AWS) to run an AMI with ID ami-0fb653ca2d3203ac1 (Ubuntu 20.04)

#### Ansible (imperative approach)
        - ec2:
            count: 10
            image: ami-0fb653ca2d3203ac1
            instance_type: t2.micro

#### Terraform (declarative approach)
        resource "aws_instance" "example" {
          count = 10
          ami = "ami-0fb653ca2d3203ac1"
          instance_type = "t2.micro"
        }

### Imperative Approach

The imperative approach also called focuses on *how* to achieve a desire end result.
You write a code that specifies:

* Step-by-step instructions
* The exact sequence of operations

Idea behind:

> “Create a server, then install software, then configure settings.”

This is similar to writing a script where each command runs in order.

**Pros:**

* Fine-grained control
* Easier to understand step-by-step execution

**Cons:**

* Harder to maintain
* After deploying if we update 10 Servers (count: 10), it will lead to 15 Servers, therefore one need always to remenber what was deploy before.
* knowing the full history of every change that has ever happened is harder and therefore also limit core reusability
* Not idempotent by default (running twice may break things)
* More prone to errors

---

### Declarative Approach

The declarative approach focuses on *what* the final state should be.

You define:

* The desired end state of your infrastructure

Example mindset:

> “I want a server with these specifications and this configuration.”

The system then figures out how to achieve that state.

**Pros:**

* Cleaner and more concise
* By updating the servers to 10, just 5 will be created, so terraform figure the end of state
* Idempotent (safe to run multiple times)
* Easier to maintain and scale

**Cons:**

* Less control over execution details
* Can feel abstract at first

---

## Why Terraform is Worth Learning

Terraform has become one of the most popular IaC tools—and for good reason.

Here’s why it stands out:

### 1. Cloud-Agnostic

Terraform works across multiple providers (AWS, Azure, Google Cloud, and more). This means you’re not locked into a single ecosystem.

### 2. Declarative Syntax

It uses a declarative configuration language (HCL), making it easier to define infrastructure without worrying about step-by-step execution.

### 3. State Management

Terraform keeps track of your infrastructure state, allowing it to determine what changes are needed and apply them safely.

### 4. Strong Ecosystem

With a large community and extensive provider support, you can manage almost any type of infrastructure.

### 5. Real-World Relevance

Terraform is widely used in industry, making it a valuable skill for DevOps and cloud engineering roles.

---

## My Goals for This 30-Day Challenge

As part of this challenge, I’m committing to publishing one post per week while building hands-on skills.

Here’s what I want to achieve:

* **Understand IaC fundamentals deeply**
  Not just theory, but how and why it works in real systems

* **Become comfortable with Terraform**
  Writing configurations, managing state, and deploying real infrastructure

* **Build real projects**
  Deploying applications, setting up networks, and automating environments

* **Document everything publicly**
  Sharing what I learn through blog posts to reinforce understanding

* **Stay consistent**
  The goal isn’t perfection—it’s progress through regular practice

---

## Final Thoughts

Infrastructure as Code is more than just a toolset—it’s a shift in mindset. It brings software engineering principles into infrastructure management, making systems more reliable, scalable, and maintainable.

As I continue this challenge, I’ll be diving deeper into Terraform and sharing practical examples along the way.

If you’re also learning DevOps or cloud technologies, now is a great time to start with IaC—it’s quickly becoming a foundational skill.

---
