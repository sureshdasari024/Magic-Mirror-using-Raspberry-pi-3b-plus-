Step 1: Prepare Raspberry Pi and Connect to SSH
Before installing MagicMirror, ensure your Raspberry Pi is set up and ready.

Load Raspberry Pi OS Full onto an SD card.
Connect to your Raspberry Pi via SSH using PuTTY with the device's IP address, username, and password.
Update and upgrade the system:

sudo apt update
sudo apt full-upgrade -y
sudo reboot

Install and configure rpi-connect to enable remote access:

sudo apt install rpi-connect
rpi-connect on
rpi-connect signin

(Optional) Adjust screen orientation by editing the configuration file:

sudo nano .config/wayfire.ini

Add the following lines (in case of vertical display):

[output] 
transform=90 

Save the file (Ctrl+X, Y, Enter) and reboot:

sudo reboot

Step 2: Install MagicMirror² Software

To install MagicMirror, follow these steps:

Install Node.js and npm:

curl -fsSL https://deb.nodesource.com/setup_20.x | sudo bash -    
(recheck version "20.x")
sudo apt install -y nodejs
sudo apt install npm

Verify the installation:

node -v
npm -v

Clone the MagicMirror repository and install dependencies:

git clone https://github.com/MichMich/MagicMirror
cd MagicMirror
npm run install-mm

Copy the sample configuration file:

cp config/config.js.sample config/config.js

Start MagicMirror:

npm run start

Step 3: Configure Automatic Startup
To ensure MagicMirror starts automatically:

Install and configure pm2:

sudo npm install -g pm2
pm2 startup

Create a startup script:

sudo nano ~/mm.sh

Paste the following code:

cd ./MagicMirror
DISPLAY=:0 npm start

Start MagicMirror using PM2:

pm2 start mm.sh
pm2 save

Restart MagicMirror when needed:

pm2 restart mm

Step 4: Customize MagicMirror Configuration
The config.js file controls most of the MagicMirror functionalities. To edit it:

sudo nano MagicMirror/config/config.js 

After making changes, save and exit (Ctrl+X, Y, Enter). It's also a good idea to create a backup:

sudo cp MagicMirror/config/config.js MagicMirror/config/config.jsBACKUP

Step 5: Install Additional Modules
To enhance MagicMirror, you can install additional modules:

Find available modules:

https://forum.magicmirror.builders/ca...

Install a module and modify config.js accordingly.

Module 1: 
Changing News Feed To display Pakistan news, modify the existing newsfeed module:

{
     module: "newsfeed",
     position: "bottom_bar",
     config: {
     feeds: [
     {
      title: "The News (National)",
      url: "https://www.thenews.com.pk/rss/2/14",
    },
  ],
}
Source: You can select RSS feed for other categories like Sports, Bsiness, Entertainment etc

https://www.thenews.com.pk/rss

Module 2:
Changing Weather Feed To display Islamabad Weather, modify the existing weather module:

 {
   module: "weather",
   position: "top_right",
   config: {
    weatherProvider: "openmeteo",
    type: "current",
    lat: 33.72148,
    lon: 73.04329
   }
  },
  {
   module: "weather",
   position: "top_right",
   header: "Weather Forecast",
   config: {
    weatherProvider: "openmeteo",
    type: "forecast",
    lat: 33.72148,
    lon: 73.04329
   }
  }

Source: You can select custom Cities, lookup "lat" & "lon" of desired city from the following website and replace in the above code:

https://open-meteo.com/en/docs/geocod...

Module 3: 
Displaying Pakistan Holidays To display Pakistan Holidays, modify the existing calendar module:

{
  module: "calendar",
  header: "Pakistan Holidays",
  position: "top_left",
  config: {
    calendars: [
      {
        fetchInterval: 7 * 24 * 60 * 60 * 1000,
        symbol: "calendar-check",
        url: "https://www.officeholidays.com/ics-al..."
      }
    ]
  }
}, 
Source: You can select other Countries / Cities from the source website

https://www.officeholidays.com/countries

Module 4: 
Installing a Photo Slideshow Module Install the Image Slideshow module:

Navigate to the modules directory:

cd modules
Clone the repository:

git clone https://github.com/AdamMoses-GitHub/M...
Go to the exampleImages directory:

cd ~/MagicMirror/modules/MMM-ImageSlideshow/exampleImages
Copy your pictures into the exampleImages directory.

Modify config.js to include:

{
  module: 'MMM-ImageSlideshow',
  position: 'top_center',
  fixedImageWidth: 250,
  slideshowSpeed: 6000,
  fixedImageHeight: 250,
  config: {
    imagePaths: ['modules/MMM-ImageSlideshow/exampleImages']
  }
},
