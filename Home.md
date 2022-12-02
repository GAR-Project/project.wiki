# GAR-Project 2019/2020
The purpose of this project is to develop an artificial intelligence to classify possible DDoS attacks in an SDN network. This will be done by using data collectors such as Telegraf, Mininet to emulate the SDN network, and InfluxDB and Grafana as a means to store data and visualize it respectively. For non-English speakers we leave part of the content of this guide written in Spanish:

*  Network Scenario - Mininet Guide: [Link](https://hackmd.io/@davidcawork/r1fZC-nRS) 
*  DDoS using hping3 tool Guide: [Link](https://hackmd.io/@davidcawork/HJ_D7jA0r)
*  Mininet Internals (II) Guide: [Link](https://hackmd.io/@davidcawork/SyrwHoNJL)


**Keywords**: [`DDoS attacks`](https://www.digitalattackmap.com/); [`SDN network`](https://www.opennetworking.org/sdn-definition/); [`Artificial Intelligence classification`](https://www.sciencedirect.com/science/article/abs/pii/016974399500050X); [`Mininet`](http://mininet.org/)

## Index
- [Installation methods :wrench:](#installation-methods-wrench)
  * Vagrant
  * Native
- [Our scenario](#our-scenario)
  * Running the scenario
  * Is working properly?
- [Attack time! :boom:](#attack-time-boom)
    + Time to limit the links
    + Getting used to hping3
    + Installing things... again! :weary:
    + Usage
    + Demo time! :tada:
- [Traffic classification with a SVM (**S**upport **V**ector **M**achine)](#traffic-classification-with-a-svm-support-vector-machine)
  * First step: Getting the data collection to work :dizzy_face:
  * Second step: Generating the training datasets
  * Third step: Putting it all together: `src/traffic_classifier.py`
- [Mininet CLI (**C**ommand **L**ine **I**nterface)](#mininet-cli-command-line-interface)
- [Mininet Internals](#mininet-internals-)
  * Network Namespaces
- [Mininet Internals (II) <a name="mininet_internals_II"></a>](#mininet-internals-ii-)
  * Is Mininet using Network Namespaces?
  * The Big Picture
      - How would our Kernel-level scenario look then?
- [Troubleshooting](#troubleshooting)
- [Appendix <a name="appendix"></a>](#appendix-)
  * The Vagrantfile
  * File descriptors: `stdout` and friends

## Note
Throughout the document we will always be talking about 2 virtual machines (VMs) on which we implement the scenario we are discussing. In order to keep it simple we hace called one VM **controller** and the other one **test**. Even though the names may seem kind of random at the moment we promise they're not. Just keep this in mind as you continue reading.
