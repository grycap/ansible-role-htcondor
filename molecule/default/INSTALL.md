Molecule dependencies
======================

The scenario installs the role's Galaxy dependencies and the ansible.posix
collection from requirements.yml. Run it from the role root with:

    molecule test

Select a supported test image with MOLECULE_DISTRO (ubuntu2404 or
rockylinux9). Docker must be available to Molecule. The role installs HTCondor
from its upstream package repository, so the converge requires network access.
