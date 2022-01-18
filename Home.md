Welcome to the waga-weather wiki!

Hardware Prerequisites

I've only ever built this on a Raspberry Pi 3b, but should work on other RPi versions and possibly other SBCs.

Install and Configure

Drop Raspbian on a new SD Card, install into Pi

Boot and set up WLAN, hostname, timezone, enable SSH and change pi user password.

Install updates:
`sudo apt-get update && sudo apt-get upgrade`

Install some minimum packages:
`sudo apt-get install git ansible`

Follow Instructions here
https://gist.github.com/nicokaiser/08aa5b7b3958f171cf61549b70e8a34b
Until you get to "Clean up /var"

Now run the ansible playbook to install the software applications:
`ansible-playbook -b ansible-install-parts.yml`