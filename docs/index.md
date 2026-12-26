# @deckyard/synology

A client for the [Synology™ DSM™](https://www.synology.com/dsm) Web API. `call`
reaches any API under `/webapi` and returns the reply's `data` as a
`json.Value`. Typed verbs cover logging in (with 2-step verification and
trusted devices), the system summary, File Station™ (shared folders,
listing, creating, renaming, copying, moving and deleting, upload and
download), Virtual Machine Manager (images, creating, powering and resizing
virtual machines), local users, groups and shared folders with their
permissions, and administration: certificates, snapshots, health, DSM
updates, power, packages, services, the Task Scheduler and Hyper Backup™;
and Container Manager™: containers, images and Compose projects.

**Infrastructure as Code (IaC).** Users, groups, shared folders and their
permissions, services, virtual machines and Compose projects can be
provisioned from a Jennifer program kept in version control and reviewed like
any other code. The create verbs are not idempotent: `createUser`,
`createShare`, `createGuest` and `createProject` fail when the name exists. A
re-runnable script lists what exists first (`users`, `shares`, `guests`,
`projects`); `setUserPassword`, `setSharePermission` and `setService` can be
applied again. There is no plan or diff step, and the deck does not detect
drift.

## Conventions

Snippets assume this import:

```jennifer
import "@deckyard/synology/" as synology;

def c as synology.Client init synology.client("nas.example.com");
$c = synology.login($c, "backup", "secret");
io.printf("%s\n", synology.info($c).version);
```

A `Client` is a value. `login`, `discover` and the `with*` functions return a
changed copy, so assign the result back to `$c`.

File Station paths start with the shared folder: `/photo/2024/a.jpg`, not
`/volume1/photo/2024/a.jpg`. `shares` gives both.

## Guides

| Page | What it covers |
|---|---|
| [Connecting](connecting.md) | the address, certificates, logging in, 2-step verification, sessions, any API |
| [Files](files.md) | shares and folders, changing files, upload and download |
| [Virtual machines](vms.md) | what is there, deploying and running a virtual machine |
| [Users, groups and shares](accounts.md) | accounts and shared folders |
| [Administration](admin.md) | health, certificates, updates and power, packages and services |
| [Snapshots and jobs](jobs.md) | snapshots, Task Scheduler, Hyper Backup |
| [Containers](containers.md) | Compose projects, containers and images |
| [Errors](errors.md) | `SynologyError`, DSM's error codes and the error kinds |

## Requirements

Jennifer 0.29.0 or newer, the default `jennifer` binary, and the `net`
capability. DSM 6.2 or newer; DSM 7 is the main target, and Container
Manager needs DSM 7.2.

## Trademarks

Synology™, DSM™, File Station™, Hyper Backup™ and Container Manager™ are
trademarks of Synology Inc. Docker™ is a trademark of Docker, Inc. Other
product and company names may be trademarks of their respective owners. They
are used only to identify the products this deck works with. This deck is an
independent project, not affiliated with, sponsored or endorsed by Synology
Inc. or Docker, Inc.
