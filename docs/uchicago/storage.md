# Data Storage at UChicago

## Storage Limits

| Filesystem | Quota | Path          | Backed up? | Notes                                                  |
| ---------- | ----- | ------------- | ---------- | ------------------------------------------------------ |
| `$home`    | 100GB | `/home/$user` | Yes        | Solid-state filesystem, shared to all worker nodes     |
| `$data`    | 5 TB  | `/data/$user` | No         | CephFS filesystem, shared to all worker nodes          |
| `$scratch` | n/a   | `/scratch`    | No         | Ephemeral storage for workloads, local to worker nodes |

Shared group space under `/data/projects/<project>` is also available on
request; see [Project space](#project-space-dataprojects).

## Filesystems

The UChicago analysis facility has three filesystems with a clearly defined
role. Please be aware of each of these roles when running workloads.

| Filesystem | Function                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `$home`    | Your home area is intended to store small files like analysis code, scripts, small samples. Please store your big data files on the `$data` filesystem.                                                                                                                                                                                                                                                                                                                  |
| `$data`    | This directory is the dedicated shared filesystem to storage data, i.e. the big files, that is, for example your data samples.                                                                                                                                                                                                                                                                                                                                           |
| `$scratch` | This filesystem is an ephemeral storage for workloads and local to worker nodes. Jobs start in their submit directory on `$home`; the job's scratch directory is `$_CONDOR_SCRATCH_DIR` (see [Batch System](batch.md#do-not-transfer-files-that-are-already-on-home)). Output data written to scratch will need to be staged to the shared filesystem or it will be lost!. In the next sections you can find examples and more details about this directory and its use. |

## Which Filesystem to Use

Your account on the UChicago Analysis Facility will be allocated space on the
`$HOME` and `$DATA` filesystems when your account is approved. By default, we
give each user 100GB of storage on the `$HOME` filesystem (i.e.,
`/home/<username>`). This filesystem is backed up weekly and is more optimized
for small files such as job logs, submit files, code and so on.

Data files, on the other hand, should be placed in the `$DATA` filesystem
(`/data/<username>`) which is more suitable for large files but is **not**
backed up. By default, you will be given a 5TB quota on this filesystem. If you
are working on an analysis that requires more local storage, please
[contact the UChicago facility team](../getting_help.md#facility-specific-support)
and we'll do our best to accommodate your request.

Finally, jobs submitted to HTCondor will be assigned to a server with one or
more dedicated high-speed "scratch" disks to use as working space when
processing your jobs, each with a few TB of available space. This is important
for two reasons:

- The scratch disk is _local_. We strongly recommend that you copy your input
  data from `$DATA` to `$SCRATCH` when running a job because this will generally
  deliver the best performance.
- The scratch disk is _ephemeral_. HTCondor will automatically clean up the
  scratch disk for the next workload when your job has finished using it.

!!! warning "Don't lose your data!"

    With this in mind, you will need to make sure that you copy your output data
    away from the `$SCRATCH` filesystem and into the `$DATA` filesystem at the end
    of your job. Any data left in `$SCRATCH` will be lost at the end of your job!
    When submitting jobs, you should try to use the scratch disk whenever possible.
    This will help you be a "good neighbor" to other users on the system, and reduce
    overall stress on the shared filesystems, which can lead to slowness, downtimes,
    etc.

To summarize, please review the following table:

| Filesystem | Best for ...                  | Backup | Access from ...    | Default Quota |
| ---------- | ----------------------------- | ------ | ------------------ | ------------- |
| `$HOME`    | Code, Logs, Submit files      | Weekly | SSH, Jupyter, Jobs | 100GB         |
| `$DATA`    | ROOT files, other large files | None   | SSH, Jupyter, Jobs | 5TB           |
| `$SCRATCH` | Transient job files           | None   | Jobs only          | No quota      |

## Where your directories are visible

`/home/<username>` and `/data/<username>` are your personal areas. They are
mounted as follows:

| Where                              | `/home`                      | `/data`                                    |
| ---------------------------------- | ---------------------------- | ------------------------------------------ |
| Login nodes (SSH)                  | All of `/home`               | All of `/data`, including `/data/projects` |
| HTCondor batch jobs                | All of `/home`               | All of `/data`, including `/data/projects` |
| JupyterHub and BinderHub notebooks | Only your `/home/<username>` | All of `/data`, including `/data/projects` |

Everywhere `/data` is mounted, ordinary Unix permissions decide whether you can
read another user's `/data/<username>` directory. Other users' home directories
are not mounted in notebooks.

!!! tip "Sharing files with other people"

    If several people need to work on the same files, ask for a
    [project space](#project-space-dataprojects) rather than opening up the
    permissions on your own `/data/<username>` directory. A project space has
    its own group, so access doesn't depend on any one person's directory
    permissions, and it lets the facility see which data belongs to which
    project.

## Project space (`/data/projects`)

A project space is a directory under `/data/projects/<project>` on the same
CephFS filesystem as `/data`, shared by a group of users, for example an
analysis team or a supervisor and their students. Each project directory is
owned by a Unix group, `atlas-af.<project>`, and every member of that group can
read and write it.

Project spaces are available on the login nodes, in HTCondor batch jobs, and in
JupyterHub and BinderHub notebooks. In a notebook your project group memberships
are applied when your server starts, so if you were just added to a project,
restart your notebook server to pick up write access.

Project spaces are **not** backed up, the same as `/data/<username>`.

To request a new project space, or to add or remove members of an existing one,
[contact the UChicago facility admins](../getting_help.md#facility-specific-support)
at
[atlas-us-chicago-tier3-admins@cern.ch](mailto:atlas-us-chicago-tier3-admins@cern.ch).
Please include:

- the name you'd like for the project,
- the AF usernames of the people who should have access,
- roughly how much space you expect to need.

## LOCALGROUPDISK

If you need more space to storage data, need to share it with your teamwork or
colleagues who are not necessarily using the UChicago Analysis Facility you can
use LOCALGROUPDISK which is a disk resource for all US-ATLAS members. Check the
Rucio documentation at
[RSE Rucio manage quota](https://rucio-ui.cern.ch/r2d2/manage_quota), type
`MWT2_UC_LOCALGROUPDISK` in the text box:

![rse rucio manage quota](uc_rucio_localgroupdisk.png)

and click the `select` button. If you search your lxplus username you'll see
that you have a default quota of 15TB. For additional space if need beyond 15TB
here is the
[Request form](https://atlas-lgdm.cern.ch/LocalDisk_Usage/USER/RequestFormUsage/).
Remember that you need US-ATLAS VO for the grid certificate.

If you are an ATLAS member but can't find your name go to
[VOMS page](https://lcg-voms2.cern.ch:8443/voms/atlas/user/home.action) and
select `/atlas/usatlas` in the "groups roles" box:

![voms groups roles](uc_vo_roles.png)

### Transfer datasets to LOCALGROUPDISK

To transfer datasets to LOCALGROUPDISK, check the following 3 options:

- Using **r2d2**, make your request in the Rucio page
  [rucio r2d2 request](https://rucio-ui.cern.ch/r2d2/request):
  ![rucio r2d2 request](uc_r2d2_request.png)
- Adding `-destSE` to your PANDA job.
- Via Rucio on the command line

### How to access datasets

To access datasets, you can choose one of the following 3 options.

- In grid-based analyses
- Through XRootD from shared T3’s, check the
  [Data Sharing section](./data_sharing.md).
- Download locally, remember to use the proper filesystem, eg: to storage large
  data samples files use `$data`.
