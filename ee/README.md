# Ansible Execution Environment Definition File: Getting Started Guide

This file tells how to build your defined **execution environment (EE)** using **Ansible Builder** (the tool used to build EEs). An **EE** is a container image that bundles all the tools and collections your automation needs to run consistently.

## TL;DR: Build Your Execution Environment

**Quick Start**: Install `ansible-builder`, `podman` (or Docker), and `ansible-navigator`, then run:

```bash
ansible-builder build --file ee.yml --tag ee:latest --container-runtime podman
```

**Important**: This quick start only builds the EE. Please continue reading to configure collection sources, test your EE, push it to a registry, and use it in AAP.

## Step 1: Review What Was Generated

First, let us review the files that were just created for you:

- **ee.yml**: This is your EE's "blueprint." It's the main definition file that ansible-builder will use to construct your image.
- **ee-template.yml**: This is the Ansible self-service automation portal template file that generated this. You can import it and use it as a base to create new templates for your portal.

- **catalog-info.yaml**: This is the Ansible self-service automation portal file that registers this as a "component" in your portal's catalog.

## Step 2: Confirm Access to Collection Sources

No `ansible.cfg` file was generated for this scaffold, so collection-source token configuration steps are omitted.

If your EE needs private Galaxy sources (Automation Hub/PAH/custom Galaxy), create or add an `ansible.cfg` file with the required server and token settings before building.

## Step 3: Install Required Tools

With your configuration ready, you'll need the following tools on your local machine to build the image:

- **ansible-builder** (The tool that builds the EE)
- **A container engine**: Podman (recommended) or Docker
- **ansible-navigator** (For testing your EE)

### Red Hat Supported Installation (Recommended for RHEL/AAP environments)

For Red Hat Enterprise Linux systems with Red Hat Ansible Automation Platform subscriptions:

```bash
# Install all tools via system package manager (Red Hat supported)
sudo dnf install -y ansible-core podman ansible-builder ansible-navigator
```

**Note**: `ansible-builder` and `ansible-navigator` availability via `dnf` depends on your RHEL version and AAP subscription. If not available via `dnf`, use the community method below.

### Community-supported Installation Method

For other systems or when Red Hat packages are not available:

```bash
# Install Ansible tools via pip
pip install ansible-core ansible-builder ansible-navigator
```

## Step 4: Build Your Execution Environment

Now you're ready to build. Open your terminal in this directory and run the build command:

```bash
# This command uses your 'ee.yml' file to build an image
# and tags it as 'ee:latest'

ansible-builder build --file ee.yml --tag ee:latest --container-runtime podman
```

### Command Options:
- You can change the `tag` (e.g., --tag my-custom-ee:1.0)
- If you're using Docker, change the runtime (`--container-runtime docker`)
- Add `--verbosity 2` for more detailed build output

## Step 5 (Recommended): Test Your EE Locally

This is the best way to verify your EE works before you share it. To do this, you can use `ansible-navigator`.

### Create a Test Playbook

Create a file named `playbook.yaml` in this directory:

```yaml
---
- name: Test my new EE
  hosts: localhost
  connection: local
  gather_facts: false
  tasks:
    - name: Print ansible version
      ansible.builtin.command: ansible --version
      register: ansible_version

    - name: Display version
      ansible.builtin.debug:
        var: ansible_version.stdout_lines

    - name: Test collection availability
      ansible.builtin.debug:
        msg: "EE is working correctly!"
```

### Run the Test Playbook

```bash
ansible-navigator run playbook.yaml --eei ee:latest --pull-policy missing
```

If it runs successfully, your EE is working!

**Note**: The playbook provided is a generic example compatible with all correctly built EEs. You may tailor it to better match the EE you have built.

## Step 6: Push to a Container Registry

To use this EE in Ansible Automation Platform (AAP), it must live in a registry. Red Hat recommends using **Private Automation Hub** as your primary registry for enterprise environments.

### Private Automation Hub (Recommended for Red Hat AAP)

Private Automation Hub is the Red Hat supported registry for execution environments in enterprise AAP deployments.

```bash
# Tag the image for your Private Automation Hub
podman tag ee:latest your-pah-hostname/ee:latest

# Login to your Private Automation Hub
podman login your-pah-hostname

# Push the image
podman push your-pah-hostname/ee:latest
```

### Internal/Corporate Registry

```bash
# Use your organization's internal registry URL
podman tag ee:latest your-internal-registry.com/ee:latest
podman login your-internal-registry.com
podman push your-internal-registry.com/ee:latest
```

## Step 7: Use Your EE in Ansible Automation Platform

Once your execution environment is built and pushed to a registry, you need to register it in AAP.

#### Adding Your EE to AAP Controller:

1. Log into **AAP**
2. Navigate to **Automation Execution** → **Infrastructure**  → **Execution Environments**
3. Click **Create execution environment** and provide the details of your execution environment.

#### Using Your EE in Job Templates:

1. Navigate to **Automation Execution** → **Templates**
2. Create a new AAP Job Template or edit an existing one
3. In the **Execution Environment** field, select your newly added EE from the dropdown
4. Save and launch - your playbooks now run in your custom environment

For detailed instructions, see the official Red Hat Ansible Automation Platform documentation:

- [Creating and using execution environments](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html/creating_and_using_execution_environments/index)
- [Ansible Automation Platform Job Templates](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html/using_automation_execution/controller-job-templates#controller-create-job-template)

## Step 8 (Optional): Import EE template into self-service automation portal

If you want to reuse this execution environment template for future projects, you can import the generated **ee.yml** file into your self-service automation portal.

#### Prerequisites:

- You must be logged in to self-service automation portal as an Ansible Automation Platform administrator

#### How to Import:

1. **Access the portal and add template**: Navigate to your self-service automation portal, go to the **Templates** page, and click **Add template**.
2. **Import from Git repository**: Enter the Git SCM URL containing your `ee.yml` file, click **Analyze** to validate, review the details, then click **Import**.
3. **Configure RBAC**: Set up Role-Based Access Control (RBAC) to allow users to view and run your custom Execution Environment template

Once imported and configured, other users can use your template as a starting point for their own execution environment projects, promoting consistency and best practices across your automation initiatives.

For detailed instructions, see the [self-service automation portal documentation](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html/using_self-service_automation_portal/self-service-working-templates_aap-self-service-using#self-service-add-template_self-service-working-templates).
