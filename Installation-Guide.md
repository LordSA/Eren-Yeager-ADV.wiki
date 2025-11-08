## 🛠️ Installation Guide (VPS)

This guide covers a production-ready setup on an Ubuntu VPS using `venv` and `pm2`.

### 1. Prerequisites
You need a server (VPS) with **Ubuntu 22.04** and the following installed:
* Python 3.11+
* Node.js & NPM
* Git
* A MongoDB Database URI

```bash
# Update your server
sudo apt update && sudo apt upgrade -y

# Install Python, pip, and venv
sudo apt install python3.11 python3-pip python3.11-venv -y

# Install Node.js (for PM2)
sudo apt install nodejs npm -y

# Install Git
sudo apt install git -y
''''

###2. Clone the Repository
'''bash
git clone [https://github.com/LordSA/Eren-Yeager_ADV.git](https://github.com/LordSA/Eren-Yeager_ADV.git)
cd Eren-Yeager_ADV
''''
###3. Set Up Python Virtual Environment
This is a critical step for a clean install.
'''bash
# Create the virtual environment
python3 -m venv venv

# Activate it
source venv/bin/activate
''''
Your terminal prompt will now show '''(venv)'''.
###4. Install Requirements
'''bash
pip3 install -U -r requirements.txt
''''
###5. Install PM2
This is the process manager that will keep your bot online.
'''bash
sudo npm install pm2 -g
''''
###6. Configure Your Bot
The best way to manage your variables with config.env file.
1. Create config.env file
'''bash
nano config.env
''''
2. Paste the Code Below with your Credentials
''''
BOT_TOKEN=5522326300:dfgdfhfghjhjyttyru
API_HASH=787adfgh46fdgfdsfv43434
API_ID=12345678
DATABASE_URI=mongodb+srv://user:password@ltest.cpeo5ug.mongodb.net/?retryWrites=true&w=majority&appName=clustername
DATABASE_NAME=dbname
COLLECTION_NAME=movies #your choice
LOG_CHANNEL=-1004345465676 # log channel id
AUTH_CHANNEL=-1004535647 #authentication id
ADMINS=11235346457  # admin id
CHANNELS=-1001561727339 # input files channel id
PM2_BOT_NAME =botname # important for pm2 hosters
CHPV =vid #pic or vid your choice pic is automatically selected
''''
Look other vars in info.py
Then save it with Crtl+O, then Enter, then Crtl+X .
###7. Start the bot
'''bash
pm2 start venv/bin/python3 --name eren-bot -- bot.py
pm2 logs eren-bot
''''
