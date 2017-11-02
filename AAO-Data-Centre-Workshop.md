* Data Centre 1.5 launch  - 2.0 early next year
* ADC Team
    * Andrew Hopkins - involved since the beginning
    * Katrina Sealey
    * Simon O'Toole - Project Scientist
    * Lloyd Harischandra - DB Engineer
    * Lix Mannering - UI/UX, Web Developer
    * Minh Vuong - Software Engineer
    * Aina Musaeva - Software Engineer - Data ingestion for Huntsman
    * Andy Green - Software Engineer -survey, ingestion
    * Nataliea Lowson - Video Creator
* Andrew - Data Central Vision
    * VO for 15+ years
    * People who maintain archives as critical part
    * Obviously impossible to download modern datasets
    * ADC was proposed w/ 2 requirements: 
        * 1) extensible (Not a fixed system) 
        * 2) interoperable (Aus & World)
    * SAMI, GALAH, TAIPAIN, etc. ESO Facilities
    * Longevity and people in place is the key feature ADC provides
    * Expect community to start taking advantage of system
* Simon - Overview / Technologies
    *  Survey History - 2dF - early SQL - continued with 6dFGS, WiggleZ, RAVE, GAMA
        *  No VO compliance historically
        *  long-term maintenance difficult
        *  no cross-matching
    * Goals: long-term; scalable; heterogeneous data sets; cross-matching; IVOA compliant
    * ASVO is logical fit
    * Committed to open source
    * Data Storage:
        * SQL -not suitable for semi-structured or hierarchichal
        * NoSQL - poor match for catalogue/table
        * HDFS via Hadoop
    * Apache Hadoop: OS, off-the-shelf, relational, different formats
    * HDFS - Java based; scalable - 200PB, 4500 servers - looking to exo-scale
    * Query Engine: Options:
        * Apache Impala: long-term questionable
        * Apache Spark
        * PrestoDB (FB)
            * Federated - data access without cost
            * Query across remote hetero- datastores: hive, mysql, postresql, mongo, redis
            * But need spherical geometery layer for ADQL queries via TAP
       * REST / Django: under-hood v.1.5 ; 2.0 exposed
       * Eventual Web GUI powered by React.js
    * Associate Tech:
        * Folks who want to download: DataFrames in Feather format (faster than CSV, reads up to 2.9 GB/s; apache arrow project)
        * Hadoop; PrestoDB; Feather, REST, 
* Lloyd - Technologies in-depth
    * Ingestion - NiFi; Sqoop; Spark
    * Hadoop: HDFS, YARN, MapReduce
    * Hive: data warehouse: date files, metastore, execution engine. Metastore most important
    * Data is stored as a sequence of blocks - each block is replicated - invisible to user
    * Ingestion: Apache nifi
    * Query: Using SQL
        * Cone search, cutouts, query using SQL/ADQL
        * HDFS (store) <-> PrestoDB <-> SQL/ADQL
        * Query Execution:
            * Massively Parallel Programming (MPP)
                * Task needs to be divided between several nodes
                * Task has to be splittable
                * Uses a DAG (honestly not sure what he's talking about at this point)
                * Query Builder - select columns, etc. 
* Data - Simon:
    * SAMI DR1, GAMA DR2, GALAH 1
    * SAMI DR 1:
        * All data products. First dataset for DC
        * Schema browsable
        * Cross-match via TAP2
    * IVOA Services:
        * TAP Service: (https://datacentral.aao.gov.au/adc/tap)
            * Run ADQL using TOPCAT or Aladin
            * Visualize results
            * Cross-match SQM w/ GAMA DR2
            * Query GALAH_DR1
            * Search AAT 
    * Access seems fairly rough at this point, very much in development
* Data Central Plus launch - tools & features
    * UX vs UI explanation
    * Launch today:
        * Cutout:
            * Compare same object at many wavelengths.
        * Query:
            * Query services via browser: ADQL 
            * CONTAINS, DISTANCE, INTERSECT
        * Cone Search:
            * Integrated with cutout
        * Future: Sharing w/ collaborates/ profile/ stats
* In Development - Liz
    * v2.0 - early next year - Feb maybe - second workshop
    * web app:
        * React apps launch into system
        * A number of little components that can be used in different ways, all interacting with the API
        * Customizable, remembers state
        * CMS - teams
    * API: jupyter notebooks, etc.
    * Team-only access
        * WebDav access
    * Incubator
        * SOV visualizers: spectrum visualizer, map visualizer
        * Service integration
        * Data exploration: Aladin lite integration 
    * Interested in collaboration if anyone wants to help develop things
* Coming Data
    *  Legacy
    *  Interested in knowing what datasets users want
    *  What are priorties?
        * Optical? Infrared? Radio? Multi-messenger?
        * Can take data in any format (w/ some structure)
        * GAIA affiliate data centre (coming)
        * Soliciting ideas
* Participant tools -Liz
    * What cool stuff do you want?
    * SOV visualizers: spectral visualizer most requested
    * Jupyter Hub integration
* Requirements for hosting data - Simon
    * Tabular Data:
        *  (See pic)
        *  Can take things in any format - 
        *  want to provide to users as you provided to us  
        *  Not going to impose a strict data model

Theoretical model data sets - handled by TAU


