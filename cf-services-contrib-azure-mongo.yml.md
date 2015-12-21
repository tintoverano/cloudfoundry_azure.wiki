````
---
name: cf-services-contrib
director_uuid: aca113dd-8b6b-476d-8eb4-69f5a6dbeea1   # CHANGE

releases:
  - name: cf-services-contrib
    version: 6

compilation:
  workers: 1 # CHANGE, when working in the free tier
  network: default
  reuse_compilation_vms: true
  cloud_properties:
    instance_type: Standard_D1

update:
  canaries: 1
  canary_watch_time: 30000-60000
  update_watch_time: 30000-60000
  max_in_flight: 4

networks:
  - name: default
    type: manual
    subnets: # CHANGE ALL
    - range: 10.0.64.0/24
      gateway: 10.0.64.1
      dns: [8.8.8.8]
      reserved: ["10.0.64.2 - 10.0.64.3"]
      cloud_properties:
        virtual_network_name: boshcfvnet-crp
        subnet_name: ServicesContrib

resource_pools:
  - name: common
    network: default
    size: 2 #CHANGE to number of services + 1
    stemcell:
      name: bosh-azure-hyperv-ubuntu-trusty-go_agent
      version: '0000'
    cloud_properties:
      instance_type: Standard_D1

jobs:
  - name: gateways
    release: cf-services-contrib
    templates: #CHANGE 'template' will be depricated
      - name: mongodb_gateway
    instances: 1
    resource_pool: common
    networks:
      - name: default
        default: [dns, gateway]
    properties:
      # Service credentials
      uaa_client_id: "cf"
      uaa_endpoint: http://uaa.cf.yourdomain.com # CHANGE
      uaa_client_auth_credentials:
        username: admin
        password: c1oudc0w

  - name: mongodb_service_node
    release: cf-services-contrib
    template: mongodb_node_ng
    instances: 1
    resource_pool: common
    persistent_disk: 10000
    properties:
      plan: default
    networks:
      - name: default
        default: [dns, gateway]

properties:
  networks:
    apps: default
    management: default

  cc:
    srv_api_uri: http://api.cf.yourdomain.com #CHANGE

  nats: #CHANGE to what you have in cf deployment manifest
    address: 10.0.16.4
    port: 4222
    user: nats
    password: c1oudc0w
    authorization_timeout: 5

  service_plans:
    mongodb:
      default:
        description: "Developer, shared VM, 250MB storage, 10 connections"
        free: true
        job_management:
          high_water: 230
          low_water: 20
        configuration:
          capacity: 125
          max_clients: 10
          quota_files: 4
          quota_data_size: 240
          enable_journaling: true
          backup:
            enable: false # CHANGE to false
          lifecycle:
            enable: false # CHANGE to false
            serialization: enable
            snapshot:
              quota: 1

  mongodb_gateway:
    token: MONGODB_SERVICE_TOKEN # CHANGE - the token you use later with `cf create-service-auth-token`, a random string
    default_plan: default
    supported_versions: ["2.2"]
    version_aliases:
      current: "2.2"
    cc_api_version: v2
  mongodb_node:
    supported_versions: ["2.2"]
    default_version: "2.2"
    max_tmp: 900
    m_actions: ["restart"] # ADD restarts crashed mongodb_node nodes
````