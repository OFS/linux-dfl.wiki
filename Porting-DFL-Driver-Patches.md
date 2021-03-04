# Porting the DFL Driver Patches
The process of porting the DFL driver patches to another kernel depends a lot on the target kernel. Each fpga-ofs-dev branch consists of a base kernel with a set of DFL driver patches on top. A port of the driver to another kernel would require capturing the DFL patches from the top of the branch as well as some set of patches from the base kernel (DFL patches that have already been accepted upstream).

If you are working with a base kernel that is tracking close to the upstream kernel version, then the port should consist mostly of the DFL driver patches from the top of the branch. If you are porting to a much older kernel, then it may be necessary to identify and port a significant number of patches from the upstream kernel. The process of porting driver patches from the upstream kernel is outside of the scope of this documentation.

The information here describes how to view and capture the working set of linux-dfl patches that are not part of the base kernel. By looking at the files that are modified by these patches, you can identify dependencies on code that has already be upstreamed.

## Accessing the code (using fpga-ofs-dev-5.10-lts as an example)

### Clone the linux-dfl repository
    git clone https://github.com/OPAE/linux-dfl.git

### Add a remote reference to the upstream linux repository for access to version tags
    cd linux-dfl
    git remote add linux git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
    git fetch -t linux

### Check out the driver branch
    git checkout fpga-ofs-dev-5.10-lts

## View the linux-dfl driver patches applied on top of the base kernel
Remove the _--oneline_ option from the command below to see a full description of each patch. The _--first-line_ option collapses each stable kernel merge into a single commit.

    git log --oneline --first-parent v5.10.4..fpga-ofs-dev-5.10-lts

Note that the fpga-ofs-dev-5.10-lts DFL kernel started with a base version of 5.10.4. Also note that among the commits displayed in the git log output are stable kernel updates such as the following:

    467631253a98 Merge stable kernel version 5.10.16

## Capture driver patches applied on top of the upstream 5.10 LTS kernel
Because of periodic kernel version updates, there are "Merge stable kernel version x.xx.xx" commits interspersed with the DFL patches on the fpga-ofs-def-5.10-lts kernel. It is therefore not possible to harvest the DFL patches in a single command. Use the "git log" command above to identify the patches that need to be harvested.

The following commands will create a subdirectory named _dfl_patches_ which contains a patch-file for each commit. These patches can be applied to another kernel branch using the _git am_ or _patch_ command. You will likely encounter patch conflicts which will have to be resolved when applying these patches to a different kernel branch.

    git format-patch -o dfl_patches v5.10.4..cc5bc607d48d
    git format-patch -o dfl_patches --start-number=58 d90ae1c55088..c7f2b81d6219
    git format-patch -o dfl_patches --start-number=60 72484e87d7a6..9a41bdd57ea0
    git format-patch -o dfl_patches --start-number=62 467631253a98..d847e0bf1ef2
    git format-patch -o dfl_patches --start-number=68 4fe7948e1af3..377ced640500

At the time the above example was created, the tip of the fpga-ofs-dev-5.10-lts kernel was commit-id 377ced640500 and the kernel version was 5.10.19. The _--start-number_ values were determined by looking at the highest patch number resulting from the previous command and adding one. The commands in this example result in a sequentially numbered patchset from 1 to 74. Compare the above commands to the previous "git log" example to better understand how the commit ranges for each of the "git format-patch" commands was determined. As the fpga-ofs-dev-5.10-lts branch is further developed, it will be necessary to extend the above commands to include new patches.

## Cherry-pick driver patches to your kernel branch
These commands can be used to cherry-pick the DFL driver patches directly to a different kernel branch. You will likely encounter patch conflicts which will have to be resolved when applying these patches to a different kernel branch. Please refer the previous section for information on determining the appropriate commit ranges to use in the "git-cherry-pick" commands. The ranges are the same as those used for the "git format-patch" commands. As the fpga-ofs-dev-5.10-lts branch is developed, it will be necessary to extend the commit ranges to pick up new commits.

    git cherry-pick v5.8..fpga-ofs-dev-5.8.0
    git cherry-pick v5.10.4..cc5bc607d48d
    git cherry-pick --start-number=58 d90ae1c55088..c7f2b81d6219
    git cherry-pick --start-number=60 72484e87d7a6..9a41bdd57ea0
    git cherry-pick --start-number=62 467631253a98..d847e0bf1ef2
    git cherry-pick --start-number=68 4fe7948e1af3..377ced640500
