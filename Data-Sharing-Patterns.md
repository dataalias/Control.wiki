# Introduction
This document describes how to choose the delivery method for data feeds that are intended to be ingested into Ultra’s data warehouse.

All terms must have context based on the organization that will implement the transfer process. In this instance technology being used is not material to the terms. Internal, Vendor – External.
| Process Owner | Internal System | Vendor System | Action | Description |
| -- | -- | -- | -- | -- |
|Ultra |Ultra Target | Vendor Source | Pull | Ultra will build a process that writes data from a vendor hosted source to a internal hosted target. Ultra will need credentials to access and read from the Vendor hosted source. Ultra is responsible for the schedule.|
|Ultra | Ultra Source | Vendor Target | Push | Ultra will build a process that writes data from a internally hosted source to an externally hosted target. Ultra will need credentials to access and write to the Vendor hosted source. Ultra is responsible for the schedule.|
|Vendor | Ultra Target | Vendor Source | Push | Vendor will build a process that writes data from a vendor hosted source to a internal hosted target. Vendor will need credentials to access and write to the internally hosted target. The Vendor is responsible for the schedule.|
|Vendor | Ultra Source | Vendor Target | Pull | Vendor will build a process that reads data from a Ultra hosted source to an vendor hosted target Vendor will need credentials to access and read from the Ultra hosted source. The Vendor is responsible for the schedule.|


