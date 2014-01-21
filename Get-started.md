NOTE: this document is outdated! Currently we don't use Gerrit for development of libpalaso.

This document describes the workflow and setup for a FieldWorks developer to contribute changes to Palaso.

Currently the main palaso repo is still in Mercurial, so all changes have to go in branches that are named `fw/*`, e.g. `fw/KeyboardingV2`. The changes will be submitted through Gerrit.

# Clone repo and setup

    git clone https://github.com/sillsdev/palaso.git
    cd palaso
    git config remote.origin.pushurl ssh://<gerritusername>@gerrit.lsdev.sil.org:59418/palaso.git
    git config alias.review '!sh -c "<path to fwmeta>/review.sh \$@" -'
    wget --output-document=.git/hooks/commit-msg https://gerrit.lsdev.sil.org/tools/hooks/commit-msg
    chmod +x .git/hooks/commit-msg

if wget fails you can try curl instead:

    curl -o .git/hooks/commit-msg https://gerrit.lsdev.sil.org/tools/hooks/commit-msg

# Upload change for code review
Changes for code review can be uploaded with:

    git review <destination-branch> <topic>

e.g.

    git review fw/KeyboardingV2 FWNX-1150