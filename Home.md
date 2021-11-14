<p align="center"><img width=30.5% src="https://github.com/ddos-clearing-house/ddos_dissector/blob/3.0/media/header.png?raw=true"></p>




&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
![Python](https://img.shields.io/badge/python-v3.6+-blue.svg)
[![Build Status](https://api.travis-ci.com/joaoceron/new_dissector.svg?token=8TMUECLCUVrxas7wXfVY&branch=master)](https://travis-ci.com/github/joaoceron/new_dissector)
[![GitHub Issues](https://img.shields.io/github/issues/ddos-clearing-house/ddos_dissector)](https://github.com/ddos-clearing-house/ddos_dissector/issues)
![Contributions welcome](https://img.shields.io/badge/contributions-welcome-orange.svg)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://opensource.org/licenses/MIT)
<img alt="GitHub commits since tagged version" src="https://img.shields.io/github/last-commit/ddos-clearing-house/ddos_dissector">

 <p align="center">
  <img width=30.5% src="https://github.com/ddos-clearing-house/dddosdb-in-a-box/blob/master/imgs/concordia-logo.png?raw=true"></p>
 <p align="center"><img width=30.5% src="https://github.com/ddos-clearing-house/dddosdb-in-a-box/blob/master/imgs/No-More-DDoS-2-removebg-preview.png?raw=true"></p>

# DDoS Clearing House

## Introduction
The DDoS Clearing House (DDoSCH) is a system that enables organisations to continually and automatically share measurements of the DDoS attacks they handle in the form of “DDoS fingerprints”. The Clearing House thus widens these organisations' view on the DDoS attack landscape and enables them to proactively prepare their networks for a particular DDoS attack before it might actually hit them, which reduces the probability of system outages and increases the availability of services for customers and users. The DDoS Clearing House is an additional layer of security that complements DDoS mitigation services, which organisations need to have in place to handle actual DDoS traffic.

## Architecture

The DDoS Clearing House is a platform used to share DDoS fingerprints. The system is composed of a set of software modules available in this repository and described in our research  [paper](https://research.utwente.nl/en/publications/ddos-as-a-service-investigating-booter-websites).

![DDoS Clearing House pipeline](images/overview.png)


The DDoS Clearing House consists of three core components: the Dissector, DDoS-DB, and Converters. 

* [**The Dissector**]((DDoS-Dissector)) analyses collected DDoS traffic captures and generates a fingerprint that summarize the attack's key characteristics, such as protocol types, packet lengths, and source IP addresses. Coalition members run the Dissector in their networks and process their own network traffic internally.

* [**DDoSDB**]((DDoSDB)) is a logically centralised interactive database that stores and shares DDoS fingerprints from Dissectors operated by the members of an anti-DDoS coalition. DDoS-DB is a shared facility among coalition partners.

* A [**Converter**](converters) receives fingerprints from DDoS-DB and enables members to ward off the attack described in a fingerprint targeted at them. A Converter transforms DDoS fingerprints into mitigation rules. Since fingerprints only contain the metadata of the attacks and not actual attack traffic, coalition partners don’t run the risk of unintentionally sharing privacy or commercially sensitive network traffic information with others.

### Basic setup
The principle behind the Clearing House is that to be forewarned is to be forearmed. Sharing DDoS fingerprints with other members warns them that new attacks may be underway. The figure below illustrates this for an example Anti-DDoS Coalition (ADC) with a single central DDoS DB. 

![DDoS Clearing House](images/setup.png)


One organization (in the left of the figure) gets hit by a DDoS attack, generates a fingerprint that describes the attack and shares it with the other organisations by putting it in the central DDoSDB. The operations teams of the other coalition members use this fingerprint to derive traffic filtering rules and install them in their network equipment in case the attack comes their way next. As a result, they will be able to mitigate the attack when it comes their way, for instance through the filtering rules dropping the DDoS traffic.

The advantage of the Clearing House is that the fingerprints help its members to derive packet filtering rules more quickly for DDoS attacks that haven’t hit them yet, which is work that usually takes place under intense pressure.

### Distributed setup

It is also possible to create a distributed setup of a DDoS Clearing House, where (some of) the members of a coalition run a local DDoSDB. Fingerprints they create from observed DDoS attacks are put in this local DDoSDB rather than the central one. Fingerprints in this local instance which are earmarked as shareable are put into the central DDoSDB (are synchronized) at regular intervals. Fingerprints put into the central DDoSDB are synchronized to the local DDoSDB instances as well. These synchronizations are fully configurable: For the target (specifying the other DDoSDB instance), the timing (e.g. every X minutes/hours/days) and the direction (pushing shareable fingerprints to the other DDoSDB instance, pulling them from the other instance, or both).

This type of distributed setup is useful in situations where it is difficult to upload fingerprints to an external DDoSDB from the point where they were generated but where it is possible to upload them to a (network) local instance. A common scenario, since in an operational setting the generation of fingerprints will happen at the point where also network management is done; typically a heavily secured and restricted area. A local DDoSDB provides a means of sharing fingerprints with others while adhering to such restrictions. 

![DDoS Clearing House](images/tiered-setup.png)

Note that the central DDoSDB is not a special case, it is exactly the same as the local instances. The only property that makes it the central DDoSDB is that all the other instances synchronize with it. This means that a fully decentralized setup is also possible, where each local DDoSDB synchronizes with all other local DDoSDBs; in which case no central DDoSDB is necessary. However, a centralized setup is much simpler to set up and maintain since every local DDoSDB only has to sync with one other DDoSDB: the central instance. This is even more true for situations where local DDoSDBs are behind a firewall or have other operational restrictions (as mentioned above).


