# oc openshift client installieren
einen Fehler erhalten:

oc command fails due to missing glibc library
Solution Verified - Updated November 7 2024 at 3:37 PM - English
Environment

    Red Hat OpenShift Container Platform
        4.16+

Issue

    oc commands fail with the following error:
    [Raw](https://access.redhat.com/solutions/7077895#)

    $ oc version
    oc: /lib64/libc.so.6: version `GLIBC_2.33' not found (required by oc)
    oc: /lib64/libc.so.6: version `GLIBC_2.34' not found (required by oc)
    oc: /lib64/libc.so.6: version `GLIBC_2.32' not found (required by oc)

Resolution

    To resolve this error, use the following links to download the latest stable OpenShift CLI (oc) version that is compiled with RHEL 8 for your architecture:
        amd64: [https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/stable/openshift-client-linux-amd64-rhel8.tar.gz](https://access.redhat.com/bounce/?externalURL=https%3A%2F%2Fmirror.openshift.com%2Fpub%2Fopenshift-v4%2Fx86_64%2Fclients%2Focp%2Fstable%2Fopenshift-client-linux-amd64-rhel8.tar.gz)
        arm64: [https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/stable/openshift-client-linux-arm64-rhel8.tar.gz](https://access.redhat.com/bounce/?externalURL=https%3A%2F%2Fmirror.openshift.com%2Fpub%2Fopenshift-v4%2Fx86_64%2Fclients%2Focp%2Fstable%2Fopenshift-client-linux-arm64-rhel8.tar.gz)
        s390x: [https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/stable/openshift-client-linux-s390x-rhel8.tar.gz](https://access.redhat.com/bounce/?externalURL=https%3A%2F%2Fmirror.openshift.com%2Fpub%2Fopenshift-v4%2Fx86_64%2Fclients%2Focp%2Fstable%2Fopenshift-client-linux-s390x-rhel8.tar.gz)
        ppc64le: [https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/stable/openshift-client-linux-ppc64le-rhel8.tar.gz](https://access.redhat.com/bounce/?externalURL=https%3A%2F%2Fmirror.openshift.com%2Fpub%2Fopenshift-v4%2Fx86_64%2Fclients%2Focp%2Fstable%2Fopenshift-client-linux-ppc64le-rhel8.tar.gz)

sudo cp kubectl /usr/local/bin/
sudo cp oc /usr/local/bin/
