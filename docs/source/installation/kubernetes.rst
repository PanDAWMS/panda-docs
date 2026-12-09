PanDA System Kubernetes Deployment
===================================

Main Components
---------------
* PanDA: Workload manager, manages/schedules tasks and jobs.

  * panda-server
  * panda-JEDI
  * panda-database (postgresql)

* Harvester: Resource facing service to submit pilots to Grid/Cloud.

  * Harvester
  * Harvester-db (mariadb)

* iDDS: Workflow manager, manages the dependencies of tasks and jobs.

  * rest
  * daemon
  * database (postgresql)

* bigmon: panda monitor

* activemq: messaging service

* IAM: OIDC authentication service

  * indigo-iam-login_service
  * database (mariadb)

Setting up a k8s cluster at CERN
-------------------------------------
You can create a k8s cluster at CERN by following the CERN Kubernetes instructions here: https://kubernetes.docs.cern.ch/docs/getting-started/#create-a-cluster
It is fine to use your personal OpenStack project if this cluster is to be used solely for testing. If you plan to use it for production, you should request a new OpenStack project from the CERN IT department.
To create a new OpenStack project, you can follow the instructions here: https://clouddocs.web.cern.ch/projects/creating_projects.html
Before creating a kubernetes cluster, please first follow this guide to create a keypair: https://clouddocs.web.cern.ch/tutorial/create_your_openstack_profile.html
You can create a kubernetes cluster by running the following command:

.. prompt:: bash

  [ekaravak@lxplus981 ~]$ openstack coe cluster create PanDA-DOMA-k8s --keypair lxplus --cluster-template kubernetes-1.29.2-2 --node-count 4 --flavor m2.xlarge --master-flavor m2.xlarge --merge-labels --labels cern_enabled=true,ingress_controller=nginx,cinder_csi_enabled=True

This will create a k8s cluster with 1 master node of xlarge flavor and 4 nodes of xlarge flavor. If the xlarge flavor is not available, you can use a different flavor or request it from the CERN IT department by opening a SNOW request ticket. Please make sure you are using the latest cluster template version (kubernetes-1.29.2-2 in our example).

The following command will show the status of the cluster:

.. prompt:: bash

  [ekaravak@lxplus981 ~]$ openstack coe cluster list

It should be ``CREATE_IN_PROGRESS`` while it is being created and ``CREATE_COMPLETE`` when it is ready.

You may need to ``source ~/.openrc`` and ``eval $(ai-rc PROJECT_NAME)`` beforehand. Once ``status`` is in ``CREATE_COMPLETE``, you can generate an access
token with

.. prompt:: bash

   [ekaravak@lxplus981 ~]$ openstack coe cluster config PanDA-DOMA-k8s > panda-k8s-env.sh
   [ekaravak@lxplus981 ~]$ source panda-k8s-env.sh

Keep the generated ``panda-k8s-env.sh`` and ``.config`` files for further usage. Let's check our nodes now.


.. prompt:: bash

  [ekaravak@lxplus981 ~]$ kubectl get nodes
  NAME                                   STATUS   ROLES    AGE    VERSION
  panda-doma-k8s-xyz-master-0   Ready    master   137m   v1.29.2
  panda-doma-k8s-xyz-node-0     Ready    <none>   120m   v1.29.2
  panda-doma-k8s-xyz-node-1     Ready    <none>   120m   v1.29.2
  panda-doma-k8s-xyz-node-2     Ready    <none>   120m   v1.29.2
  panda-doma-k8s-xyz-node-3     Ready    <none>   119m   v1.29.2

PanDA Helm charts use nginx
`advanced configuration with snippets <https://docs.nginx.com/nginx-ingress-controller/configuration/ingress-resources/advanced-configuration-with-snippets/>`_
and for secure connection one will also need the SSL passthrough, so nginx is
a must. So we need to setup the ingress controller on all 4 nodes (excluding the master):

.. prompt:: bash

  [ekaravak@lxplus981 ~]$ kubectl label node panda-doma-k8s-xyz-node-0 role=ingress
  node/panda-doma-k8s-xyz-node-0 labeled

We do the same for the remaining nodes. To enabled snippets (they are disabled by default), edit the config of ingress
controller by running:

.. prompt:: bash

  [ekaravak@lxplus981 ~]$ kubectl edit cm -n kube-system cern-magnum-ingress-nginx-controller

and setting ``"allow-snippet-annotations"`` from ``"false"`` to ``"true"`` (caveat: it *must* be a string).

