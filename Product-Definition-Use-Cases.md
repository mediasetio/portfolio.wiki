## EV Charging Platform

### Use Case Writing | Install New Certificate Chain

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

### Use Case | Business Process Overview

![Business Process Overview High Level Flow](https://github.com/mediasetio/portfolio/blob/main/images/Business_Process_Overview_Flow_Chart_Diagram.png)

## Hawaiian Telecom

### Use Case | Validate Existing Customer

![Use Case Validate Existing Customer](https://github.com/mediasetio/portfolio/blob/main/images/ht_use_case_validate_existing_customer.png)

![Sequence Diagram Setup New Government Account Telecom](https://github.com/mediasetio/portfolio/blob/main/images/Sequence_diagram_setup_new_government_acct.png)

![Activity Diagram Telecom](https://github.com/mediasetio/portfolio/blob/main/images/activity_diagram_setup_new_govt_account.png)

![Use Case Description](https://github.com/mediasetio/portfolio/blob/main/images/use-case-description-new-business.png)

![Operations Step by Step](https://github.com/mediasetio/portfolio/blob/main/images/operations_setup_new_govt_account.png)

