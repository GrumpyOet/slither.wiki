Preview:

# Slither Wiki

### **Install:**

You have need to download Nodejs Download it [Here](http://nodejs.org).

**_You can get the latest stable release from the releases page. Once you've downloaded it, you are ready to do the following steps:_**

**OS X / Linux:**

   **1.** Open a terminal and type `cd` **drag your Slither folder into the Terminal**
   **2.** Type `npm install` in the Terminal

**Windows:**

  **1.** Open a terminal and type `cd` **drag your Slither folder into the Commnd Prompt**
   **2.** Type `npm install` in Command Prompt


_Obviously, if you want to try the latest version, you can clone the master branch but can have bugs because it's a development branch, so don't use it for production._

_The server depends on Node.js, npm and other packages that are downloaded and installed during the installation process._


### **Run:**

_Execute this command to start the server._

- `cd (slither folder)`
- `npm start`
_
**_If you want to install a plugin, add it to packageDependencies in the package.json with the respective version._**

  **Example:**

{
  "packageDependencies": {
    "my-plugin": "0.1.0"
  }
}
and run **script/install**.


### **Join:**

_**Once you've the Slither loading, you are ready to do the following steps:**_

   **1.** Open Google Chrome (if you doesn't have Chrome than you install it)
   **2.** Go to [slither.io](http://slither.io)
   **3.** Hit **cmd+shift+j** 
   **4.** Type in the Console this:  `sos = [{ ip: "localhost", po: 443, ac: 34, ptm: 121 }]`
   **5.** Close the Console

Or

   **1.** Open Google Chrome (if you doesn't have Chrome than you install it)
   **2.** Install TamperMonket from [Here](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) and click on add to chrome
   **3.** Go to [Here](http://slitherio.org/slitio-mod-v2-0.html) and click on **Download New Mod**
   **4.** Then TamperMonkey shows up and click on install
   **5.** Go to Slither.io and you type your IP and Port in the text box and click on the Little Play button

_**Now you are ready to press the Play button and if you followed correctly this steps, should appear some logs in your sever window.**_

### Contributors:

- **Iegor Azuaga (dextrackmedia@gmail.com)**

You can contribute to the project by cloning, forking or starring it. If you have any bug, open an issue or if you have an interesting thing you want to implement into the official repository, open a pull request.

### License:

MIT © **Iegor Azuaga**