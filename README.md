# Wazuh SIEM Home Lab

I built a virtual home lab to practice deploying Wazuh and monitoring Windows and Linux endpoints. The goal was to understand how endpoint activity reaches a central security dashboard and how to check each part of that path when telemetry is missing.

## Lab environment

| Component | Role |
| --- | --- |
| Windows 11 host | Ran the virtual machines and provided browser access to the dashboard |
| Wazuh virtual appliance (OVA) | Hosted the central Wazuh deployment |
| Windows 10 VM | Windows endpoint for Wazuh agent and Sysmon practice |
| Ubuntu VM | Linux endpoint for Wazuh agent practice |

## What I worked on

- Set up the Wazuh virtual appliance and accessed its dashboard from the host.
- Worked through agent setup on Windows 10 and Ubuntu, including how agents reach the Wazuh manager.
- Set up Sysmon on Windows 10 as a source of endpoint telemetry.
- Worked through a manager IP address change and considered how it affects agent connectivity.

## How I would verify event collection

1. Confirm the endpoint's Wazuh agent is active in the dashboard.
2. Launch a benign process such as Notepad on the Windows VM.
3. Check the local Sysmon Operational log for the process creation event.
4. Look for the matching event in Wazuh using the endpoint name and timestamp. If it is missing, check the agent's event-channel configuration and manager connectivity.

## Project status

This write-up describes a lab I built previously. End-to-end Sysmon event collection is the first check I would repeat when revisiting the lab. I would capture the agent status and one matching event as evidence.

## Reference

I used John Hammond's Wazuh walkthrough as a learning reference for this project. [This Cybersecurity Platform Is FREE](https://youtu.be/i68atPbB8uQ)
