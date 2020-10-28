# Porting the DFL Driver Patches
The process of porting the DFL driver patches to another kernel depends a lot on the target kernel. Each fpga-ofs-dev branch consists of a base kernel with a set of DFL driver patches on top. A port of the driver to another kernel would require capturing the DFL patches from the top of the branch as well as some set of patches from the base kernel (DFL patches that have already been accepted upstream).

If you are working with a base kernel that is tracking close to the upstream kernel version, then the port should consist mostly of the DFL driver patches from the top of the branch. If you are porting to a much older kernel, then it may be necessary to identify and port a significant number of patches from the upstream kernel. The process of porting driver patches from the upstream kernel is outside of the scope of this documentation.

The information here describes how to view and capture the working set of linux-dfl patches that are not part of the base kernel. By looking at the files that are modified by these patches, you can identify dependencies on code that has already be upstreamed.

## Accessing the code (using fpga-upstream-dev-5.8.0 as an example)

### Clone the linux-dfl repository
    git clone https://github.com/OPAE/linux-dfl.git

### Add a remote reference to the upstream linux repository for access to version tags
    cd linux-dfl
    git remote add linux git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
    git fetch -t linux

### Check out the driver branch
    git checkout fpga-ofs-dev-5.8.0

## View the linux-dfl driver patches applied on top of the base kernel
Remove the _--oneline_ option from the command below to see a full description of each patch.

    git log --oneline v5.8..fpga-ofs-dev-5.8.0

## Capture driver patches applied on top of the upstream 5.8.0 kernel
This command will create a subdirectory named _dfl_patches_ which contains a patch-file for each commit. These patches can be applied to another kernel branch using the _git am_ or _patch_ command. You will likely encounter patch conflicts which will have to be resolved when applying these patches to a different kernel branch.

    git format-patch -o dfl_patches/ v5.8..fpga-ofs-dev-5.8.0

## Cherry-pick driver patches to your kernel branch
These commands can be used to cherry-pick the DFL driver patches directly to a different kernel branch. You will likely encounter patch conflicts which will have to be resolved when applying these patches to a different kernel branch.

    git checkout <YOUR_KERNEL_BRANCH>
    git cherry-pick v5.8..fpga-ofs-dev-5.8.0