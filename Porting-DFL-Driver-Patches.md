# Porting the DFL Driver Patches
The process of porting the DFL driver patches to another kernel depends a lot on the target kernel. Each fpga-ofs-dev branch consists of a base kernel with a set of DFL driver patches on top. A port of the driver to another kernel would require capturing the DFL patches from the top of the branch as well as some set of patches from the base kernel (DFL patches that have already been accepted upstream).

If you are working with a base kernel that is tracking close to the upstream kernel version, then the port should consist mostly of the DFL driver patches from the top of the branch. If you are porting to a much older kernel, then it may be necessary to identify and port a significant number of patches from the upstream kernel. The process of porting driver patches from the upstream kernel is outside of the scope of this documentation.

The information here describes how to view and capture the working set of linux-dfl patches that are not part of the base kernel. By looking at the files that are modified by these patches, you can identify dependencies on code that has already be upstreamed.

## Accessing the code (using fpga-ofs-dev-5.10-lts as an example)

### Clone the linux-dfl repository
    git clone https://github.com/OPAE/linux-dfl.git

### Add a remote reference to the upstream linux repository for access to version tags
    cd linux-dfl
    git remote add linux-stable git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git
    git fetch -t linux-stable

### Check out the driver branch
    git checkout fpga-ofs-dev-5.10-lts

## View the linux-dfl driver patches applied on top of the base kernel
Remove the _--oneline_ option from the command below to see a full description of each patch. The _--first-line_ option collapses each stable kernel merge into a single commit.

    git log --oneline --first-parent v5.10.4..fpga-ofs-dev-5.10-lts

Note that the fpga-ofs-dev-5.10-lts DFL kernel started with a base version of 5.10.4. Also note that among the commits displayed in the git log output are stable kernel updates such as the following:

    467631253a98 Merge stable kernel version 5.10.16

## Capture driver patches applied on top of the upstream 5.10 LTS kernel

The following command will create a subdirectory named _dfl_patches_ which contains a patch-file for each commit. These patches can be applied to another kernel branch using the _git am_ or _patch_ command. You will likely encounter patch conflicts which will have to be resolved when applying these patches to a different kernel branch.

    git format-patch -o dfl_patches --first-parent --no-merges v5.10.4..fpga-ofs-dev-5.10-lts

The _--no_merges_ option in the above command filters out all of the merges associated with stable kernel version updates and results in a list of just the DFL driver patches.

## Cherry-pick driver patches to your kernel branch
The following command can be used to cherry-pick the DFL driver patches directly to a different kernel branch. You will likely encounter patch conflicts which will have to be resolved when applying these patches to a different kernel branch.

    git cherry-pick --first-parent --no-merges v5.10.4..fpga-ofs-dev-5.10-lts

## Optional commits
The following changes should be considered optional, and may be applied or omitted at your discretion.

### 50731b580d32 DEBUG WARNING enable debugfs writing of regmap registers

Include this change to enable writing via debugfs to regmap registers. This change is potentially dangerous and is intended for development only and not recommended for production deployment.

This patch was added, and then later reverted by default. If you want to include debugfs write support in your kernel, then revert or omit the revert patch in your kernel build.

### configs/*

The configs directory was created as a way to document the configuration parameters that are introduced by the DFL driver. These files may be used as part of an automated build process to ensure that all of the necessary configuration parameters have been selected. However, these files will never be submitted to the upstream community and may be omitted from your driver port. There are several patches that manipulate these files, but they do not touch other files and can therefore be safely be removed.
