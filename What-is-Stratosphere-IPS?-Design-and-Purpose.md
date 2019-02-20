Stratosphere IPS is a behavioral-based, free-software Intrusion Prevention System (and therefore also an Intrusion Detection System) that uses machine learning to better detect attacks and malware in the network traffic.

The main idea is to have a tool that (not everything is implemented):
- Reads flows or packets from files or stdin, also Bro files.
- Creates Behavioral Profiles per IP address. 
- Those profiles separate the behaviors in Time Windows.
- On each time window of each profile dozens of features are stored.
- Generates information about the traffic, devices, behaviors, IPs, domains, etc.
- Implements detection algorithms using Machine Learning. Classification, DGA detection , NN, anomaly detection , etc.
- Generates alerts based on the algorithms.
- Ensamble the alerts to have a better final detection.
- Outputs the information in log files, ncurses, web, json, etc.