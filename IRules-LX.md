# Implementation
The integration with F5 load balancers relies on the iRules LX module.  

‘**iRules**’ are the general expression for scripting in the F5 environment. Generally, this will be for expressing how requests should be load-balanced through the F5 with some lightweight security tools as well.  Code blocks are separated in to phases of the request and scripts can be written in an entirely F5-specific language. Documenation for iRules can be found here

‘**iRules LX**’ describes an extension to iRules added in to allow less-bespoke scripting languages to be used (i.e. Javascript).  An entire node process runs parallel to the main F5 worker on the server and functions can be called via Remote Procedural Calls (RPC). Docs can be found here.

The implementation of an F5 integration has taken three main deliverables. We have implemented general modules for interfacing with the Netacea platform, an F5-specific wrapper for serving the RPC through ILXServer (F5-provided module) and finally an iRule that handles the request-handling logic and calling to the remote methods.

# Installation
## Activating iRules LX
1. In the F5 console, head to the System > Resource Provisioning menu item.

![Resource Provisioning menu item](https://assets.ntcacdn.net/f5-wiki/resource-provisioning.png)

2. Make sure the ‘iRules Language Extensions (iRulesLX)’ is ticked and has adequate provisioning assigned - 'Nominal' should be chosen.

![irules lx nominal](https://assets.ntcacdn.net/f5-wiki/iruleslx-nominal.png)

3.Under ‘Local Traffic > iRules’ the LX-specific menu items should be present

![iRules Language Extensions (iRulesLX)](https://assets.ntcacdn.net/f5-wiki/lx-workspaces.png)

## Upload Workspace
1. Head to iRules > LX Workspaces
2. Click the ‘Import’ button

![import workspace](https://assets.ntcacdn.net/f5-wiki/import-workspace.png)

3. Point the import to the workspace provided by Netacea, and call the workspace ‘Netacea'

![upload](https://assets.ntcacdn.net/f5-wiki/upload.png)

## Installing f5-nodejs module

The nodejs library for iRules LX is NOT published to [NPM] (https://www.npmjs.com), and only resides on the F5 BIG-IP system. You can find further information on the f5 website [here](https://support.f5.com/csp/article/K16221101), as well as on [NPM] (https://www.npmjs.com/package/f5-nodejs)

Due to this fact, a few short steps are required to ensure the workspace works as expected. 

* SSH onto your f5 node via a terminal

* change into the directory that your workspace resides. e.g. `/var/ilx/workspaces/Common/your_module_name_here/extensions/netacea`

* Once you are inside the netacea module make a directory named node_modules e.g. `mkdir node_modules`

* Change into your newly created node_modules directory and unzip the f5-nodejs files by running command `tar -xvzf /usr/share/packages/nodejs/f5-nodejs-6.tgz`

This will install the f5-nodejs module into the desired node_module folder which can now be viewed on the f5 console.

## Activate plugin

1. From the LX workspaces view - click the ‘LX Plugins’ tab, and then the ‘Create’ button

![create plugin](https://assets.ntcacdn.net/f5-wiki/create-plugin.png)

2. Call the plugin 'Netacea' and choose the workspace we just imported

![new plugin](https://assets.ntcacdn.net/f5-wiki/new-plugin.png)

## Enable iRule
1. From the relevant virtual server view, choose the ‘Resources’ tab and then ‘manage’ irule allocation

![manage resource](https://assets.ntcacdn.net/f5-wiki/manage-resource.png)

2. Find the two Netacea iRules in the ‘Available' list, move the relevant irule to the 'Enabled’ box, and set the desired priority. We recommend the highest priority where conflict will not occur.

![netacea resources](https://assets.ntcacdn.net/f5-wiki/netacea-resources.png)

**netacea_ingest** - this will just send request data to Netacea for analysis and will not take any action on live requests

**netacea_mitigate** - this will send request data to Netacea and automatically mitigate identified threats according to your configuration. 

Enabling netacea_mitigate means that you do not need to have netacea_ingest enabled, as the mitigate iRule will also handle Ingest.  
