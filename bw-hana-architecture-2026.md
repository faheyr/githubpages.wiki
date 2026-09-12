## Architecture principles

- BW data is transformed and extracted via SAP released extractors. As a result, we send data from SAP HANA (via SDI virtual tables) to EDF. This conforms with the EDF principle to take raw directy from source and send to EDF.


## EDF Data Architecture Principles

*Architecture principles are guidelines solution architects follow when architecting solutions to reduce data duplication, promote reuse, reduce time to market, and avoid repetitive discussions and debate.*

1. **Touch it, Take it**, by ingesting all tables / elements / all rows at lowest granularity for a subject area from a source vs. immediate needs to avoid duplicative sourcing
2. **Always ingest data directly from the system of record** into Enterprise Data Foundation and not from secondary sources to ensure completeness & quality
3. **Avoid ingesting data from manual files** and instead leverage and extend the system of record
4. **Consume through a scalable common format** by harmonizing data from disparate systems into a common structure to avoid duplicative point interfaces
5. **Only persist KPIs for compute, performance or operational advantage** to minimize total cost of ownership and optimize data freshness
6. **Curate KPIs with reuse potential as shared assets** into the common gold layer to promote reuse across multiple applications
7. **Avoid copying data between data layers** by accessing data virtually via a view or Data Sharing to avoid data duplication, complexity and cost
8. **Build right-time data ingestion processes** to optimize on data ingestion costs

- 

iceDQ - give slide

## Requirements

- Why are we using BW, p-HANA & Fabric?
- Complexity involved
- How extensively are they used – how many use cases?
- Usage level (i.e. can we rationalise based on low usage)
- Example of Top 5 use cases.


## Questions

- for new highly sensitive data. this will have its own icedq. will need a new edf container for this data to send to edf and separate instance of icedq might need access to this (at a row level only). otherwise keep same container and introduce namespaces and control access via this

- how can pgcs hana get data from edf e.g. for north america gatorade data or for epm fdm mappings

- should our dq rules stop from SAP and move to EDF or do we keep intially in SAP. and maybe others in informaticat from EDF. 