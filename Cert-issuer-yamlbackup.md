apiVersion: apps.openshift.io/v1
kind: DeploymentConfig
metadata:
  annotations:
    openshift.io/generated-by: OpenShiftNewApp
  creationTimestamp: '2018-10-05T00:02:32Z'
  generation: 15
  labels:
    app: cert-issuer
  name: cert-issuer
  namespace: blockcert
  resourceVersion: '5767892'
  selfLink: >-
    /apis/apps.openshift.io/v1/namespaces/blockcert/deploymentconfigs/cert-issuer
  uid: f543dd8b-c831-11e8-8f74-005056b57eae
spec:
  replicas: 1
  revisionHistoryLimit: 10
  selector:
    app: cert-issuer
    deploymentconfig: cert-issuer
  strategy:
    activeDeadlineSeconds: 21600
    resources: {}
    rollingParams:
      intervalSeconds: 1
      maxSurge: 25%
      maxUnavailable: 25%
      timeoutSeconds: 600
      updatePeriodSeconds: 1
    type: Rolling
  template:
    metadata:
      annotations:
        openshift.io/generated-by: OpenShiftNewApp
      creationTimestamp: null
      labels:
        app: cert-issuer
        deploymentconfig: cert-issuer
    spec:
      containers:
        - image: >-
            docker-registry.default.svc:5000/blockcert/cert-issuer@sha256:e3addefe566895d9b1023944f59b6eeb1f7a157ca77278c9ddbee339f48215db
          imagePullPolicy: Always
          name: cert-issuer
          ports:
            - containerPort: 18332
              protocol: TCP
            - containerPort: 18333
              protocol: TCP
            - containerPort: 18444
              protocol: TCP
            - containerPort: 8332
              protocol: TCP
            - containerPort: 8333
              protocol: TCP
          resources: {}
          terminationMessagePath: /dev/termination-log
          terminationMessagePolicy: File
          volumeMounts:
            - mountPath: /.bitcoin/
              name: prodissuerwallet
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30
      volumes:
        - emptyDir: {}
          name: cert-issuer-volume-1
        - name: prodissuerwallet
          persistentVolumeClaim:
            claimName: prodissuer
  test: false
  triggers:
    - type: ConfigChange
    - imageChangeParams:
        automatic: true
        containerNames:
          - cert-issuer
        from:
          kind: ImageStreamTag
          name: 'cert-issuer:latest'
          namespace: blockcert
        lastTriggeredImage: >-
          docker-registry.default.svc:5000/blockcert/cert-issuer@sha256:e3addefe566895d9b1023944f59b6eeb1f7a157ca77278c9ddbee339f48215db
      type: ImageChange
status:
  availableReplicas: 1
  conditions:
    - lastTransitionTime: '2018-10-06T01:34:59Z'
      lastUpdateTime: '2018-10-06T01:34:59Z'
      message: Deployment config has minimum availability.
      status: 'True'
      type: Available
    - lastTransitionTime: '2018-10-06T01:35:00Z'
      lastUpdateTime: '2018-10-06T01:35:02Z'
      message: replication controller "cert-issuer-14" successfully rolled out
      reason: NewReplicationControllerAvailable
      status: 'True'
      type: Progressing
  details:
    causes:
      - type: ConfigChange
    message: config change
  latestVersion: 14
  observedGeneration: 15
  readyReplicas: 1
  replicas: 1
  unavailableReplicas: 0
  updatedReplicas: 1





--------------------------------------------------------


apiVersion: build.openshift.io/v1
kind: BuildConfig
metadata:
  annotations:
    openshift.io/generated-by: OpenShiftNewApp
  creationTimestamp: '2018-10-05T00:02:32Z'
  labels:
    app: cert-issuer
  name: cert-issuer
  namespace: blockcert
  resourceVersion: '5765053'
  selfLink: /apis/build.openshift.io/v1/namespaces/blockcert/buildconfigs/cert-issuer
  uid: f53da290-c831-11e8-8f74-005056b57eae
spec:
  failedBuildsHistoryLimit: 5
  nodeSelector: null
  output:
    to:
      kind: ImageStreamTag
      name: 'cert-issuer:latest'
  postCommit: {}
  resources: {}
  runPolicy: Serial
  source:
    git:
      uri: 'https://github.com/CA-CODE-Works/cert-issuer.git'
    type: Git
  strategy:
    dockerStrategy:
      env:
        - name: BITCOIN_DATA
          value: /root/.bitcoin
      from:
        kind: ImageStreamTag
        name: 'bitcoind:0.13-alpine'
    type: Docker
  successfulBuildsHistoryLimit: 5
  triggers:
    - github:
        secret: eImp8yRL-osfsP70LzEI
      type: GitHub
    - generic:
        secret: 5HldR0I0LmR4N3wLdbsH
      type: Generic
    - type: ConfigChange
    - imageChange:
        lastTriggeredImageID: >-
          seegno/bitcoind@sha256:bfd0bb1795e129f33b3d8eb3ee070ba9b214a62a74613e8fb727243f78f79b6e
      type: ImageChange
status:
  lastVersion: 10







