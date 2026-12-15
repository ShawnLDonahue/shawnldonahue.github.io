---
title: Vide Code Series. Part 8. 
date: 2026-12-14  
categories: [Projects, Vibe Coding, Learning Tools]
tags: [Vibe Coding, crossfit, hiit, emom, JavaScript, Gamification]
author: Shawn
pin: true
image: assets/img/title_images/Project_Vibe_ Code. Diligently.png
---
# Network Deception Environment Using OpenCanary

## Overview

This project focuses on deploying a network deception environment using OpenCanary to identify and monitor unauthorized connection attempts against intentionally exposed services.

The goal is to create a lightweight honeypot that can operate within a home lab environment without requiring additional hardware or paid software.

OpenCanary provides the ability to simulate commonly targeted network services and generate alerts when something attempts to interact with them. This creates an opportunity to observe suspicious network activity, evaluate detection capabilities, and better understand how exposed services can be used to identify potential threats.

## Objectives

- Deploy OpenCanary on an isolated Ubuntu virtual machine.
- Configure simulated network services, including commonly targeted ports.
- Generate controlled connection attempts to validate alerting.
- Capture and review generated security events.
- Evaluate how network deception can supplement traditional security monitoring.
- Document findings and potential applications in an enterprise environment.

## Environment

The project will use existing home lab infrastructure and freely available software.

| Component | Purpose |
|---|---|
| VMware ESXi | Virtualization platform |
| Ubuntu Server | OpenCanary host |
| OpenCanary | Network deception |
| Python | Configuration and potential automation |
| Syslog | Security event collection |
| Zabbix (optional) | Host availability monitoring |

## Implementation

### 1. Deployment

Deploy a dedicated Ubuntu virtual machine and install OpenCanary. The system will be isolated from production and personal devices while allowing controlled access from designated testing systems.

### 2. Service Configuration

Configure OpenCanary to simulate selected network services. These services will be intentionally exposed within the test environment to generate interaction events.

### 3. Detection Validation

Generate controlled connection attempts against the simulated services and verify that OpenCanary correctly identifies and records the activity.

Review generated events to identify available information, including source addresses, targeted services, timestamps, and connection details.

### 4. Event Analysis

Evaluate the generated events and determine how the collected information could be incorporated into a larger security monitoring environment.

Consider potential integrations with centralized logging platforms and existing detection workflows.

## Expected Results

- Functional network deception environment.
- Successful detection of controlled connection attempts.
- Documented security events and alert behavior.
- Evaluation of OpenCanary as a supplemental detection capability.
- Recommendations for deploying deception technology in a larger network environment.

## Security Considerations

The honeypot will operate within an isolated lab environment. No production credentials, sensitive information, or legitimate services will be exposed.

Network access will be restricted to prevent the system from becoming an unintended entry point into other lab infrastructure.

## Why This Matters

Traditional security monitoring generally focuses on identifying suspicious activity against legitimate systems and services.

Deception technology introduces another detection opportunity by creating systems or services that should have little to no legitimate interaction.

In an enterprise environment, unexpected connections to these resources can provide useful indicators of reconnaissance, unauthorized access attempts, or potentially compromised devices.

This project explores how a relatively inexpensive, open-source solution can provide additional visibility without requiring a large security infrastructure investment.

## Project Status

Planned / In Development