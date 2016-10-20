# Currently known issues with the Newton release

- Horizon with python-openssl installed often throws SSLError: ('bad handshake SysCallError(0, None)), when the OpenStack endpoints are TLS secured. The workaround is to remove python-openssl, but this is required by other packages. To solve this issue, install Horizon to a separate machine (an lxd container can be a good cheap choice).

- Magnum package misses the alembic stuff. The package itself is corrected in the cloud archive, however the package index is not. Workaround: after the installer bails out with an error during Magnum install, upgrade manually with the 3.1.1-1~cloud0_all versions from http://ubuntu-cloud.archive.canonical.com/ubuntu/pool/main/m/magnum/

- Neutron LBaaS v1 package is broken, so the default is now the LBaaS v2. Unfortunatly, Ubuntu doesn't ship the Horizon dashboard for LBaaS v2.