Regarding SSL passthrough: CERN Magnum clusters already have ``--enable-ssl-passthrough=true`` set in the ingress controller by default, so no controller-level action is required. SSL passthrough is needed for x509/GRID proxy certificate authentication, as GRID proxy certificates use a non-standard X.509 chain (the user certificate has ``CA:FALSE``) that nginx cannot verify with standard SSL termination. With SSL passthrough enabled at the controller, you only need to set the annotation in your helm values for the panda-server ingress:

.. code-block:: yaml

   server:
     ingress:
       annotations:
         nginx.ingress.kubernetes.io/ssl-passthrough: "true"

This makes nginx forward raw TCP directly to Apache, which handles the full SSL handshake including GRID proxy certificate verification via ``mod_gridsite``.

We now need to set up the LanDB aliases, if we assume that the cluster name is ``panda-doma-k8s`` and the node names are ``panda-doma-k8s-xyz-node`` and we have 4 nodes, we can run the following command to set the aliases for each node. The aliases are comma separated and are in the form of ``<cluster_name>-<component>--load-N-``. For example, the first node (node-0) will have the alias ``panda-doma-k8s-xyz-node-load-1-``. The command to set the aliases is as follows:

.. prompt:: bash

  [ekaravak@lxplus981 ~]$ CLUSTER_NAME=panda-doma-k8s; NODE_NAME=$CLUSTER_NAME-xyz-node
  for N in 1 2 3 4 ; do
   openstack server set \
       --property landb-alias="$CLUSTER_NAME--load-$N-,$CLUSTER_NAME-harvester--load-$N-,$CLUSTER_NAME-panda--load-$N-,$CLUSTER_NAME-idds--load-$N-,$CLUSTER_NAME-bigmon--load-$N-,$CLUSTER_NAME-server--load-$N-" \
       NODE_NAME-$((N-1)) ; done

Then you can deploy PanDA as instructed in the guide below. We use `CERN Root CA <https://ca.cern.ch/ca/>`_ to obtain host certificates
("CERN Host Certificates" / "New CERN Host Certificate" / "Automatic Certificate Generation"). This CA is not provided in the generic Docker images (nor by PanDA images installed by Helm).
Make sure you copy the certificate in the `secrets/files` directory for `bigmon_certs`, `harvester_certs` and `panda_certs` (you will need the `hostkey.pem`, `hostcert.pem` and `chain.pem` files).

Github module for k8s deployment
---------------------------------------
You can find the kubernetes module with all the deployment helm charts at https://github.com/PanDAWMS/panda-k8s

Please checkout the module first:

.. prompt:: bash

  git clone https://github.com/PanDAWMS/panda-k8s.git

then enter the panda-k8s directory:

.. prompt:: bash

  cd panda-k8s

and follow the deployment instructions below.

Deployment order
-----------------
* PanDA, Harvester and iDDS depend on activemq.
* PanDA, Harvester, iDDS and bigmon depend on IAM.
* Harvester, iDDS and BigMon need to communicate with PanDA.
* So the installation order is

  * activemq, IAM
  * PanDA
  * Harvester, iDDS, BigMon

Deployment info
-----------------

