# Static Routing using SDN (POX)

## 📌 Description

This project demonstrates static routing using Software Defined Networking (SDN) using a POX controller and Mininet.

## ⚙️ Tools Used

* POX Controller
* Mininet
* Python

## 🚀 How it Works

* Controller installs flow rules in switches
* Switch forwards packets based on rules
* Hosts communicate successfully

## ▶️ How to Run

1. Start controller:
   ./pox.py my_controller

2. Run Mininet:
   sudo mn --controller=remote,ip=127.0.0.1

3. Test:
   pingall

## 📊 Output

Ping result shows 0% packet loss.

## 👨‍💻 Author

Aadish D
