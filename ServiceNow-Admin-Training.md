# Welcome to the atosSNOW wiki!

## Overview

### Introduction
* Global Service Provider of ITSM. Founded in 2003 by Fred Luddy, former STO of Preregrine Systems and Remedy Corporation.

### Architecture
* Customer site
* Firewall
* Load Balancer
* Webserver
* Server (Linux)
* J2EE App Server
* Database (MYSQL/Oracle)

#### Features & Key Benifits
##### Avilabilty
* Proven 99 % availability
* Automatic updates
 * geographically separator Disaster Recovery
##### Scalabilty
* Architectured for large enterpries
* Proven Massive Scalability
* dedicated database and Application set
* Tightly integrated
* Desinged from ground for web based transations
##### Security
* HTTPS / SSL / TLS
* Role based security
* Contextual Sercurity
* Password, data encryption
* Datacenter physical Sercurity
* VPM tunneling
##### Version of ServiceNow
* Asprin
* Berlin
* Calberry
* Dublin
* Eureka
* Fuji
* Helsenki
* Instanbul
* Jakarta

### Tables & Columns
### Watch List
* Watch lists allows multiple users to subscribe to  notifications of a task. 
* Administrators can configure email notifications for watch lists.
* Users must have an e-mail address defined in their user record or enter an e-mail. 
### Single  Tenant / Multi Tenant Environment

#### Tenancy, Backup, Recovery & Customer Support

##### Backup
* 7 Daily - Preserved for one week
* 1 weekly - Preserved for one month
* include data from all customer instance (Primary and secondary, Production and Non Production instances)
* Entire DB server backed up every night

#### Restoration
* Restoration from backup is last resort especially in Production.
* While restore, production is unavailable
* For some customers, restoration can be longer and can take hours causing downtimes.

##### Single Talent
* One customer per instance
##### Multi Tenant 
* Multiple customers per instance

### Cloning of Instances
* Overwrite the entire content of one instance with other.
* Users with admin role can place a request.
* Request to be placed 48 hours in advance to start of cloning action by ServiceNow.  
#### Process of Cloning
* Prod
* QA 
* DEV 

### Plugin
* Admins can active any published plugins.
* System Destination >> Plugin
* Plugins activated by default on newly

## Domain Separartion
* Domain separation is a way to separate data into logically defined domains.

### Data and Process Separation

#### Data Flow
* Data - Bottom to Top
* Process - Top to Bottom
* Don't create or update the any data on global level. 

### Creation
Customer A - Domain
Company - 
Department - Data

### Mapping of Companies in the domain

### Applications & Modules
#### 4 key Applications
##### Incident
##### Problem
##### Change
##### Service Catalog