There are different installations:

  * Secret installation: In this installation, secret information are kept in *secrets/*. You need to keep the secret file in a different place (such as applying *helm secrets*). For the secret deployment, you can keep them for long time and only update it when it's needed. After deploying the secrets, you can deploy the service.

  * Experiment based installation: For different experiments, there might be special requirements, for example different namespaces or different persistent volumes. In this case, an experiment specific file *values-<experiment>.yaml* is required.

  * **In the example, secrets are kept in the same location as service files. For a production instance, it's good to encrypt them or put them in a different location.**

Deployment with secrets
------------------------

* Deploy secrets. The secrets files can be kept in a private repository or use 'helm secrets' to encrypt them.
Different experiments many have different solutions to keep the secrets. Here we separate the secrets part because
we can keep them for long time after they are deployed. The updating frequency for secrets can be much less
than updating the instance.

Deploy secrets:
+++++++++++++++

The secrets can be stored in a private repository or in the same repository but encrypted. They can be deployed
one time and then used for long term (*Please set the values correctly in the secrets/<>/values.yaml*):

.. prompt:: bash

  helm install panda-secrets secrets/

Deploy the instances:
+++++++++++++++++++++

When the secrets are deployed. Someone else or some daemons can automatically deploy the panda instances.
There is a tool to deploy instances consistently with the secrets:

.. code-block:: bash

  $ ./bin/install -h
        usage: install [-h] [--affix AFFIX] [--experiment EXPERIMENT]
                   [--enable ENABLE] [--disable DISABLE] [--template]

        optional arguments:
          -h, --help            show this help message and exit
          --affix AFFIX, -a AFFIX
                                Prefix (blah-) or suffix (-blah) of instance names. If
                                this option is not specified, it looks for affix in
                                secrets/values.yaml. "test-" is used if affix is not
                                found in the values.yaml
          --experiment EXPERIMENT, -e EXPERIMENT
                                Experiment name
          --enable ENABLE, -c ENABLE
                                Comma-separated list of components to be installed
          --disable DISABLE, -d DISABLE
                                Comma-separated list of disabled components and/or
                                sub-components
          --template, -t        Dry-run

* Deploy ActiveMQ:

.. prompt:: bash

  ./bin/install -c msgsvc

* Deploy IAM:

.. prompt:: bash

  ./bin/install -c iam

* Deploy PanDA:

.. prompt:: bash

  ./bin/install -c panda

* Deploy iDDS:

.. prompt:: bash

  ./bin/install -c idds

* Deploy Harvester:

.. prompt:: bash

  ./bin/install -c harvester

* Deploy BigMon:

.. prompt:: bash

  ./bin/install -c bigmon

* Deploy all components in one go:

.. prompt:: bash

  ./bin/install

LSST deployment
-----------------

For LSST deployment (at SLAC), you need to specify `-e lsst`

* Deploy ActiveMQ for example:

.. prompt:: bash

  ./bin/install -c msgsvc -e lsst

* Deploy all components in one go:

.. prompt:: bash

  ./bin/install -e lsst


Sphenix deployment
------------------

For Sphenix deployment (at BNL), you need to specify `-e sphenix`

* Deploy ActiveMQ for example:

.. prompt:: bash

  ./bin/install -c msgsvc -e sphenix

* Deploy all components in one go:

.. prompt:: bash

  ./bin/install -e sphenix -d iam


CRIC-free deployment
----------------------

It is possible to deploy the PanDA system without CRIC. First, you need to prepare a couple of json files
that define PanDA queues, sites, storages, etc, and place them under ./secrets/files/cric_jsons.
It would be easiest to download json files from an existing CRIC instance and edit them. E.g.

.. prompt:: bash

  curl -s -k -o ./secrets/files/cric_jsons/sites.json "https://datalake-cric.cern.ch/api/atlas/site/query/?json"
  curl -s -k -o ./secrets/files/cric_jsons/panda_queues.json "https://datalake-cric.cern.ch/api/atlas/pandaqueue/query/?json"
  curl -s -k -o ./secrets/files/cric_jsons/ddm_endpoints.json "https://datalake-cric.cern.ch/api/atlas/ddmendpoint/query/?json"

Then, set the :green:`real` flag to ``true`` in the cric section in /secrets/values.yaml

.. code-block:: yaml

  # real CRIC
  real: true

and deploy secrets and the instances as usual.

.. prompt:: bash

  helm install panda-secrets secrets/
  ./bin/install -c ...

Those json files are mounted on a volume in service instances, so they are auto-updated
by periodic sync when secrets are updated, i.e., service instances don't have to be restarted.
For example, when you change a status of a PanDA queue in panda_queues.json, it is enough to do

.. prompt:: bash

  helm upgrade panda-secrets secrets/

The table below shows the list of json files. Files with \* are mandatory.

.. list-table::
   :header-rows: 1

   * - Name
     - Description
   * - sites.json :sup:`*`
     - Site definitions
   * - panda_queues.json :sup:`*`
     - PanDA queue definitions
   * - ddm_endpoints.json :sup:`*`
     - Storage definitions
   * - ddm_blacklist.json
     - Blacklist of storages
   * - cm.json
     - Cost matrix of data transfer among storages

.. note::

   For GitOps-based deployment via ArgoCD — including automatic image updates and the
   developer workflow for testing personal changes — see
   :doc:`kubernetes_gitops`.


Node failure recovery
---------------------

When a Kubernetes node goes ``NotReady``, StatefulSet pods on that node get stuck in ``Terminating``
indefinitely. Unlike Deployments, Kubernetes does not automatically reschedule StatefulSet pods from
failed nodes to protect stateful data. This affects ``panda-server``, ``panda-jedi``,
``panda-bigmon``, ``panda-harvester``, and any other StatefulSet-based component.

The ``panda-k8s`` chart provides two complementary mechanisms to automate recovery.

Automatic eviction via tolerations
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Add the following tolerations to your component values to instruct Kubernetes to evict a pod
after 30 seconds on a ``NotReady`` node:

.. code-block:: yaml

  tolerations:
    - key: "node.kubernetes.io/not-ready"
      operator: "Exists"
      effect: "NoExecute"
      tolerationSeconds: 30
    - key: "node.kubernetes.io/unreachable"
      operator: "Exists"
      effect: "NoExecute"
      tolerationSeconds: 30

After ``tolerationSeconds`` elapses, the pod transitions to ``Terminating``. However, because the
kubelet on the failed node cannot acknowledge the deletion, the pod remains stuck in ``Terminating``
and the StatefulSet controller will not schedule a replacement until it is fully gone.

.. note::

   Tolerations are already enabled for all components in the ATLAS testbed deployment.
   See `values-atlas_testbed.yaml <https://github.com/PanDAWMS/panda-k8s/blob/main/helm/panda/values/values-atlas_testbed.yaml>`_
   for a working example.

Node recovery CronJob
^^^^^^^^^^^^^^^^^^^^^

Enable the built-in node recovery CronJob in your experiment values file to automatically
force-delete pods stuck in ``Terminating`` on ``NotReady`` nodes:

.. code-block:: yaml

  # values/values-<your_experiment>.yaml
  nodeRecovery:
    enabled: true

The CronJob runs every 60 seconds, scans all namespaces, and force-deletes any pod that has a
``deletionTimestamp`` set (i.e. is ``Terminating``) on a ``NotReady`` node. It uses a dedicated
``ServiceAccount`` with a minimal ``ClusterRole`` (``list`` nodes, ``list``/``delete`` pods).

Combined effect
^^^^^^^^^^^^^^^

With both mechanisms enabled, full automated recovery from a node failure takes approximately
60–90 seconds with no manual intervention:

.. list-table::
   :header-rows: 1

   * - Time
     - Event
   * - T+0
     - Node goes ``NotReady``
   * - T+30s
     - Toleration expires — pod transitions to ``Terminating`` automatically
   * - T+~60s
     - Node recovery CronJob runs — detects stuck pod — force-deletes it
   * - T+~90s
     - StatefulSet schedules replacement pod on a healthy node

CVMFS mounts
------------

`CernVM-FS (CVMFS) <https://cernvm.cern.ch/fs/>`_ is a read-only distributed filesystem used by
ATLAS and other experiments to distribute software and conditions data. The ``panda-k8s`` Helm charts
support mounting CVMFS repositories into all PanDA components (server, jedi, harvester, idds, bigmon)
via the `CVMFS CSI driver <https://github.com/cernops/cvmfs-csi>`_.

Prerequisites
^^^^^^^^^^^^^

The ``cvmfs.csi.cern.ch`` CSI driver must be installed in the cluster. On CERN OpenStack clusters
managed by Magnum, it is pre-installed. For other clusters, deploy it separately before enabling
CVMFS mounts.

.. note::

   The CERN CVMFS CSI driver supports only **Persistent** volume mode. Ephemeral inline CSI volumes
   (``csi:`` directly in the pod spec) are not supported and will fail with a
   ``volume mode "Ephemeral" not supported`` error. The Helm charts use static PersistentVolumes +
   PersistentVolumeClaims automatically.

Enabling CVMFS for a component
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Add the ``cvmfs`` block to any component section in your experiment-specific values file. The feature
is disabled by default (``enabled: false``) and has no effect unless explicitly turned on.

.. code-block:: yaml

   # values/values-<your_experiment>.yaml
   server:
     cvmfs:
       enabled: true
       repositories:
         - name: atlas
           repository: atlas.cern.ch
         - name: atlas-condb
           repository: atlas-condb.cern.ch

   jedi:
     cvmfs:
       enabled: true
       repositories:
         - name: atlas
           repository: atlas.cern.ch
         - name: atlas-condb
           repository: atlas-condb.cern.ch

The same ``cvmfs`` block is available under ``harvester``, ``rest`` (idds), and ``main`` (bigmon).
Each enabled repository is mounted at ``/cvmfs/<repository>`` inside the container.

What gets created
^^^^^^^^^^^^^^^^^^

For each repository in the list, the chart creates:

- A ``PersistentVolume`` (cluster-scoped, ``ReadOnlyMany``, ``storageClassName: cvmfs``)
- A ``PersistentVolumeClaim`` bound to that PV

These are named ``<release>-<component>-cvmfs-<name>``, e.g.
``panda-server-cvmfs-atlas`` and ``panda-server-cvmfs-atlas-condb``.

All PVs use ``persistentVolumeReclaimPolicy: Retain``, so disabling CVMFS later will remove the
Kubernetes objects but not affect the underlying CVMFS data (which is served remotely).

Verification
^^^^^^^^^^^^

After deploying, confirm the mount is working inside a pod:

.. prompt:: bash

   kubectl exec panda-server-0 -- ls /cvmfs/atlas.cern.ch
