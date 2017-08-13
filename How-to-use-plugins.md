# Plugins
Plugins normally come in the form of a `phar` file: a **ph**p **ar**chive. Steadfast2 is coded in the PHP language, and so are the plugins. To run a plugin in the form of a `phar` file, place the plugin into the `plugins` directory of the server.

If the plugin is not in the form of a phar, something which happens often when downloading the plugin from its github repository, follow these steps:
1. Download the plugin
2. Place it in the plugins directory
3. Unzip it, so the file structure is as shown here:

Steadfast2 Installation Directory <br>     ├── plugins<br>          └── src<br>               └── PluginName<br>               
     └── plugin.yml
4. Once the file structure is as shown above, you are good to go! Start the server and have fun!