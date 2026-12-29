*This project has been created as part of the 42 curriculum by mkacemi.*

# NetPractice

## Description
NetPractice is an introduction to computer networking. The goal is to repair 10 simulated networks by setting the right IP addresses, subnet masks and routes.

## Instructions
### Run the training interface
1. Download the project files and extract them.
2. Run `./run.sh` in that folder. If it does not work, run `python3 -m http.server 49242` and open `http://localhost:49242`.
3. Enter your login.

### Export the configurations
When a level is solved, click **Get my config** to download its file.

### Submission
10 exported configuration files (one per level) must be placed at the root of the repository.

## Resources
### Concepts studied
- **TCP/IP addressing**: each interface has its own IP address.
- **Subnet mask**: defines the size of a network (`/28` = 16 addresses).
- **Default gateway**: the router used to reach other networks.
- **Router**: connects different networks with a routing table.
- **Switch**: connects machines of the same network.
- **OSI layers**: a switch works at layer 2, a router at layer 3.

### References
- NetPractice subject (42), version 6.3
- Wikipedia, "Sous-réseau": https://fr.wikipedia.org/wiki/Sous-réseau
- Practice website made with Claude to learn the basics: https://apprendre-netpractice.netlify.app
- Discussions with other 42 students

### Use of AI
I used Claude to explain subnet masks and routing tables, to get hints and check my configurations on some levels, to create a practice website, and to draft this README.