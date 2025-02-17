## Frontier Communications

### Use Case | Residential Install Order

**1. Use Case Description**

This use case describes the Residential Install (RI) Order Process at Frontier Communications. The process outlines the steps required to set up a new residential service for customers. It includes customer information entry, credit validation, service and equipment setup, and final provisioning steps to ensure smooth service activation.

**2. Process Flow**
![Residential Install Process Flow Chart](https://github.com/mediasetio/portfolio/blob/main/residential_install_process_flow.png)

**3. Actors**

* Customer Service Representative (CSR) - Enters customer details, verifies information, and ensures the order is processed correctly.
* Billing System - Validates billing information and processes necessary account setup.
* Credit Check System - Runs a credit check to assess eligibility for service activation.
* Service & Equipment System - Configures service setup and equipment allocation.
* Plant Provisioning Team - Reviews and provisions network infrastructure to support the new installation.

**4. Pre-Conditions**

* The customer has requested new residential service installation.
* The customer provides physical address and billing details.
* The necessary systems (billing, credit check, provisioning) are available and operational.

**5. Post-Conditions**

* The new service is successfully installed and activated.
* All customer details, billing information, and service configurations are recorded in the system.
* The installation order is finalized and updated in the service order maintenance system.

**6. Normal Flow: RI – Install Order Steps**

1. Enter "Quick View Screen" – The CSR begins the order process by accessing the system's quick view screen.
1. Enter Physical Address – The customer's address is entered and verified.
1. Check Credit History – A preliminary credit history check is performed.
1. Run Credit Check – The system processes a full credit check to assess service eligibility.
1. Enter Billing Information – The CSR enters the customer's billing details.
1. Complete Directory – The customer's directory information is set up.
1. Complete Calling Card – Calling card setup is completed if applicable.
1. Complete Equal Access – The equal access service configuration is confirmed.
1. Complete Service & Equipment – The service plan and necessary equipment are assigned.
1. Complete Promotion – Any applicable promotions or discounts are applied to the order.
1. Complete ISP Screen – The CSR ensures that the customer's ISP service preferences are recorded.
1. Complete Plant Provisioning – The network provisioning team ensures infrastructure readiness.
1. Review Work Record – A review of the work record ensures all steps are accurately logged.
1. Complete Plant Remarks – Additional remarks related to provisioning and service setup are documented.
1. Complete Memo Screen – Internal memos related to the installation are recorded.
1. Review Recap Screen – A final review of the installation process is conducted.
1. Type NS into Service Order Maintenance – The installation order is updated in the service order maintenance system.

**7. Exception Scenarios**

* Invalid Address – If the customer's address cannot be verified, the system prompts manual validation.
* Failed Credit Check – If the customer does not meet credit requirements, alternative service options may be offered.
* Incomplete Provisioning – If plant provisioning is delayed, the installation order is flagged for follow-up.

## EV Charging Platform

### Use Case | Install New Certificate Chain

**Description:**

This use case describes the installation of a new certificate chain on the Charging Station. The certificate chain is used for the secure communication between the Charging Station and the Electric Vehicle (EV) during Plug & Charge transactions. The certificate chain consists of a contract certificate, a sub-CA certificate, and a root certificate. The contract certificate is used for the secure communication with the EV, while the sub-CA and root certificates are used for the validation of the EV certificate.

![Sequence Diagram EV Charging](https://github.com/mediasetio/portfolio/blob/main/images/ev_charging_sequence_diagram.png)

**Background and Overview:**

The CPMS is responsible for managing and controlling the charging stations and can now also help set them up for ISO15118 Plug and Charge. In this use case the CPMS sends a request to a charging station to install a new certificate chain, which is used for secure communication during Plug & Charge transactions. The charging station validates and installs the new certificate chain, then sends a confirmation back to the Central System (CPMS).

**Actors:**

* Charge Point Management System (Central System)
* Charging Station.

**Preconditions:**

* The Charging Station is connected to the CPMS. The Central System has a new certificate chain to install on the Charging Station.

**Trigger:**

* The Central System decides to install a new certificate chain on the Charging Station.

**Main Flow (Happy Path):**

* CPMS sends an InstallCertificateChain.req PDU to the Charging Station with the new certificate chain.
* Charging Station validates the received certificate chain.
* If validation is successful, Charging Station installs the new certificate chain.
* Charging Station sends an InstallCertificateChain.conf PDU to the Central System to confirm the successful installation of the new certificate chain.

**Postconditions:**

* The Charging Station has a new certificate chain installed. Implementation approach can vary based on  specific requirements of the charging station and the central system.

## AT&T Wireless

### Use Case | Register CRU for POC

**About this Use Case**

This use case explains the different steps, which an existing Corporate Responsibility User (CRU) has to take in order to register a new 3G Microcell device in POC. CRU creates an account after verifying his ATT Wireless phone number (via SMS PIN from POC) and his email (via verification email from POC). CRU then registers the device by entering its serial number on the website. The main actors in this use case are CRU and POC. 

**Use Case Summary**

The purpose of this use case is to document the processes enabling Corporate Responsibility Users (CRU’s) to recover their login password for the Premier Online Care (POC) site.

**Actors**

POC Website 
CRU

**Triggers**

CRU enters email and wireless number to retrieve his username by email.
CRU accepts terms and conditions and clicks Continue to get a verification email from POC.
CRU enters device number to register the 3G Microcell device.

**Pre-Conditions**

CRU has the 3G Microcell device
CRU has access to the 3G Microcell Login website via the Internet

**Post-Conditions**

CRU has recovered created a 3G Microcell POC account
CRU has registered the actual 3G Microcell device

**Normal Flow: Self Registration of CRU for 3G Microcell Use Only**

* CRU enters his wireless phone number in the ATT 3G Microcell Login Page in order to get a PIN POC system sends him a text messages (SMS) with the registration PIN
* CRU enters the PIN
* CRU fills out registration, login and postal info
* CRU accepts terms and conditions
* CRU views registration info confirmation page
* POC system sends CRU a verification email to the email address provided in his registration info CRU verifies his email, by clicking on the Login button (or token link) in email
* CRU logs into 3G Microcell site
* CRU views Welcome screen
* CRU starts 3G Microcell account setup
* CRU views 3G Microcell registration page
* CRU agrees to terms and conditions
* CRU accepts license agreement
* CRU registers 3G Microcell device
* CRU enters primary user info
* CRU creates approved user list
* CRU reviews device set up info
* CRU views device set up confirmation
* CRU views set up and manage device landing page (if needed) CRU updates and saves device settings

**Business Process Flow Diagram**

![CRU Self Registration Process Flow](https://github.com/mediasetio/portfolio/blob/main/images/cru_self_registration_flowchart_use_case.png)

## Hawaiian Telecom

### Use Case | Set Up New Business/ Government Account

**Use Case Description**

This use case reflects the activities undertaken to establish a business or government customer. Included in this use case is the capture and validation of all service locations for the customer.

**Actors**

**Order Entry Clerk**

The customer service representative who works with the customer to identify their needs and capture the order.
Actor Name: TIBCO Bus Works

**TIBCO Bus Works**

Middleware application that facilitates information exchanges between PeopleSoft CRM, AAIS-NB, and Indus.

**PeopleSoft CRM**

Application that captures information for the POTS order. It initiates calls to TIBCO Business Works to facilitate information exchanges with other applications required to complete the order.

**Set-Up New Business/Govt Account – Sequence Diagram**

1.1.1. Operation: ht.crm.CaptureCustInfo( )
The customer service rep captures the basic customer information required to create a new account.

1.1.2. Operation: ht.crm.CaptureSvcLoc( )
Customer Service Rep captures the location/address for the service.

1.1.3. Operation: ht.bw.AddressValidationRequest( )
Requests a validation of the service location address given by the customer.

1.1.4. Operation: ht.bw.AddressValidationReply( )
Reflects the response from AAIS-NB back to TIBCO BusinessWorks for an address validation request.
The response is passed to PeopleSoft CRM.

1.1.5. Operation: ht.crm.DisplayResults( )
Displays results from various requests onto the PeopleSoft CRM screen.

1.1.6. Operation: ht.crm.EstablishCustomerRecord( )
In this operation, PeopleSoft CRM Order Capture establishes a customer record based on the information provided.

![Sequence Diagram Setup New Business or Government Account](https://github.com/mediasetio/portfolio/blob/main/images/ht_sequence_diagram_new_gov_accnt.png)