# Virtual Machine Snapshots and System Recovery

## Project Overview

This cybersecurity and IT administration lab documents how virtual machine snapshots can preserve a known working system state and support recovery after unsuccessful installations, configuration changes, or system instability.

**Lab platform:** Oracle VirtualBox  
**Virtual machines:** Windows 10 and Kali Linux  
**Documented date:** December 17, 2026

The screenshots show snapshot preparation and naming on the Windows 10 VM. The same snapshot management workflow can be applied to Kali Linux and other VirtualBox guests.

## What is a snapshot?

A virtual machine snapshot captures a point-in-time state of a VM, including its virtual disk state and settings (and, when applicable, saved memory state). It allows an administrator to return to that earlier state without reinstalling the operating system.

## Why snapshots matter in the real world

System administrators, IT support specialists, and cybersecurity professionals use snapshots to effectively go back in time to a known working system configuration. They help with:

- Recovering from failed software installations or updates.
- Rolling back configuration changes that cause instability.
- Reducing downtime while troubleshooting.
- Preserving a stable baseline before maintenance.
- Reusing consistent environments for authorized cybersecurity training and testing.

## Taking a snapshot in Oracle VirtualBox

### 1. Open the Snapshots view

Select the correct virtual machine in VirtualBox Manager and open the **Snapshots** view.

![VirtualBox Snapshots view with Windows 10 selected](01-snapshot-manager.webp)

### 2. Select Take

Click **Take** to open the snapshot creation dialog.

![Take Snapshot dialog](02-take-snapshot.webp)

### 3. Give the snapshot a descriptive name

Replace the default name with a description of the VM's state, such as **Original install**.

![Snapshot name entered](03-name-snapshot.webp)

### 4. Add the date

Include the date beside the name so that the specific recovery point is easy to identify. Add a brief description of the system state and click **OK** to create the snapshot.

![Original install dated December 17, 2026](04-dated-snapshot.webp)

## Recommended snapshot workflow

| Checkpoint | When to take it | Purpose |
| --- | --- | --- |
| Original install — 2026-12-17 | After verifying the initial VM is working | Preserve a known-good baseline |
| Before software installation — 2026-12-17 | Before installing software or making major changes | Enable rollback if something goes wrong |
| After successful installation — 2026-12-17 | After installing software and verifying the system is stable | Preserve a new working state |

The latter two names are examples of recommended checkpoints, not additional snapshots shown in the supplied evidence.

## Restoring a snapshot

If a software installation or configuration change causes the VM to become unstable:

1. Preserve any important current work separately; restoring can discard changes made since the selected snapshot.
2. Open VirtualBox Manager and select the correct VM.
3. Open **Snapshots** and select the desired previous recovery point.
4. Choose **Restore** and review the confirmation.
5. Start the VM and verify that the operating system and expected applications work correctly.

This procedure describes how recovery can be performed. The supplied screenshots document snapshot preparation, not a completed restoration test.

## Best practices

- Use clear, descriptive names and dates. ISO-style dates (YYYY-MM-DD) are easy to sort.
- Take a snapshot before major changes and another after verifying the new configuration is stable.
- Document what changed and why.
- Use snapshots for short-term rollback, and manage them to avoid unnecessary storage growth.
- Maintain independent backups: snapshots are not a replacement for backups and may be lost if the host storage fails.

## Skills Demonstrated

- Virtualization and virtual machine management
- Snapshot preparation and documentation
- Recovery planning and rollback procedures
- Change management and troubleshooting
- Cybersecurity lab environment management

## Conclusion

Snapshots provide an important recovery and change-management capability for both cybersecurity labs and everyday IT operations. A properly documented recovery point can help administrators return to a stable configuration and reduce downtime after unexpected problems.
