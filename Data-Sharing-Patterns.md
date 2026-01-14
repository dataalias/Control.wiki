# Introduction
This document describes how to choose the delivery method for data feeds that are intended to be ingested into the data warehouse.

All terms must have context based on the organization that will implement the transfer process. In this instance technology being used is not material to the terms. Internal, Vendor – External.
| Process Owner | Internal System | Vendor System | Action | Description |
| -- | -- | -- | -- | -- |
|Owner |Owner Target | Vendor Source | Pull | Owner will build a process that writes data from a vendor hosted source to a internal hosted target. Owner will need credentials to access and read from the Vendor hosted source. Owner is responsible for the schedule.|
|Owner | Owner Source | Vendor Target | Push | Owner will build a process that writes data from a internally hosted source to an externally hosted target. Owner will need credentials to access and write to the Vendor hosted source. Owner is responsible for the schedule.|
|Vendor | Owner Target | Vendor Source | Push | Vendor will build a process that writes data from a vendor hosted source to a internal hosted target. Vendor will need credentials to access and write to the internally hosted target. The Vendor is responsible for the schedule.|
|Vendor | Owner Source | Vendor Target | Pull | Vendor will build a process that reads data from a Owner hosted source to an vendor hosted target Vendor will need credentials to access and read from the Owner hosted source. The Vendor is responsible for the schedule.|