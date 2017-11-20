Welcome to the BeaconBroker wiki!
# Introduction

The Beacon Broker **[BB]** is an orchestrator useful for the deployment of the virtual resources in the federation.
The borrower, the tenant representation at federation level, has agreement with several cloud involved in the federation. 
The BB interacts with their users with a series of REST API. 
The user of the BB can provide manifest to the BB in order to store/update/modified his deployment template that could be used to start the deployment action required; to do this, the BB interact with HEAT on OpenStack and OneFlow on OpenNebula.
The deployment of the resources may be enhanced by elasticity policy properties or by providing sfc/nfv functionality directly by introducing description inside the BEACON SERVICE MANIFEST provided via REST API.
